# FileForge Ansible Provisioning

Ansible automation that provisions and configures the FileForge application server end to end: OS hardening, Docker installation, a monitoring agent, and the application deployment itself - all defined as idempotent, re-runnable roles instead of manual SSH steps.

## What it does

- Hardens the server - updates packages, enables UFW with a default-deny policy, disables SSH password authentication, and runs fail2ban.
- Installs Docker - adds the official Docker apt repository and installs Docker Engine plus the Compose plugin.
- Installs a monitoring agent - downloads and runs Prometheus node_exporter as a systemd service so the host's metrics are scrapeable immediately.
- Deploys the app - clones/updates the FileForge repo and brings the stack up with docker compose.

Running the full playbook turns a bare Ubuntu server into a hardened, monitored, Docker-ready host running FileForge in one command.

## Project structure

.
|-- ansible.cfg
|-- site.yml                        # Top-level playbook
|-- inventory/
|   `-- hosts.ini                   # Target host(s)
|-- group_vars/
|   `-- all.yml                     # Shared variables (ports, app repo, versions)
`-- roles/
    |-- common/                     # OS hardening: UFW, fail2ban, SSH
    |   |-- tasks/main.yml
    |   `-- handlers/main.yml
    |-- docker/                     # Docker Engine + Compose plugin
    |   `-- tasks/main.yml
    |-- monitoring_agent/           # node_exporter as a systemd service
    |   `-- tasks/main.yml
    `-- app_deploy/                # Clone repo + docker compose up
        `-- tasks/main.yml

## Usage

1. Update inventory/hosts.ini with the target server's IP and SSH key.
2. Review group_vars/all.yml for the app repo URL, allowed ports, and tool versions.
3. Run the playbook:

ansible-playbook -i inventory/hosts.ini site.yml

Run a single role in isolation with tags, e.g. only re-deploy the app after a code change:

ansible-playbook -i inventory/hosts.ini site.yml --tags app_deploy

## Security and reliability notes

- UFW defaults to deny and only the ports listed in group_vars/all.yml (SSH, HTTP/S, node_exporter) are opened.
- SSH password authentication is disabled - key-based access only.
- fail2ban is installed and enabled to block brute-force login attempts.
- All tasks are idempotent - the playbook can be re-run safely to reconcile drift.

## Tech stack

Ansible, Ubuntu, UFW, fail2ban, Docker and Docker Compose, Prometheus node_exporter, Git

## Related

This repo provisions the server that runs FileForge (https://github.com/askmuhammadtayyab786-max/fileforge-jenkins-cicd), a Dockerized app deployed via Jenkins CI/CD with Terraform and Prometheus/Grafana monitoring.
