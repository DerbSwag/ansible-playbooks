# RUNBOOK — ansible-playbooks

> Procedures for hybrid lab automation (Home Lab + Company Lab)
> Updated: 2026-06-15

## Quick Reference

| Item | Value |
|------|-------|
| Tool | Ansible |
| Targets | Docker hosts, FastAPI apps, Monitoring stack, Security hardening |
| Environments | Home Lab, Company Lab |
| Inventory | `inventory/` directory |

---

## Procedures

### 1. Run a Playbook

```bash
ansible-playbook -i inventory/<env>.yml playbooks/<playbook>.yml
```

### 2. Dry Run (Check Mode)

```bash
ansible-playbook -i inventory/<env>.yml playbooks/<playbook>.yml --check --diff
```

### 3. Deploy Docker Services

```bash
ansible-playbook -i inventory/homelab.yml playbooks/docker-deploy.yml
```

### 4. Apply Security Hardening

```bash
ansible-playbook -i inventory/<env>.yml playbooks/security-hardening.yml
```

### 5. Troubleshooting

| Symptom | Fix |
|---------|-----|
| SSH connection refused | Check SSH key, verify host is up, check inventory IP |
| Permission denied | Ensure `become: yes` and sudo password configured |
| Module not found | `ansible-galaxy collection install <collection>` |

---

## Secrets & Security

- SSH keys: `~/.ssh/` (never commit)
- Vault passwords: `ansible-vault` encrypted files
- ห้าม commit: plaintext passwords, private keys

---

## Related Docs

- `README.md` — playbook listing and usage
