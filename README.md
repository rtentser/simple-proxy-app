# Simple Web Application with Nginx Reverse Proxy

## Project Description

A simple web application consisting of:
- **Backend**: A Python HTTP server that responds to requests
- **Nginx**: A reverse proxy that accepts requests and forwards them to the backend

## How to Run the Project

### Requirements
- Docker
- Docker Compose

### Running

1. Clone or create the project structure
2. In the project root directory, run:

```bash
docker-compose up -d
```

## Check via curl

```bash
curl http://localhost
```

Expected response:

Hello from Effective Mobile!

## Explanation

User -> Nginx (port 80) -> Backend (port 8000) -> Response

1. The user sends an HTTP request to port 80 on the host machine
2. Nginx (the effective-mobile-nginx container) receives the request on port 80
3. Nginx analyzes the configuration and proxies the request to the backend service
4. The backend (the effective-mobile-backend container) processes the request and returns the response "Hello from Effective Mobile!"
5. Nginx receives the response from the backend and forwards it back to the user