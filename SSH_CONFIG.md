# CrownLabs SSH Configuration Instructions

Follow these steps to configure SSH access to CrownLabs VMs using a dedicated Ed25519 (elliptic-curve) key, routing every `*.tenant-yxxxxxx` connection through the CrownLabs bastion while saving only the bastion's host fingerprint.

## 1. Generate a dedicated Ed25519 key for CrownLabs

Create a dedicated elliptic-curve key pair (so CrownLabs connections do not fall back to your default SSH keys):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_crownlabs
```

## 2. Register the public key in CrownLabs

Display your public key:

```bash
cat ~/.ssh/id_ed25519_crownlabs.pub
```

Add the printed key to your **CrownLabs account settings** (SSH keys section) so that both the bastion and newly created VMs authorize it.

## 3. Configure `~/.ssh/config`

Add the following block to `~/.ssh/config`, replacing `yxxxxxx` with your Politecnico student/user ID (for example `s360540`):

```sshconfig
# CrownLabs SSH bastion
# Host key fingerprint IS verified and saved in ~/.ssh/known_hosts.
Host crownlabs-bastion ssh-preprod.crownlabs.polito.it
    HostName ssh-preprod.crownlabs.polito.it
    User bastion
    IdentityFile ~/.ssh/id_ed25519_crownlabs
    IdentitiesOnly yes
    StrictHostKeyChecking ask

# CrownLabs tenant VMs (replace yxxxxxx with your student ID, e.g. s360540)
# Routed through the bastion; ephemeral VM fingerprints are NOT saved.
Host *.tenant-yxxxxxx
    User crownlabs
    ProxyJump crownlabs-bastion
    IdentityFile ~/.ssh/id_ed25519_crownlabs
    IdentitiesOnly yes
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
    LogLevel ERROR
```


### What each setting does

- **`IdentityFile ~/.ssh/id_ed25519_crownlabs` + `IdentitiesOnly yes`**: forces SSH to authenticate **only** with the dedicated CrownLabs Ed25519 key on both the bastion and the target VM (ignoring any other keys in `~/.ssh` or `ssh-agent`).
- **`ProxyJump crownlabs-bastion`**: routes every connection matching `*.tenant-yxxxxxx` through `bastion@ssh-preprod.crownlabs.polito.it`. (Matching both `crownlabs-bastion` and `ssh-preprod.crownlabs.polito.it` ensures tools like Ansible that pass `-J bastion@ssh-preprod.crownlabs.polito.it` also pick up these bastion settings.)
- **Bastion `StrictHostKeyChecking ask` + `UserKnownHostsFile ~/.ssh/known_hosts`**: prompts you to verify the bastion's fingerprint on the first connection, saves it to `~/.ssh/known_hosts`, and warns/blocks if it ever changes.
- **VM `StrictHostKeyChecking no` + `UserKnownHostsFile /dev/null` + `LogLevel ERROR`**: avoids saving VM host fingerprints, prevents host-key mismatch errors when connecting to recreated or ephemeral CrownLabs VM instances, and suppresses the `Warning: Permanently added ... to the list of known hosts.` message while still showing actual errors.

## 4. Test the connection

Connect to a running CrownLabs VM without needing `-J` flag:

```bash
ssh instance-<instance>-k3s-node1.tenant-yxxxxxx
```

On the first connection, confirm the **bastion** (`ssh-preprod.crownlabs.polito.it`) fingerprint when prompted. Subsequent connections to any VM in `*.tenant-yxxxxxx` will go directly through the bastion without storing VM fingerprints in `~/.ssh/known_hosts`.
