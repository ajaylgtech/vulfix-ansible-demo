# ACME Corp Ansible Infrastructure

Production Ansible playbooks for ACME Corporation.

## Structure

```
.
|-- ansible.cfg
|-- requirements.yml
|-- site.yml
|-- inventory/
|   |-- production.ini
|   `-- staging.ini
|-- group_vars/
|   |-- all.yml
|   |-- webservers.yml
|   `-- docker_hosts.yml
`-- roles/
    |-- common/
    `-- webserver/
```

## Usage

```bash
# Always dry-run first
ansible-playbook -i inventory/production.ini site.yml --check --diff

# Apply
ansible-playbook -i inventory/production.ini site.yml

# Security patches only
ansible-playbook -i inventory/production.ini site.yml --tags security,patch
```

## Security Patches

VulFix Engine auto-generates playbooks in branches named vulfix/{scan_id}.
Review, dry-run, then execute in a maintenance window.
