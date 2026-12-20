Multi-Environment Ticket Application — Local Deployment

Deployment Option A: Local Host Environment Setup, Network Configuration, and Infrastructure Specifications.

📋 Table of Contents

## Infrastructure & Environment Specifications

* **Deployment Environment:** Local Host Machine (Windows 10/11 with Docker Desktop & WSL2)
* **Project Directory:** `C:\Users\varap\OneDrive\Documents\multienv`
* **Orchestration Tool:** Docker Compose v2
* **Exposed Application Ports:**
  * `3000/TCP` — Frontend React Dashboard (`http://localhost:3000`, `/dev`, `/prod`)
  * `3001/TCP` — Development Flask Backend (`http://localhost:3001`)
  * `3002/TCP` — Production Flask Backend (`http://localhost:3002`)


### Environment Specifications

| Component | Specification |
| :--- | :--- |
| **Deployment Type** | Local Host Environment (Docker Engine + Docker Compose) |
| **Operating System** | Windows 11 with WSL2 |
| **Hardware Specs** | 4 vCPUs, 8 GB RAM, 50 GB Available Disk |
| **Docker Client Version** | `29.9.3` (API 1.56 \| Go go1.26.10 \| windows/amd64) |
| **Network Name** | `multienv_multienv-net` |
| **Network Driver** | `bridge` (Custom isolated network for inter-service communication) |
| **Subnet / Gateway** | `172.19.0.0/16` / `172.19.0.1` |

Infrastructure & Environment SpecificationsExport to Sheets

Exposed Host Ports


Port / Protocol	Service Description
3000/TCP
	Frontend React Application (Nginx)
3001/TCP
	Development Flask Backend
3002/TCP
	Production Flask Backend (Gunicorn)

Exposed Host PortsExport to Sheets

1. Configure Local Networking & Firewall

Before deploying the containers, verify that host ports 3000, 3001, and 3002 are available on your local machine.

Check Port Availability (Linux / macOS / WSL)

bash
PS C:\Users\varap&gt; wsl
prasad@DESKTOP:/mnt/c/Users/varap$ lsof -i :3000 -i :3001 -i :3002
Use code with caution.

Check Port Availability (Windows PowerShell)

powershell
PS C:\Users\varap&gt; netstat -ano | findstr "3000 3001 3002"
Use code with caution.

2. Network Inspection & Verification

Verify that Docker Compose created the custom isolated bridge network and attached the containers properly.

List Active Docker Networks

### Docker Networks Verification (`docker network ls`)

Command executed:
```powershell
docker network ls
```

| Network ID | Name | Driver | Scope |
| :--- | :--- | :--- | :--- |
| `175750d702e6` | `bridge` | `bridge` | `local` |
| `e70a1ca783dd` | `host` | `host` | `local` |
| `bbdceca92358` | `kind` | `bridge` | `local` |
| `fdeabfb20a3a` | **`multienv_multienv-net`** | **`bridge`** | **`local`** |
| `90fc7183e5e9` | `none` | `null` | `local` |


Inspect multienv_multienv-net

powershell
PS C:\Users\varap\OneDrive\Documents\multienv&gt; docker network inspect multienv_multienv-net
### Network Verification (`docker network inspect multienv_multienv-net`)

* **Network Name:** `multienv_multienv-net`
* **Network ID:** `fdeabfb20a3ac393aaee916addc6adb11552574c49d15a3335cb8b8d832fc9d7`
* **Driver / Scope:** `bridge` / `local`
* **Subnet / Gateway:** `172.19.0.0/16` / `172.19.0.1`
* **Active IP Addresses:** `4` (Gateway + `ticket-frontend`, `ticket-backend-dev`, `ticket-backend-prod`)
* **Connected Frontend Endpoint:** `ticket-frontend` (`ec2e39cdf761082ba81fa4843b6ed0481f2eeeffd7a4405c23e2f3e0b8234b81`)

<details>
<summary>View Raw JSON Output</summary>

```json
[
    {
        "Name": "multienv_multienv-net",
        "Id": "fdeabfb20a3ac393aaee916addc6adb11552574c49d15a3335cb8b8d832fc9d7",
        "Created": "2026-12-20T11:05:38.633333318Z",
        "Scope": "local",
        "Driver": "bridge",
        "IPAM": {
            "Config": [
                {
                    "Subnet": "172.19.0.0/16",
                    "Gateway": "172.19.0.1"
                }
            ]
        },
        "Labels": {
            "com.docker.compose.network": "multienv-net",
            "com.docker.compose.project": "multienv"
        },
        "Containers": {
            "ticket-frontend": {
                "EndpointID": "ec2e39cdf761082ba81fa4843b6ed0481f2eeeffd7a4405c23e2f3e0b8234b81"
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.19.0.0/16": {
                        "IPsInUse": 4,
                        "DynamicIPsAvailable": 65532
                    }
                }
            }
        }
    }
]
```
## 2. Docker Configuration

Each service is containerized with its own dedicated `Dockerfile` and orchestrated through a unified `docker-compose.yml` file.

### A. Backend Development Dockerfile (`backend/dev/Dockerfile`)
Configured with Python 3.11-slim and Flask's built-in development server with debug mode enabled for live code updates during development.

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 3001

ENV FLASK_APP=app.py
ENV FLASK_ENV=development
CMD ["flask", "run", "--host=0.0.0.0", "--port=3001", "--debug"]
```

### B. Backend Production Dockerfile (`backend/prod/Dockerfile`)
Configured with **Gunicorn** (a production-grade WSGI HTTP server) running multiple worker processes for stability, concurrency, and security.

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && pip install --no-cache-dir gunicorn

COPY . .

EXPOSE 3002

CMD ["gunicorn", "--bind", "0.0.0.0:3002", "--workers", "2", "app:app"]
```

