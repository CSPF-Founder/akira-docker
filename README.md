# Akira Docker

Deploy [Akira](https://github.com/CSPF-Founder/akira) with Docker Compose.

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://github.com/CSPF-Founder/akira-docker.git
   cd akira-docker
   ```

2. Create your environment file:
   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and set a strong database password:
   ```bash
   nano .env
   ```

4. Start the containers:
   ```bash
   docker compose up -d
   ```

5. Access Akira at http://localhost:8585/install to complete setup.

6. After installation, create your account at http://localhost:8585/signup

## Configuration

| Variable | Description |
|----------|-------------|
| `DB_USER` | PostgreSQL username |
| `DB_PASS` | PostgreSQL password |
| `DB_NAME` | PostgreSQL database name |
| `FORCE_HTTPS` | Set to `true` if behind HTTPS reverse proxy |

### Optional Environment Variables

These can be added to `docker-compose.yml` under `akira.environment` if needed:

| Variable | Description |
|----------|-------------|
| `ADMIN_EMAIL` | Administrator email |
| `MAIL_LOGIN` | SMTP username |
| `MAIL_PASS` | SMTP password |
| `ALLOW_FORGOT_PASSWORD` | Enable password recovery (`true`/`false`) |
| `ENRICHMENT_API` | API endpoint (default: https://api.tirreno.com) |

## Commands

```bash
# Start
docker compose up -d

# Logs
docker compose logs -f

# Stop
docker compose down

# Stop and remove data
docker compose down -v
```

## Updating

```bash
docker compose pull
docker compose up -d
```

## Database Access

Connect to PostgreSQL:
```bash
docker exec -it akira-db psql -U akira -d akira
```

To expose the database port externally (for pgAdmin, etc.), add to `db` service:
```yaml
ports:
  - "5432:5432"
```

## License

AGPL-3.0 - See [Akira repository](https://github.com/CSPF-Founder/akira) for details.
