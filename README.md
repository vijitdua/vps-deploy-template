# VPS Deploy Template

This directory contains a complete, agnostic boilerplate designed to containerize and deploy *any* application to a Virtual Private Server (VPS) via SSH.

## 1. What This Is

This template abstracts away the complexity of managing infrastructure. It is not just "agnostic" in language/runtime terms; it is designed so you can adapt the `Dockerfile`, `docker-compose.yml`, and service layout to your specific stack *without rewriting the deployment script itself*. If your app can be containerized, you can plug it in and keep the same CI/CD flow, and optionally wire it into your Cloudflare tunnel/template setup when needed. It utilizes:

- **Docker & Docker Compose**: To normalize and customize the runtime. You can edit build steps, services, dependencies, and ports to fit your app (Node, Python, Go, PHP, etc.) while keeping the deployment automation unchanged.
- **GitHub Actions**: To provide continuous integration and continuous deployment (CI/CD). You push to GitHub, and GitHub builds and pushes to your server.
- **Cloudflare Tunnels (Optional)**: To facilitate Zero-Trust networking, allowing your server to serve web traffic without aggressively opening firewall ports (like 80 or 443) to the public web or configuring NGINX on your web-server (assuming you use cloudflare as your DNS provider).

It is a drop-in replacement for standard VPS provisioning.

---

## 2. Setup Guide

To integrate this deployment wrapper into your existing repository:

1. **Copy the Files**: Move the contents of `vps-deploy-template` (`.github`, `docker-compose`, `Dockerfile`) into the absolute root of your project repository.
2. **Configure the Dockerfile**: The generic `Dockerfile` provided is an example representing a standard Node.js application. You **must** rewrite the `Dockerfile` to match the exact build steps of your specific language and framework. The deployment action inherently relies on `docker-compose build`, which heavily relies on your `Dockerfile` exiting successfully.
3. **Configure Docker Compose**:
  - Open `.github/workflows/deploy.yml` and ensure it targets your needed compose file.
  - Edit `docker-compose.yml`. Add or remove dependent services. For example, if your app requires MySQL instead of PostgreSQL, swap the `db` image.
  - Bind your internal ports accordingly.

---

## 3. How Deployment Actually Works internally

When you merge code to a tracked branch (e.g., `production`), the `.github/workflows/deploy.yml` takes over:

1. **Authentication**: GitHub uses the SSH credentials you provided to securely log into your designated VPS. It aggressively rejects unknown host signatures depending on strict keys.
2. **Environment Synchronization**: It physically writes the sensitive `.env` file (which you stored in GitHub Secrets) onto the remote hard drive.
3. **CI Runner Build + VPS Load**: It executes `docker-compose build` on the GitHub Actions runner (not on the VPS), then exports the image(s) as `.tar` artifacts and securely copies them to your server. On the VPS, the workflow uploads `docker-compose.yml`, `.env`,  and loads the image tar(s) with `docker load`, and starts the stack with `docker-compose up -d`. This avoids requiring an intermediary Docker Registry (like Docker Hub) while keeping the VPS runtime simple.
4. **Log Rotation & Security**: The script configures daemon-level log-rotation ensuring that your container's `stdout` logs never infinitely expand and crash your VPS disk.
5. **Zero-Downtime Swap**: `docker-compose up -d` is executed. Docker gracefully replaces the old running container with the new latest tag. Connections hold steady while the swap occurs.

---

## 4. Next Steps: Configuring Variables

Your deployment will fail until GitHub Actions has the necessary authorization constraints applied. 

Head to the deeply detailed **[GitHub Actions README Guide](vps-deploy-template/.github/README.md)** within this folder carefully document the exact Variables and Secrets you must input into your repository settings.