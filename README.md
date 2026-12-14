# E-Commerce Microservices Platform

High-availability e-commerce microservices platform built with **FastAPI**, **PostgreSQL**, **Redis**, **Docker Compose**, and **Kubernetes**, with Razorpay payment integration.

## Repository Structure

```text
.
├── src/
│   └── services/          # Microservices (api-gateway, auth, product, cart, order, payment, tests)
├── k8s/                   # Kubernetes manifests and deployment configs
├── scripts/               # Startup, shutdown, and maintenance scripts (run.sh, stop.sh, reset_password.py)
├── docs/                  # Architecture, development, and deployment documentation
├── docker-compose.yml     # Local multi-container orchestration
└── .env.example           # Environment variable template
```

## Quick Start

1. Copy `.env.example` to `.env` and configure your environment variables.
2. Start the full stack with Docker Compose:
   ```bash
   ./scripts/run.sh
   ```
3. Stop the stack:
   ```bash
   ./scripts/stop.sh
   ```

## Documentation

- [Architecture Overview](docs/ARCHITECTURE.md)
- [Development Guide](docs/DEVELOPMENT.md)
- [High-Availability & Automation](docs/HIGH_AVAILABILITY_AUTOMATION.md)
- [Deployment Guide](docs/GITHUB_DEPLOYMENT_GUIDE.md)
