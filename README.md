cat << 'EOF' > README.md
# Azure Portfolio & Lead Tracker API (`azure-portfolio-api`)

Scalable REST API built with Node.js, Express, and PostgreSQL, architected for high-availability deployment on **Microsoft Azure VM Scale Sets** behind an **Azure Load Balancer**, with event-driven **Azure Functions** notifications.

## Architecture Overview
- **Compute:** Azure VM Scale Set (Auto-bootstrapped via Cloud-Init from `main`)
- **Load Balancing:** Azure Standard Load Balancer with `/api/health` probe
- **Database:** Containerized PostgreSQL with persistent Docker volumes in an isolated private subnet
- **Security:** Strict CORS origin allowlist, NSG subnet isolation, and environment-injected secrets

## API Endpoints
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Returns service status and serving VM hostname |
| `GET` | `/api/tasks` | Retrieves all portfolio inquiries/leads |
| `POST` | `/api/tasks` | Creates a new inquiry and triggers Azure Function alert |
| `PATCH` | `/api/tasks/:id` | Marks an inquiry as reviewed/completed |
| `DELETE` | `/api/tasks/:id` | Deletes an inquiry record |

## Local Development (Docker)
```bash
cp .env.example .env
docker compose up --build