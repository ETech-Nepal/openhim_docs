# 04. Linux Host Installation

## Step 1: Prepare the Host (VPS)

Prerequisites: a fresh VPS with SSH access as a sudo user.

1. Update the system and install packages:

```bash
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install -y ca-certificates curl git jq openssl ufw
curl -fsSL https://get.docker.com | sh
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER" && newgrp docker
```

2. Configure the firewall for domain mode:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp     # ACME HTTP-01 + HTTPS redirect
sudo ufw allow 443/tcp    # Caddy
sudo ufw enable
```

> Warning: Do not open port 5000 in domain mode; clients use `https://openhim.<DOMAIN>` through Caddy. Ports 5001, 8080, 8081, 8083 and 9000 are bound to loopback and are not reachable from the network. Never open 5432, 27017 or any mediator port.

Expected result: `sudo ufw status` shows only 22, 80 and 443 open.
