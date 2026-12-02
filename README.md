# Multi-Service Reverse Proxy with Docker & Nginx Proxy Manager

An Infrastructure-as-Code (IaC) setup demonstrating how to host multiple isolated web applications behind a single public IP address using Docker and Nginx Proxy Manager (NPM).

## Architecture

Internet (Client) -> Port 80/443 -> Nginx Proxy Manager (Admin UI: Port 81)
  ├── simple.example.com -> site1_simple (yeasy/simple-web)
  └── tetris.example.com -> site2_simple (bsord/tetris)

- Nginx Proxy Manager (npm): Routes incoming HTTP/HTTPS requests based on the Host header to the correct backend container over an isolated Docker bridge network (proxy-net).
- Backend Services (site1_simple, site2_simple): Containerized web applications without directly exposed public ports.

## Quick Start

1. Clone the repository:
   git clone [https://github.com/](https://github.com/)<your-username>/docker-reverse-proxy-lab.git
   cd docker-reverse-proxy-lab

2. Start the stack:
   docker compose up -d

3. Open http://<server-ip>:81 to configure Proxy Hosts and immediately change the default administrator credentials.
