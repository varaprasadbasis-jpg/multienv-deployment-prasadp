• Prerequisites: Docker, Docker Compose, ports 3000, 3001, 3002 available.
• Quick Start & Deployment Steps: Commands used (docker compose up -d --build, docker ps, docker compose down).
• Architecture & Ports: Table mapping Frontend (3000), Dev Backend (3001), and Prod Backend (3002) on bridge network multienv-net.
• Assumptions: Deployed locally on localhost using Nginx for React SPA routing (try_files) and Gunicorn for the production Flask server.
• Troubleshooting: Common fixes (port conflicts, CORS headers, Vite dist vs CRA build directory).
• Screenshots: Embed your images from screenshots/ using ![Docker PS](screenshots/01-docker-ps.png).