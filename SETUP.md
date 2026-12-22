# Cluster Setup

How to build the project's cluster from empty CrownLabs VMs up to working storage servers and monitoring. Follow the steps in order: each one needs the previous ones.

[Requirements](#requirements) · [1. k3s](#1-k3s-cluster-ansible) · [2. KubeVirt](#2-kubevirt) · [3. Credentials](#3-credentials) · [4. Storage](#4-storage-layer-helmfile) · [5. JuiceFS metadata](#5-juicefs-metadata-database-manifests) · [6. JuiceFS CSI driver](#6-juicefs-csi-driver-helmfile) · [7. Filesystem servers](#7-filesystem-servers-manifests) · [8. Monitoring](#8-monitoring-helmfile) · [Final check](#final-check)

The test pods and VMs (`manifests/pod-*.yaml`, `manifests/vm-*.yml`) are not part of the setup. They are created only when a test needs them, and will be covered in `BENCHMARK.md` (not written yet).

## Requirements

- Three CrownLabs Fedora VMs named `k3s-node1`, `k3s-node2`, and `k3s-node3`, with nested virtualization.
- SSH access to them through the CrownLabs bastion. Set it up once with [SSH_CONFIG.md](SSH_CONFIG.md): the SSH commands below then need no user or `-J` option.
- On your machine: Ansible with `python3-netaddr`, `kubectl`, `helm` with the `helm-diff` plugin, and `helmfile`.

Unless a step says otherwise, run the commands from the repository root.

## 1. k3s cluster (Ansible)

In [Ansible/inventory/hosts.yml](Ansible/inventory/hosts.yml), set:

- `crownlabs_instance`: the ID of the current CrownLabs instance. It changes every time the instance is recreated.
- `crownlabs_tenant`: your tenant namespace.
- `ssh_authorized_keys`: any extra public keys that need access to the nodes.

Then install the cluster:

```bash
cd Ansible
ansible-galaxy collection install -r requirements.yml
ansible all -m ping
ansible all -m shell -a 'ls -l /dev/kvm'   # must exist on every node, for KubeVirt
ansible-playbook site.yml
cd ..
```

`site.yml` adds the SSH keys, creates the overlay network, installs k3s, and writes `Ansible/kubeconfig.yaml`. More details are in the [Ansible README](Ansible/README.md).

The Kubernetes API is reachable only through an SSH tunnel. Keep it open in a separate terminal during all the next steps:

```bash
ssh -N -L 6443:127.0.0.1:6443 instance-<instance>-k3s-node1.<tenant>
```

This short form needs the `~/.ssh/config` entries from [SSH_CONFIG.md](SSH_CONFIG.md), which set the user, the key, and the bastion for you. Without them, use the full command:

```bash
ssh -N -L 6443:127.0.0.1:6443 -J bastion@ssh-preprod.crownlabs.polito.it \
    crownlabs@instance-<instance>-k3s-node1.<tenant>
```

Point `kubectl` at the cluster (`mise` does this automatically through [mise.toml](mise.toml)):

```bash
export KUBECONFIG=$PWD/Ansible/kubeconfig.yaml
kubectl get nodes                          # three nodes, all Ready
```

## 2. KubeVirt

Install the upstream operator, then our own [KubeVirt resource](manifests/kubevirt-cr.yaml) instead of the upstream one: it sets the CPU model and the feature gates the VMs need.

```bash
kubectl apply -f https://github.com/kubevirt/kubevirt/releases/download/v1.9.1/kubevirt-operator.yaml
kubectl apply -f manifests/kubevirt-cr.yaml
kubectl -n kubevirt wait kubevirt/kubevirt --for=condition=Available --timeout=10m
```

Stay on v1.9.1: [the VirtioFS plugin](manifests/vm-9p-sidecar-mount-plugin.yaml) is written for that version's alpha API.

Check that every node offers KVM (the value must not be `0` or `<none>`):

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,KVM:.status.allocatable.devices\.kubevirt\.io/kvm'
```

## 3. Credentials

Copy the examples. The copies are ignored by Git: never commit them.

```bash
cp -n helmfile/backend.example.yaml helmfile/backend.yaml
cp -n manifests/juicefs-meta-credentials.example.yaml manifests/juicefs-meta-credentials.yaml
cp -n manifests/juicefs-guest-credentials.example.yaml manifests/juicefs-guest-credentials.yaml
cp -n manifests/zerofs-credentials.example.yaml manifests/zerofs-credentials.yaml
cp -n manifests/dittofs-credentials.example.yaml manifests/dittofs-credentials.yaml
```

Replace every `<...>` placeholder. Generate each new value with `openssl rand -hex 24`: the JuiceFS passwords must be alphanumeric. Some values must be the same in several places:

| Value | Where it goes |
| --- | --- |
| RustFS access key and secret key | `backend.yaml`: `rustfs.accessKey` / `rustfs.secretKey` and `juicefs.accessKey` / `juicefs.secretKey`<br>`zerofs-credentials.yaml`: `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`<br>`dittofs-credentials.yaml`: `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`<br>`juicefs-guest-credentials.yaml`: `ACCESS_KEY` / `SECRET_KEY` |
| JuiceFS database password | `backend.yaml`: `juicefs.meta.password`<br>`juicefs-meta-credentials.yaml`: password of `juicefs` |
| JuiceFS guest database password | `juicefs-meta-credentials.yaml`: password of `juicefs_guest`<br>`juicefs-guest-credentials.yaml`: `<password>` inside `META_URL` |
| JuiceFS guest bucket name | `juicefs-guest-credentials.yaml`: `<bucket>` inside `BUCKET`. Use `juicefs-guest`, created in step 4 |
| ZeroFS encryption password | `zerofs-credentials.yaml`: `ZEROFS_PASSWORD` |
| Grafana admin password | `backend.yaml`: `grafana.adminPassword` |

Keep a copy of `ZEROFS_PASSWORD`: without it, the data ZeroFS has written cannot be read.

## 4. Storage layer (helmfile)

Installs RustFS, the S3 storage, with one replica per node, and the CloudNativePG and DittoFS operators.

```bash
(cd helmfile/storage && helmfile apply)
kubectl -n rustfs get pods                 # three pods, all Ready
```

Three buckets must be created by hand: one each for ZeroFS, DittoFS, and the JuiceFS guest filesystem. Open the RustFS console:

```bash
kubectl -n rustfs port-forward svc/rustfs-svc 9000:9000 9001:9001
```

Go to <http://localhost:9001>, log in with the RustFS access key and secret key, and create the buckets `zerofs`, `dittofs`, and `juicefs-guest`. The main JuiceFS bucket (`juicefs`) is created automatically in step 7.

## 5. JuiceFS metadata database (manifests)

JuiceFS keeps file contents in S3 and metadata in PostgreSQL. This creates a PostgreSQL cluster with one instance per node:

```bash
kubectl apply -f manifests/juicefs-meta-credentials.yaml
kubectl apply -f manifests/juicefs-meta.yaml
kubectl -n juicefs get all # make sure everything is running
kubectl -n juicefs get databases.postgresql.cnpg.io   # both must be applied
```

## 6. JuiceFS CSI driver (helmfile)

Installs the driver and the `juicefs-sc` StorageClass:

```bash
(cd helmfile/csi-driver && helmfile apply)
kubectl -n kube-system get pods -l app.kubernetes.io/name=juicefs-csi-driver
kubectl get storageclass juicefs-sc
```

## 7. Filesystem servers (manifests)

These are the servers the test pods and VMs connect to.

| Manifest | What it provides |
| --- | --- |
| [juicefs-pvc.yaml](manifests/juicefs-pvc.yaml) | Shared JuiceFS volume |
| [ganesha-nfs-server.yaml](manifests/ganesha-nfs-server.yaml) | The JuiceFS volume over NFSv4 |
| [zerofs-9p.yaml](manifests/zerofs-9p.yaml) | ZeroFS over 9P |
| [zerofs-nfs.yaml](manifests/zerofs-nfs.yaml) | ZeroFS over NFSv3, with files separate from the 9P one |
| [dittofs.yaml](manifests/dittofs.yaml) | DittoFS over NFSv3 |
| [dittofs-setup-job.yaml](manifests/dittofs-setup-job.yaml) | One-time Job that creates the DittoFS share |

```bash
kubectl apply -f manifests/juicefs-pvc.yaml
kubectl wait pvc/juicefs-pvc --for=jsonpath='{.status.phase}'=Bound --timeout=5m
kubectl apply -f manifests/ganesha-nfs-server.yaml

kubectl apply -f manifests/zerofs-credentials.yaml
kubectl apply -f manifests/zerofs-9p.yaml -f manifests/zerofs-nfs.yaml

kubectl apply -f manifests/dittofs-credentials.yaml -f manifests/dittofs.yaml
kubectl apply -f manifests/dittofs-setup-job.yaml

kubectl rollout status deployment/ganesha-server --timeout=5m
kubectl rollout status deployment/zerofs-9p --timeout=5m
kubectl rollout status deployment/zerofs-nfs --timeout=5m
kubectl -n dittofs wait --for=condition=complete job/dittofs-setup --timeout=5m
```

The JuiceFS guest filesystem has no server: the client runs inside the test VM or pod itself. Only its credentials are needed now:

```bash
kubectl apply -f manifests/juicefs-guest-credentials.yaml
```

If a ZeroFS pod keeps restarting, check that the `zerofs` bucket exists and that the keys match step 3. If the DittoFS Job does not complete, check that the `dittofs` bucket exists and read its logs: `kubectl -n dittofs logs job/dittofs-setup`.

## 8. Monitoring (helmfile)

Installs Prometheus and Grafana with the "My Drive benchmarks" dashboard:

```bash
(cd helmfile/monitoring && helmfile apply)
kubectl -n monitoring port-forward svc/monitoring-grafana 8080:80
```

Open <http://localhost:8080/d/mydrive-benchmarks> and log in as `admin` with the password from step 3.

## Final check

```bash
kubectl get nodes
kubectl get pods -A | grep -vE 'Running|Completed'   # only the header line should remain
kubectl get pvc -A                                   # all Bound
```

The cluster is now ready for the test pods and VMs.
