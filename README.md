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
