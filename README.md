# Multi-Environment Ticket Management Application Deployment

A containerized multi-environment ticket management application featuring a React frontend served via Nginx and two isolated Flask backend services (Development and Production) orchestrated with Docker Compose.

---

## 1. Infrastructure & Environment Specifications

* **Deployment Type:** Local Host Environment (Windows + Docker Desktop / WSL2)
* **Operating System:** Windows 10/11 (64-bit) with WSL2 Backend
* **Container Engine:** Docker Desktop (Docker Engine + Docker Compose v2)
* **Network Configuration:**
  * **Network Name:** `multienv_multienv-net`
  * **Driver:** `bridge` (custom isolated network for inter-service communication)
  * **Subnet / Gateway:** `172.19.0.0/16` / `172.19.0.1`
  * **Connected Containers:** `ticket-frontend`, `ticket-backend-dev`, `ticket-backend-prod`

### Port Mapping & Access URLs

| Service | Container Name | Host Port | Container Port | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Dashboard** | `ticket-frontend` | `3000` | `3000` | `http://localhost:3000` |
| **Development Environment (UI)** | `ticket-frontend` | `3000` | `3000` | `http://localhost:3000/dev` |
| **Production Environment (UI)** | `ticket-frontend` | `3000` | `3000` | `http://localhost:3000/prod` |
| **Development Backend API** | `ticket-backend-dev` | `3001` | `3001` | `http://localhost:3001` |
| **Production Backend API** | `ticket-backend-prod` | `3002` | `3002` | `http://localhost:3002` |

---

## 2. Project Structure

```text
multiEnv/
├── docker-compose.yml
├── README.md
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
├── screenshots/
│   ├── 01-docker-ps.png
│   ├── 02-docker-logs.png
│   ├── 03-network-test.png
│   ├── 04-frontend-dashboard.png
│   ├── 05-dev-endpoint.png
│   └── 06-prod-endpoint.png
└── submission/
    └── submission-info.txt
```

---

## 3. Prerequisites & Dependencies

* **Docker Desktop** installed and running (`docker --version`)
* **Docker Compose** v2+ (`docker compose version`)
* Available local TCP ports: `3000`, `3001`, and `3002`
* **Backend Dependencies:** Python 3.11, Flask, Flask-CORS, python-dotenv, Gunicorn (Production)
* **Frontend Dependencies:** Node.js 18 (build stage), React, Nginx Alpine (runtime stage)

---

## 4. Quick Start & Step-by-Step Deployment Guide

### Step 1: Clone the Repository
```bash
git clone https://github.com[YourUsername]/multienv-deployment-[Name].git
cd multienv-deployment-[Name]
```

### Step 2: Verify Environment Files
Ensure `.env` files exist in both backend directories:
* `backend/dev/.env`:
  ```env
  FLASK_ENV=development
  PORT=3001
  ```
* `backend/prod/.env`:
  ```env
  FLASK_ENV=production
  PORT=3002
  ```

### Step 3: Build and Start All Containers
```bash
docker compose up -d --build
```

### Step 4: Verify Container Health & Logs
```bash
# Check that all 3 containers are Up and healthy
docker ps

# View real-time logs across all services
docker compose logs -f
```

### Step 5: Verify Network Connectivity
```bash
# Inspect custom bridge network and connected containers
docker network inspect multienv_multienv-net
```

### Step 6: Stop and Clean Up (When Finished)
```bash
docker compose down
```

---

## 5. Architecture & Design Choices

* **Development Backend (`backend/dev/Dockerfile`):** Runs on Python 3.11-slim with Flask's debug server (`--debug`) and a local volume bind mount (`./backend/dev:/app`) so code updates reflect immediately during development.
* **Production Backend (`backend/prod/Dockerfile`):** Uses **Gunicorn** WSGI server (`--workers 2`) without host volume mounts for improved concurrency, stability, and security.
* **Frontend (`frontend/Dockerfile`):** Uses a **multi-stage Docker build** (Node 18 Alpine to compile React static assets, Nginx Alpine to serve them) to minimize image size. Nginx is configured with `try_files $uri $uri/ /index.html;` so client-side routes (`/dev` and `/prod`) load cleanly without 404 errors on page refresh.

---

## 6. Assumptions & Limitations

* **Local Host Deployment:** The application is deployed locally on `localhost` rather than a cloud VM; therefore, API endpoints target `http://localhost:3001` and `http://localhost:3002`.
* **Browser-Side Execution:** Because React executes in the user's web browser outside the Docker bridge network, API requests route through mapped host ports (`3001` and `3002`) with `flask-cors` enabled on both backends.
* **Ephemeral Data Storage:** Unless backed by an external database volume, in-memory ticket data resets if backend containers are recreated.

---

## 7. Troubleshooting Guide

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| `failed to connect to the docker API at npipe://...` | Docker Desktop daemon is not running on Windows. | Launch **Docker Desktop**, wait until the engine status turns green, and re-run `docker compose up -d`. |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Another local app is using port `3000`, `3001`, or `3002`. | Find and stop the conflicting process (`netstat -ano \| findstr "3000"`) or update the host port in `docker-compose.yml`. |
| `404 Not Found` when refreshing `/dev` or `/prod` | Nginx looks for a physical directory instead of React Router. | Ensure `try_files $uri $uri/ /index.html;` is present in `/etc/nginx/conf.d/default.conf` inside `frontend/Dockerfile`. |
| Frontend loads but API requests fail (CORS / Network Error) | Backend CORS is disabled or API URL points to internal Docker hostname. | Ensure `CORS(app)` is configured in `app.py` and frontend API URLs point to `http://localhost:3001` and `http://localhost:3002`. |

---

## 8. Testing & Verification Evidence

### Running Containers (`docker ps`)
![Running Containers](screenshots/01-docker-ps.png)

### Service Logs (`docker compose logs`)
![Service Logs](screenshots/02-docker-logs.png)

### Network Inspection (`docker network inspect multienv_multienv-net`)
![Network Inspection](screenshots/03-network-test.png)

### Frontend Dashboard (`http://localhost:3000`)
![Frontend Dashboard](screenshots/04-frontend-dashboard.png)

### Development Environment (`http://localhost:3000/dev`)
![Development Environment](screenshots/05-dev-endpoint.png)

### Production Environment (`http://localhost:3000/prod`)
![Production Environment](screenshots/06-prod-endpoint.png)
