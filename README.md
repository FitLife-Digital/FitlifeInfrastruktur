# FitlifeInfrastruktur

Shared Docker Compose infrastructure, API gateway, and observability stack for **FitLife Digital**. Orchestrates the core platform services (MongoDB, RabbitMQ, HashiCorp Vault, Nginx, Loki, Grafana) alongside the four .NET microservices and the frontend.

## Architecture Overview

All containers run on the shared Docker bridge network `fitlife-netvaerk`.

| Service | Image / Build Context | Host Port(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **`frontend`** | `../FitLifeFrontend` | `80` → `80` | Web UI |
| **`nginx`** | `nginx:latest` | `8080` → `80` | API gateway / reverse proxy with CORS handling |
| **`authservice`** | `../AuthService` | `5279` → `8080` | Identity, login, JWT issuing |
| **`memberservice`** | `../member-service` | `5298` → `8080` | Members, memberships, `MemberDeleted` events |
| **`classservice`** | `../class-service` | `5062` → `8080` | Fitness classes, schedules, capacity (`ClassDb`) |
| **`bookingservice`** | `../booking-service` | `5063` → `8080` | Class bookings and cancellations (`BookingDb`) |
| **`mongodb`** | `mongo:latest` | `27017` → `27017` | Persistent MongoDB instance (`mongo-data` volume) |
| **`rabbitmq`** | `rabbitmq:4-management` | `5672`, `15672` | Event broker (AMQP + management UI) |
| **`vault`** | `hashicorp/vault:1.20` | `8200` → `8200` | Secrets management with TLS and UI (`dev` mode) |
| **`loki`** | `grafana/loki:3.5.0` | `127.0.0.1:3100` → `3100` | Centralized log aggregation (localhost only) |
| **`grafana`** | `grafana/grafana:12.0.0` | `127.0.0.1:3000` → `3000` | Log visualization UI (`grafana-data` volume, localhost only) |

## Expected Folder Layout

`docker-compose.yml` builds application services from sibling directories relative to this repository. Ensure exact directory names (important on case-sensitive filesystems):

```text
<parent-folder>/
├── FitlifeInfrastruktur/
├── AuthService/
├── member-service/
├── class-service/
├── booking-service/
└── FitLifeFrontend/
```

## Nginx API Gateway (`nginx/nginx.conf`)

Nginx listens on container port `80` (host `http://localhost:8080`) and uses Docker's embedded DNS resolver (`127.0.0.11`, `valid=10s`, `ipv6=off`) with upstream variables so container restarts and startup ordering do not break routing.

| Path Prefix | Upstream Target |
| :--- | :--- |
| `/api/auth` | `http://authservice:8080` |
| `/api/members` | `http://memberservice:8080` |
| `/api/classes` | `http://classservice:8080` |
| `/api/bookings` | `http://bookingservice:8080` |

* **Proxy headers:** `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`.
* **CORS (all routes):** Allows origin `*`, methods `GET, POST, PUT, PATCH, DELETE, OPTIONS`, and headers `Authorization, Content-Type` (`OPTIONS` preflight returns `204` with `Max-Age: 1728000`).

## Environment Variables (`.env`)

Copy `.env.example` to `.env` (or create `.env` manually) in the repository root and set the following required variables. `.env` is ignored by Git.

| Variable | Used By | Purpose |
| :--- | :--- | :--- |
| `MONGO_PASSWORD` | `mongodb`, all 4 services | Root password for MongoDB user `admin` |
| `RABBITMQ_PASSWORD` | `rabbitmq`, `memberservice`, `bookingservice` | Password for RabbitMQ user `fitlife` |
| `VAULT_TOKEN` | `vault`, all 4 services | Vault dev root token (`VAULT_DEV_ROOT_TOKEN_ID`) |
| `ADMIN_EMAIL` | `authservice` | Admin account email configuration |
| `ADMIN_PASSWORD` | `authservice` | Admin account password configuration |

## Vault TLS & Secret Setup

1. Place your development TLS certificate and key in `vault/`:
   * `vault/cert.pem`
   * `vault/key.pem`
   *(Ignored by Git via `vault/*.pem` and mounted read-only at `/vault/certs`.)*
2. Vault runs with `VAULT_LOCAL_CONFIG` enabling the UI, TLS on `0.0.0.0:8200` (`tls_disable_client_certs: true`), `default_lease_ttl: 168h`, `max_lease_ttl: 720h`, and `IPC_LOCK`.
3. Seed the shared JWT signing secret in Vault (required by services such as `MemberService` at mount `secret`, path `jwt` with keys `Issuer` and `Secret`).

> **Note:** Because `VAULT_DEV_ROOT_TOKEN_ID` starts Vault in dev mode (in-memory storage), secrets must be re-added whenever the `vault` container is recreated.

## Getting Started

```bash
# 1. Create environment file
cp .env.example .env
# Edit .env with your local values

# 2. Add Vault TLS files
# Place cert.pem and key.pem in ./vault/

# 3. Start the full stack
docker compose up -d --build

# 4. Verify running containers
docker compose ps

# 5. View logs / stop stack
docker compose logs -f <service>
docker compose down
```

### Local Addresses

| Component | URL / Address | Credentials / Notes |
| :--- | :--- | :--- |
| **Frontend** | http://localhost | Runs on host port `80` |
| **API Gateway (Nginx)** | http://localhost:8080 | Routes `/api/auth`, `/api/members`, `/api/classes`, `/api/bookings` |
| **AuthService (direct)** | http://localhost:5279 | Mapped to container port `8080` |
| **MemberService (direct)** | http://localhost:5298 | Mapped to container port `8080` |
| **ClassService (direct)** | http://localhost:5062 | Mapped to container port `8080` |
| **BookingService (direct)** | http://localhost:5063 | Mapped to container port `8080` |
| **MongoDB** | `localhost:27017` | User: `admin`, password: `${MONGO_PASSWORD}` (`authSource=admin`) |
| **RabbitMQ AMQP** | `amqp://localhost:5672` | User: `fitlife`, password: `${RABBITMQ_PASSWORD}` |
| **RabbitMQ Management** | http://localhost:15672 | User: `fitlife`, password: `${RABBITMQ_PASSWORD}` |
| **Vault UI / API** | https://localhost:8200 | Self-signed TLS; log in with `${VAULT_TOKEN}` |
| **Loki** | http://127.0.0.1:3100 | Localhost only; receives logs from services on `http://loki:3100` |
| **Grafana** | http://127.0.0.1:3000 | Localhost only; persistent data in `grafana-data` volume |

## Inter-Service Communication

* **Synchronous REST (internal Docker DNS):**
  * `authservice` → `http://memberservice:8080/` (`MemberService__BaseUrl`)
  * `bookingservice` → `http://classservice:8080/` (`ClassService__BaseUrl`)
  * `bookingservice` → `http://memberservice:8080/` (`MemberService__BaseUrl`)
* **Asynchronous messaging:**
  * `memberservice` and `bookingservice` connect to RabbitMQ at `amqp://fitlife:<password>@rabbitmq:5672`.
* **Shared MongoDB instance:** All services connect to `mongodb://admin:<password>@mongodb:27017/?authSource=admin` using separate logical databases (e.g., `ClassDb`, `BookingDb`).

## Persistent Volumes

* `mongo-data` → `/data/db` (MongoDB data)
* `grafana-data` → `/var/lib/grafana` (Grafana settings and dashboards)

## Repository Structure

```text
FitlifeInfrastruktur/
├── nginx/
│   └── nginx.conf
├── vault/               # Place cert.pem and key.pem here (gitignored)
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Known Limitations / Development Notes

* **Vault dev mode & self-signed TLS:** Suitable for local PoC/development only. In production, Vault should use persistent storage, non-root policies/tokens, and a certificate from a trusted CA.
* **Startup ordering:** `depends_on` waits for container start rather than service healthchecks or Vault secret seeding; microservices rely on `restart: on-failure` during startup races.
* **Permissive CORS & direct port exposure:** `nginx.conf` allows `Access-Control-Allow-Origin: *`, and backend/data-store ports are published to the host for local debugging. In production, restrict CORS origins and expose only the gateway/frontend.
* **Unpinned image tags:** `mongodb` and `nginx` use `:latest`; pin versions for reproducible builds.
