# home-net

Ansible Infrastructure as Code for the home network (starting with the OpenWrt 25.12 router).

## update secrets

`uv run ansible-vault edit group_vars/routers/vault.yml`

## Dry-run with diff (safe — changes nothing on the router)

```bash
uv run ansible-playbook site.yml --check --diff --ask-vault-pass
```

## Apply changes

```bash
uv run ansible-playbook site.yml --diff --ask-vault-pass
```

