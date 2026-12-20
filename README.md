bash
uname -a && lscpu | grep "Model name\|CPU(s):" && free -h && docker --version && docker compose version
Use code with caution.
markdown
## 1. Infrastructure & Environment Specifications

* **Deployment Type:** Local Host Environment (Docker Engine + Docker Compose)
* **Operating System:** [e.g., Ubuntu 22.04 LTS / Windows 11 with WSL2 / macOS]
* **Hardware Specs:** [e.g., 4 vCPUs, 8 GB RAM, 50 GB Available Disk]
* **Docker Version:** [e.g., Docker version 27.x.x]
* **Docker Compose Version:** [e.g., Docker Compose version v2.x.x]
* **Network Configuration:**
  * **Network Name:** `multienv_multienv-net`
  * **Driver:** `bridge` (custom isolated network for inter-service communication)
  * **Exposed Host Ports:**
    * `3000/TCP` — Frontend React Application (Nginx)
    * `3001/TCP` — Development Flask Backend
    * `3002/TCP` — Production Flask Backend (Gunicorn)

