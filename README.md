# Multi-Environment Ticket Management Application Deployment

A containerized multi-environment ticket management system featuring a React frontend connected to isolated Flask Development and Production backend services using Docker Compose.

## Architecture & Port Mapping

| Service | Container Name | Internal Port | Host Port | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend (React)** | `ticket-frontend` | `3000` | `3000` | `http://[IP]:3000` |
| **Dev Backend (Flask)** | `ticket-backend-dev` | `3001` | `3001` | `http://[IP]:3000/dev` (API: `:3001`) |
| **Prod Backend (Gunicorn/Flask)** | `ticket-backend-prod` | `3002` | `3002` | `http://[IP]:3000/prod` (API: `:3002`) |

---

## Prerequisites & Infrastructure Setup
* **Environment:** Local Machine / AWS EC2 (Ubuntu 22.04 LTS, `t2.micro` or `t3.small`)
* **Software:** Docker (`v24+`) and Docker Compose (`v2+`)
* **Network / Security Group Inbound Rules (if using EC2):**
  * TCP `22` (SSH)
  * TCP `3000` (Frontend Dashboard)
  * TCP `3001` (Development Backend API)
  * TCP `3002` (Production Backend API)

---

## Step-by-Step Deployment Guide

### 1. Clone the Repository
```bash
git clone https://github.com[YourUsername]/multienv-deployment-[YourName].git
cd multienv-deployment-[YourName]
```

### 2. Configure Environment Variables
Verify that `.env` files exist in `backend/dev/.env` and `backend/prod/.env`. *(If deploying on EC2, update `REACT_APP_DEV_API_URL` and `REACT_APP_PROD_API_URL` in `docker-compose.yml` with your EC2 Public IP).*

### 3. Build and Start Containers
```bash
docker compose up --build -d
```

### 4. Verify Deployment
Check running containers:
```bash
docker ps
```
Inspect service logs:
```bash
docker compose logs -f
```

---

## Testing & Verification Steps
1. **Container Health:** Confirm all 3 containers (`ticket-frontend`, `ticket-backend-dev`, `ticket-backend-prod`) show status `Up`.
2. **Inter-Container Networking:**
   ```bash
   docker exec -it ticket-frontend wget -qO- http://backend-dev:3001
   docker exec -it ticket-frontend wget -qO- http://backend-prod:3002
   ```
3. **Browser Verification:**
   * Open `http://localhost:3000` (Main Dashboard)
   * Open `http://localhost:3000/dev` (Create/test ticket in Development environment)
   * Open `http://localhost:3000/prod` (Create/test ticket in Production environment)

---

## Troubleshooting Guide
* **Frontend cannot reach backend (`Network Error` / `CORS`):** Ensure `flask-cors` is enabled in both `app.py` files and Flask binds to `0.0.0.0`.
* **Port already in use:** Stop conflicting local processes (`sudo lsof -i :3000`) or restart Docker (`docker compose down && docker compose up -d`).
* **React app still pointing to `localhost` on EC2:** Rebuild with `--no-cache` (`docker compose build --no-cache frontend`) since React bakes environment variables at build time.

---

## Assumptions Made
* Both Flask applications expose their APIs on `0.0.0.0` inside their respective containers.
* React Router handles client-side routing for `/dev` and `/prod` paths.

---

## Evidence & Screenshots
* **Running Containers (`docker ps`):** `screenshots/docker-ps.png`
* **Frontend Dashboard:** `screenshots/frontend-dashboard.png`
* **Dev Environment:** `screenshots/dev-env.png`
* **Prod Environment:** `screenshots/prod-env.png`
* **Service Logs:** `screenshots/service-logs.png`
