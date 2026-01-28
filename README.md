# Docker Compose – Container Networking

## Project Overview
This project demonstrates how containers communicate with each other in Docker Compose using service names instead of IP addresses.

## Services
- backend: Nginx web server
- frontend: Curl container used to send HTTP requests

## Key Concept
Docker Compose creates a private network and internal DNS that allows services to communicate using service names.

## Steps
- Started multi-container app using Docker Compose
- Entered frontend container
- Accessed backend service using http://backend

## Commands Used
```bash
docker compose up -d
docker compose exec frontend sh
curl http://backend