### C. Frontend Dockerfile (`frontend/Dockerfile`)
Uses a **multi-stage build** (Node 18 Alpine to compile static React assets, Nginx Alpine to serve them) to minimize image size, with `try_files` configured to support React client-side routing (`/dev` and `/prod`).

```dockerfile
# Stage 1: Build React Application
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Stage 2: Serve with lightweight Nginx
FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html

RUN echo 'server { \
    listen 3000; \
    location / { \
        root /usr/share/nginx/html; \
        index index.html index.htm; \
        try_files uri uri/ /index.html; \
    } \
}' > /etc/nginx/conf.d/default.conf

EXPOSE 3000

CMD ["nginx", "-g", "daemon off;"]
```

### D. Docker Compose Configuration (`docker-compose.yml`)
Defines all three services, attaches environment variable files (`.env`), maps host ports, and connects containers on the isolated `multienv-net` bridge network.

```yaml
services:
  backend-dev:
    build:
      context: ./backend/dev
      dockerfile: Dockerfile
    container_name: ticket-backend-dev
    ports:
      - "3001:3001"
    env_file:
      - ./backend/dev/.env
    volumes:
      - ./backend/dev:/app
    networks:
      - multienv-net
    restart: unless-stopped

  backend-prod:
    build:
      context: ./backend/prod
      dockerfile: Dockerfile
    container_name: ticket-backend-prod
    ports:
      - "3002:3002"
    env_file:
      - ./backend/prod/.env
    networks:
      - multienv-net
    restart: unless-stopped

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: ticket-frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend-dev
      - backend-prod
    networks:
      - multienv-net
    restart: unless-stopped

networks:
  multienv-net:
    driver: bridge
```

### E. Environment Variable Configuration
* **`backend/dev/.env`**:
  ```env
  FLASK_ENV=development
  PORT=3001
  ```
* **`backend/prod/.env`**:
  ```env
  FLASK_ENV=production
  PORT=3002
  ```

---

## 3. Application Deployment

### Step 1: Verify Required Tools
Verify Docker Desktop and Docker Compose v2 are installed and running on Windows 11 (WSL2):
```powershell
docker --version
docker compose version
```

### Step 2: Build and Deploy Services with Docker Compose
Navigate to the project root (`C:\Users\varap\OneDrive\Documents\multienv`) and start all containers in detached mode:
```powershell
docker compose up -d --build

```

### Step 3: Verify All Services Are Running
Confirm that `ticket-frontend`, `ticket-backend-dev`, and `ticket-backend-prod` are running (`Up`) with expected port mappings:
```powershell
docker ps
```

Inspect real-time container startup and runtime logs to verify zero application errors:
```powershell
docker compose logs -f
```

### Step 4: Verify Inter-Service Connectivity & Endpoints
1. **Docker Bridge Network Verification:**
   ```powershell
   docker network inspect multienv_multienv-net
   ```
   *(Confirmed 4 active IPs in subnet `172.19.0.0/16` covering the gateway and all 3 containers).*

2. **Browser & Endpoint Verification:**
   * **Frontend Dashboard:** `http://localhost:3000`
   * **Development Environment:** `http://localhost:3000/dev` (Communicates with `backend-dev` on port `3001`)
   * **Production Environment:** `http://localhost:3000/prod` (Communicates with `backend-prod` on port `3002`)

       ## 4. Testing & Endpoint Verification

All frontend routes (`/` and `/prod`, plus `/dev`) were tested from PowerShell and returned **`HTTP/1.1 200 OK`** (`Content-Type: text/html`), confirming Nginx properly serves the React application and handles client-side routing without `404` errors.

### Endpoint Test Summary

| Endpoint | URL | HTTP Status | Content-Type | Result |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Dashboard** | `http://localhost:3000/` | `200 OK` | `text/html` | Passed |
| **Development Environment** | `http://localhost:3000/dev` | `200 OK` | `text/html` | Passed |
| **Production Environment** | `http://localhost:3000/prod` | `200 OK` | `text/html` | Passed |

### PowerShell `curl` Verification Logs

#### 1. Frontend Root (`http://localhost:3000/`)
```powershell
PS C:\Users\varap\OneDrive\Documents\multienv> curl http://localhost:3000/

StatusCode        : 200
StatusDescription : OK
RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Accept-Ranges: bytes
                    Content-Length: 321
                    Content-Type: text/html
                    Date: Sun, 20 Dec 2026 12:41:15 GMT
                    ETag: "6b27b581-141"
```
#### 2. Production Route (`http://localhost:3000/dev`)
```powershell
PS C:\Users\varap\OneDrive\Documents\multienv> curl http://localhost:3000/prod

StatusCode        : 200
StatusDescription : OK
RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Accept-Ranges: bytes
                    Content-Length: 321
                    Content-Type: text/html
                    Date: Sun, 20 Dec 2026 12:45:14 GMT
                    ETag: "6b27b581-141"

#### 2. Production Route (`http://localhost:3000/prod`)
```powershell
PS C:\Users\varap\OneDrive\Documents\multienv> curl http://localhost:3000/prod

StatusCode        : 200
StatusDescription : OK
RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Accept-Ranges: bytes
                    Content-Length: 321
                    Content-Type: text/html
                    Date: Sun, 20 Dec 2026 12:45:14 GMT
                    ETag: "6b27b581-141"
					

