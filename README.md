Option A: Local Environment Setup 
1. Configure Local Networking & Firewall
***Host Port Mappings: ports 3000, 3001, and 3002 are free on  local machine before deploying:
bash
***# Check if ports 3000, 3001, or 3002 are already in use (Linux/Mac)

PS C:\Users\varap> wsl
***prasad@DESKTOP: /mnt/c/Users/varap$ lsof -i :3000 -i :3001 -i :3002


powershell
# Check on Windows PowerShell
***netstat -ano | findstr "3000 3001 3002"

Inspect the Created Network (Capture screenshot for Evidence Package):
bash
***docker network ls***
PS C:\Users\varap\OneDrive\Documents\multienv> docker network ls
***NETWORK ID     NAME                    DRIVER    SCOPE
***175750d702e6   bridge                  bridge    local
***e70a1ca783dd   host                    host      local
***bbdceca92358   kind                    bridge    local
***fdeabfb20a3a   multienv_multienv-net   bridge    local
***90fc7183e5e9   none                    null      local

***docker network inspect multienv_multienv-net
PS C:\Users\varap\OneDrive\Documents\multienv> docker network inspect multienv_multienv-net
[
    {
        "Name": "multienv_multienv-net",
        "Id": "fdeabfb20a3ac393aaee916addc6adb11552574c49d15a3335cb8b8d832fc9d7",
        "Created": "2026-12-20T11:05:38.633333318Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.19.0.0/16",
                    "Gateway": "172.19.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Options": {
            "com.docker.network.enable_ipv4": "true",
            "com.docker.network.enable_ipv6": "false"
        },
        "Labels": {
            "com.docker.compose.config-hash": "5ab5cb902f8e7901f6237bb734e87aede85baea3dcf3553f4d7862a51d799a77",
            "com.docker.compose.network": "multienv-net",
            "com.docker.compose.project": "multienv",
            "com.docker.compose.version": "5.7.1"
        },
        "Containers": {
            "4bc6d869c07b2794cf63b4ab4867e5e47086ec13220b565bc7efcb06fec958ba": {
                "Name": "ticket-frontend",
                "EndpointID": "ec2e39cdf761082ba81fa4843b6ed0481f2eeeffd7a4405c23e2f3e0b8234b81",
                "MacAddress": "ca:37:90:b1:be:d5",
                "IPv4Address": "172.19.0.4/16",
                "IPv6Address": ""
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

Infrastructure & Environment Specifications

***Deployment Type:** Local Host Environment (Docker Engine + Docker Compose)
***Operating System:**  Windows 11 with WSL2 
***Hardware Specs:**   4 vCPUs, 8 GB RAM, 50 GB Available Disk]
***Docker VersionClient:
                             Version:           29.9.3
                            API version:       1.56
                            Go version:        go1.26.10
                          OS/Arch:           windows/amd64

 
 ***Network Configuration:**
 ***Network Name:** `multienv_multienv-net`
 ***Driver:** `bridge` (custom isolated network for inter-service communication)
  ***Exposed Host Ports:**
  ***‘3000/TCP` — Frontend React Application (Nginx)
  ***`3001/TCP` — Development Flask Backend
   ***‘3002/TCP` — Production Flask Backend (Gunicorn)