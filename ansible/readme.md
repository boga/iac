# Talos Linux on Unraid — Repeatable VM Installation Guide

This document describes **exactly how to create and install a Talos Linux VM on Unraid**, in a way that reliably boots and produces a working **single-node Kubernetes control plane**.

Follow the steps **in order**. Do **not** skip verification steps.

## Mise Setup

Use `mise` from the repository root before running Ansible commands:

```bash
mise install
mise run ansible-deps
```

This prepares the local control environment:

- Installs the configured Python runtime.
- Creates or uses the project Python environment.
- Installs Python packages from `ansible/requirements.txt`.
- Installs Ansible roles and collections from `ansible/requirements.yml`.

Use this check before running a playbook:

```bash
mise run syntax-looner
```

If Ansible reports missing Python libraries such as `proxmoxer`, rerun:

```bash
mise run ansible-python-deps
```

If Ansible reports missing roles or collections, rerun:

```bash
mise run ansible-galaxy-deps
```

---

## 1. Create the VM in Unraid

### VM settings

- **BIOS**: `OVMF (UEFI)`
    - Reset OVMF variables (fresh)
- **Machine**: `Q35`
- **CPU**: Host passthrough
- **Memory**: ≥ 4 GiB (8 GiB recommended)
- **Network bridge**: `br0`
- **Network model**: `virtio-net`

### Disk (CRITICAL)

- **Primary vDisk size**: **≥ 20 GB** (40 GB recommended)
- **vDisk bus**: `VirtIO`
- **vDisk type**: `raw` or `qcow2`
- **Read/Write**: enabled

> ⚠️ If the disk is not several **GB**, Talos may “install” but will never boot.

### CD-ROM

- Attach the **Talos ISO**  
  (used **only** for installation)

---

## 2. Boot Talos into maintenance mode

Start the VM.

Talos should boot into **maintenance mode** and display:
- Node IP address (example: `192.168.88.26`)
- Maintenance banner

---

## 3. Verify the disk before installing (MANDATORY)

From your workstation:

```bash
talosctl get disks --insecure -n <NODE_IP>
```

### CouchDB for Obsidian LiveSync

The nastromo playbook installs Apache CouchDB Helm chart 4.6.3 as a single CouchDB instance with a 2Gi `nfs-unraid` PVC and a Tailscale HTTPS ingress at `obsidian-db.<tailnet>`. Set `tailscale_tailnet_name` as for the other Tailscale ingresses. Before deployment, add these required variables to the encrypted `group_vars/all/vault.yml` using Ansible Vault (do not put plaintext credentials in Git):

- `couchdb_admin_username`: CouchDB administrator username.
- `couchdb_admin_password`: CouchDB administrator password.
- `couchdb_erlang_cookie`: stable Erlang distribution cookie, kept secret and unchanged across restarts.
- `couchdb_cookie_auth_secret`: a separate stable, secret CouchDB authentication cookie signing key.

For chart 4.6.3's authenticated probes, both the administrator username and password must be nonempty and contain only ASCII letters, digits, `_`, or `-`. The role validates this without displaying their values. Use a sufficiently long, randomly generated password from that alphabet; whitespace and other characters are not supported by this configuration.

Configure LiveSync to use the HTTPS URL and administrator credentials. The CORS configuration permits the Obsidian desktop and mobile origins. This is a single instance; backups are deferred and the PVC is not a backup. Confirm NFS permissions and CouchDB/NFS durability before deployment. Secret or ConfigMap changes require a pod restart; changing the administrator credentials may also require updating existing CouchDB configuration and clients.

The chart creates a new StatefulSet PVC; it does not automatically adopt the previous `couchdb-data` PVC. The role stops before making changes if the legacy `couchdb` Deployment or `couchdb-data` PVC exists. Plan and verify a data migration before explicitly setting `couchdb_legacy_migration_acknowledged: true`; this override acknowledges the risk and does not migrate data. Do not run both workloads against the same data. Keep `couchdb_uuid` stable across upgrades. The old Deployment and PVC are not removed automatically.
