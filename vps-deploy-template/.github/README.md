# GitHub Actions Deployment Guide (VPS Deploy Template)

This repository relies on a robust CI/CD pipeline inside `.github/workflows/deploy.yml`.

To grant GitHub Actions the authority to access your remote VPS and correctly bind your application, you must define the following mappings flawlessly in your repository settings (**Settings > Secrets and variables > Actions**).

---

## 1. Prerequisites: Server & Cloudflare Setup

Before GitHub can deploy to your server, the server must be initialized with Docker.

### 1.1 VPS Initialization (Docker)

Run these commands **after SSH-ing into your VPS** (e.g., `ssh base-user@your-vps-ip`):

```bash
# Keep packages up to date (VPS)
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get autoremove -y

# Install Docker + Docker Compose (VPS)
curl -fsSL https://get.docker.com | sh
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker --version
docker-compose --version
```

### 1.2 Cloudflare Tunnel Generation (Optional)

If using Cloudflare Zero-Trust Tunnels so you don't expose ports, the tunnel must be generated **on your laptop / dev machine**, not on the VPS.

- **Install Cloudflared locally** (example for macOS with Homebrew):
```bash
brew install cloudflared
```

- **Authenticate and create tunnel**:
```bash
cloudflared login
cloudflared tunnel create <tunnel-name>
# NOTE the UUID outputted here! The credentials file is saved at ~/.cloudflared/<UUID>.json

# Route your domain through this tunnel (e.g. cloudflared tunnel route dns my-app api.myapp.com)
cloudflared tunnel route dns <tunnel-name> <your-domain.com>
```

- **Encode credentials for GitHub Secret**:
  You must base64 encode the resulting JSON file into a single uninterrupted string to paste into your `CF_TUNNEL_CRED_B64` secret.

  macOS (BSD base64):
```bash
base64 -i ~/.cloudflared/<UUID>.json | tr -d '\n'
```

  Linux (GNU coreutils):
```bash
base64 -w0 ~/.cloudflared/<UUID>.json
```

---

## 2. The Exhaustive Variables Dictionary

Variables orchestrate the parameters of the Docker environment.

| Variable | Required? | Default | Deep Explanation & Usage Context |
|----------|-----------|---------|----------------------------------|
| `PROJECT` | **YES** | *(None)* | **The Docker Namespace.** This string uniquely identities your application (e.g., `my-custom-api`). It is injected into `docker-compose.yml` to ensure container names and inner network bindings do not clash if you run multiple projects on the same VPS.<br><br>**🚨 IMPORTANT 🚨**: Your `PROJECT` name **MUST NOT** overlap as a substring with other projects on the same VPS. For example, if Project A is `my-app` and Project B is `my-app-api`, the automated dangling image cleanup script will mistakenly detect and delete both when only Project A updates! Ensure names are strictly distinct (e.g. `api-myapp` vs `web-myapp`). |
| `DOMAIN` | **YES** | *(None)* | **The Cloudflare Anchor.** Your public TLD (e.g., `api.example.com`). If you define a `CF_TUNNEL_ID`, this exact string programs the daemon to route incoming public traffic to your local Docker container. |
| `HOST_PORT` | Optional | *(None)* | **The Machine Port.** The port mapped on the VPS host physical network (e.g., `8080`). **Recommended to leave blank in production** if using Cloudflare Tunnels, so the app is strictly internal to the Docker network and not exposed to the public web through VPS-IP:port . |
| `APP_PORT` | **YES** | `3000` | **The Container Port.** The port your application binds to internally (e.g. Express starting on 3001, or Django on 8000). |
| `SSH_AUTH_METHOD` | Optional | `password` | By default, the action uses `sshpass` (password string). If set to `key`, it changes logic algorithms to utilize a Secure Shell RSA/Ed25519 identity key instead. |
| `CF_TUNNEL_ID` | Optional | *(None)* | **Zero-Trust Identifier.** If provided, the workflow spins up a `cloudflared` daemon dynamically inside the docker network, routing traffic via Cloudflare's edge network directly into your container without opening any VPS ingress firewall ports! |
| `APP_CPUS` | Optional | `0.5` | Docker Hard limit on CPU usage. `1.0` equals exactly one CPU core. |
| `APP_MEMORY` | Optional | `400M` | Docker Hard limit on Memory usage. If the application memory leaks past this point, Docker aggressively restarts it. |
| `APP_CPUS_RESERVATION` | Optional | `0.2` | Minimum Docker CPU slice reserved under high system contention. |
| `APP_MEMORY_RESERVATION`| Optional | `200M` | Minimum Docker Memory slice reserved. |

---

## 3. Exhaustive Secrets Dictionary

Secrets are permanently redacted securely via GitHub's vault architecture.

| Secret | Required? | Deep Explanation & Usage Context |
|--------|-----------|----------------------------------|
| `SSH_USERNAME` | **YES** | The administrator or standard user on the Linux VPS used to bridge the connection (e.g., `ubuntu` or `root`). |
| `SSH_HOST` | **YES** | The exact static IP address (e.g., `192.168.1.55`) or verifiable DNS hostname of your VPS. |
| `ENV_FILE` | **YES** | **The Core Brain.** Paste the *entire, raw contents* of your application's production `.env` file here. During the deployment cycle, GitHub Action safely streams this secret into a locked `.env` file upon the target remote server directory, binding it directly to the Docker Compose execution scope. |
| `SSH_PASSWORD` | Conditional | Required if `SSH_AUTH_METHOD` is left as its default `password`. |
| `SSH_PRIVATE_KEY` | Conditional | Required if `SSH_AUTH_METHOD` is explicitly set to `key`. Must be formatted properly including the `-----BEGIN OPENSSH PRIVATE KEY-----` bounding headers. |
| `CF_TUNNEL_CRED_B64` | Conditional | Required if `CF_TUNNEL_ID` is set. See **Section 1.2 Cloudflare Tunnel Generation** above for terminal commands on generating and correctly Base64 encoding this JSON file. |

## 4. Why the `ENV_FILE` Secret is Critical

The generic workflow has no concept of what environmental variables your specific codebase requires. By wrapping your entire file into one GitHub Secret string named `ENV_FILE`, the CI/CD pipeline natively supports deploying APIs with 5 variables or 500 variables natively without editing the YAML actions file.
