# Bookmark Service Deployment

A containerized microservices architecture for a bookmark management application using Docker Compose, NGINX reverse proxy, and Redis caching.

## Architecture Overview

```mermaid
flowchart LR
    subgraph External
        Client((Client))
    end
    
    subgraph Docker Network ["bookmark_service_network"]
        subgraph Entry Point
            NGINX["NGINX<br/>:80"]
        end
        
        subgraph Services
            Portal["Portal<br/>:3000"]
            BookmarkService["Bookmark Service<br/>:8080"]
        end
        
        subgraph Data Layer
            Redis[("Redis<br/>:6379")]
        end
    end
    
    Client -->|"HTTP :80"| NGINX
    NGINX -->|"/ → html/js"| Portal
    NGINX -->|"/api/bookmark_service/*"| BookmarkService
    Portal -.->|"API calls"| NGINX
    BookmarkService -->|"Cache data"| Redis
```

## System Flow

| Step | Component | Action |
|------|-----------|--------|
| 1 | **Client** | Sends HTTP request to `localhost:80` |
| 2 | **NGINX** | Routes based on URL path |
| 3a | **Portal** | Serves frontend assets for `/` requests |
| 3b | **Bookmark Service** | Handles API requests for `/api/bookmark_service/*` |
| 4 | **Redis** | Provides data caching for the bookmark service |

## Services

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| `nginx` | `nginx:alpine` | 80 | Reverse proxy and request router |
| `portal` | `ebvn/bookmark-app-portal:dev` | 3000 | Frontend web application |
| `bookmark_service` | `johnnyho3820/ebvn-bookmark-repo:dev` | 8080 | Backend REST API |
| `redis_db` | `redis:alpine` | 6379 | In-memory data cache |

## Request Routing

NGINX handles all incoming traffic and routes requests:

- **`/`** → Proxied to Portal (frontend)
- **`/api/bookmark_service/*`** → Proxied to Bookmark Service (backend API)

## Quick Start

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# Stop all services
docker compose down
```

## Environment Variables

The bookmark service requires the following environment variables (configured in `bookmark_service/.env`):

| Variable | Description | Example |
|----------|-------------|---------|
| `REDIS_ADDR` | Redis connection address | `redis_db:6379` |
| `APP_HOSTNAME` | Public-facing hostname | `localhost/api/bookmark_service` |

## Network Configuration

All services communicate through a custom bridge network named `bookmark_service_network`, enabling:

- **DNS Resolution**: Services reference each other by container name (e.g., `redis_db`, `bookmark_service`)
- **Network Isolation**: Services are not directly accessible from outside the Docker network
- **Single Entry Point**: Only NGINX exposes port 80 to the host

## Data Persistence

Redis data is persisted using a named Docker volume `redis_data`.
