# home-net

Ansible Infrastructure as Code for the home network (starting with the OpenWrt 25.12 router).

## Prerequisites

Install Ansible locally via `uv` and install the `community.openwrt` collection (uses OpenWrt's native `ucode` — no Python required on the router):

```bash
uv sync
uv run ansible-galaxy collection install -r requirements.yml
```

## 1. Encrypt your secrets (do this before `git init` / `git commit`)

`group_vars/routers/vault.yml` currently holds your Wi-Fi passphrase, WireGuard private keys, and Route 53 credentials in plaintext. Encrypt it first:

```bash
uv run ansible-vault encrypt group_vars/routers/vault.yml
```

*(To edit secrets later: `uv run ansible-vault edit group_vars/routers/vault.yml`.)*

## 2. Dry-run with diff (safe — changes nothing on the router)

```bash
uv run ansible-playbook site.yml --check --diff --ask-vault-pass
```

## 3. Apply changes

```bash
uv run ansible-playbook site.yml --diff --ask-vault-pass
```

### Targeted updates (using tags)
You can apply a single subsystem without touching the rest:

```bash
# Example: add a new camera to static_leases (updates both DHCP and firewall)
uv run ansible-playbook site.yml --tags dhcp,firewall --diff --ask-vault-pass
```

Available tags: `packages`, `ssh`, `uhttpd`, `system`, `network`, `doh`, `dhcp`, `firewall`, `wireless`, `ddns`, `attendedsysupgrade`, `sqm`, `nlbwmon`, `acme`, `banip`, `watchcat`.

## Layout

* `inventory/hosts.yml` — Router connection details (`192.168.1.1`)
* `group_vars/routers/vars.yml` — All non-secret router configuration (single source of truth)
* `group_vars/routers/vault.yml` — Encrypted secrets (Wi-Fi key, WireGuard keys, AWS Route 53 keys)
* `roles/openwrt/` — Templates and tasks for `/etc/config/*`, Dropbear SSH keys, and `apk` packages
* `site.yml` — Main playbook
