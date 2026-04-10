# Multi-Play Web Deploy — Ansible Static Site

Deploys a static website to Azure web VMs using a 3-play
Ansible playbook: Install Nginx, Deploy content via copy
module, and Verify HTTP 200.

## Project Structure
static-web/
├── inventory.ini        # web VM IPs — update before running
├── site.yml             # 3-play Ansible playbook
├── files/
│   └── index.html       # static content from Azure-Static-Website
└── README.md
## Pre-requisites

- Azure VMs running (web group — 1 or more Ubuntu 22.04)
- RSA SSH key at ~/.ssh/id_rsa_azure
- Ansible installed in .venv from ansible-onboarding project
- Port 80 open in NSG

## Setup Flow
terraform apply (azure-ansible-lab)
↓
4 new VMs + 4 new IPs
↓
Update azure-ansible-lab/inventory.ini
↓
ansible all -m ping → 4 x SUCCESS
↓
Update static-web/inventory.ini with web1 + web2 IPs
↓
ansible-playbook site.yml → Play 1 + 2 + 3 all pass
↓
Browser confirms HTTP 200 on both web IPs
↓
Take all 6 screenshots
↓
Update submission documents with real IPs
## Quick Start

```bash
# Activate the venv from ansible-onboarding
source ~/projects/ansible-onboarding/.venv/bin/activate

# Update inventory.ini with your web VM IPs
# then run:
cd ~/projects/static-web
ansible web -i inventory.ini -m ping
ansible-lint site.yml
ansible-playbook -i inventory.ini site.yml
```

## Playbook Structure

| Play | Target | What it does |
|---|---|---|
| Play 1 | [web] | Installs nginx — started and enabled |
| Play 2 | [web] | Copies files/index.html to /var/www/html/ |
| Play 3 | localhost | uri module asserts HTTP 200 on all web IPs |

## Content Source

index.html from:
https://github.com/pravinmishraaws/Azure-Static-Website

Live demo:
https://ebstaticwebsite.z29.web.core.windows.net
