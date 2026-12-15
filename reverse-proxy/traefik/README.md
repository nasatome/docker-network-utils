# Traefik Reverse Proxy

## Security: Cloudflare Trusted IPs

This setup only trusts X-Forwarded-* headers from Cloudflare IPs, preventing IP spoofing attacks.

### How it works

1. `traefik.yml` contains the trusted IP ranges (static config)
2. Ofelia cron updates IPs weekly from [Cloudflare's official list](https://www.cloudflare.com/ips/)
3. Traefik is restarted automatically to apply changes

> **Note**: `forwardedHeaders.trustedIPs` is static configuration in Traefik. Changes require a restart (~5 seconds downtime).

### Manual update

```bash
# Download and apply new IPs manually
curl -sf https://www.cloudflare.com/ips-v4 && curl -sf https://www.cloudflare.com/ips-v6
docker compose restart traefik
```

---

## Optional: fixed Traefik address

By default Docker picks the subnets when the networks are created, so Traefik's
IP can change after a `docker compose down` or a Docker upgrade. If a backend
trusts Traefik by exact address (`set_real_ip_from <ip>/32` and the like), it
silently loses the real client IP when that happens.

`docker-compose.static-ip.yml` pins both networks of this project and Traefik's
address. Enable it from `.env` (example values; see `.env.example`):

```bash
COMPOSE_FILE=docker-compose.yml:docker-compose.static-ip.yml
TRAEFIK_SUBNET=10.250.0.0/24
TRAEFIK_IP_RANGE=10.250.0.128/25
TRAEFIK_IPV4=10.250.0.2
TRAEFIK_DEFAULT_SUBNET=10.250.1.0/24
```

- Without `COMPOSE_FILE` nothing changes. With it, all four values are required.
- `TRAEFIK_IP_RANGE` is where every other container gets its address; keep
  `TRAEFIK_IPV4` inside `TRAEFIK_SUBNET` and outside that range. The range only
  stops automatic allocation from taking Traefik's address; another container
  given an explicit `ipv4_address` can still claim it. The first address of the
  subnet (`.1`) is the gateway.
- Prefer subnets outside Docker's own pools (`172.17-31.x`, `192.168.x` unless
  your daemon sets `default-address-pools`) and outside your LAN/VPN/VPC routes.
  A subnet inside Docker's pools can be taken by another project's network if
  that one is created first, and then Traefik fails with "Pool overlaps".
- Once enabled, never run `docker compose -f docker-compose.yml ...` in this
  directory: an explicit `-f` drops the override. If you already use other
  override files, list them in `COMPOSE_FILE` as well (Windows separator: `;`).

### Switching a running install

Docker cannot change the subnet of an existing network, so the networks have to
be recreated. Containers from other projects that joined `reverse_traefik` keep
it in use and must leave it first: this is a short outage for all of them.

Traefik's Docker provider only refreshes on container start/die/health events,
not when a container joins a network. Reconnect the backends **before** Traefik
starts, or Traefik keeps routing to addresses it can no longer reach.

```bash
NET=reverse_traefik
# 1. Note every attached container and its aliases BEFORE disconnecting.
docker ps -a --filter network=$NET --format '{{.Names}} {{.State}}'
docker inspect -f '{{.Name}} {{range (index .NetworkSettings.Networks "reverse_traefik").Aliases}}{{.}} {{end}}' <container>
# 2. Detach them (all except Traefik). Continue only when none is left attached and,
#    after `down`, both old networks are gone; then recreate WITHOUT starting.
docker network disconnect $NET <container>
docker compose down
docker compose up -d --no-start
# 3. Join them again with the same aliases, then start Traefik and ofelia.
docker network connect --alias <alias> $NET <container>
docker compose up -d
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' $(docker compose ps -q traefik)
```

Stopped containers attached to the old network keep pointing at it and fail on
their next start: start or remove them before switching. To go back, restore
your previous `COMPOSE_FILE` (or remove the five lines from `.env`), then
detach, `docker compose down`, start Traefik first (`docker compose up -d
traefik`), reconnect the others and `docker compose restart traefik` so it
rediscovers them.

---

## Ofelia: Docker Job Scheduler

[Ofelia](https://github.com/mcuadros/ofelia) runs scheduled jobs in Docker containers. Configuration is in `ofelia.ini`.

### Schedule Format

```
seconds minutes hours day-of-month month day-of-week
```

| Field | Values |
|-------|--------|
| seconds | 0-59 |
| minutes | 0-59 |
| hours | 0-23 |
| day-of-month | 1-31 |
| month | 1-12 |
| day-of-week | 0-6 (Sunday=0) |

### Examples

| Schedule | Meaning |
|----------|---------|
| `0 0 18 * * 0` | Every Sunday at 6:00 PM |
| `0 0 0 * * *` | Every day at midnight |
| `0 30 * * * *` | Every hour at :30 |
| `0 0 6 1 * *` | First day of month at 6:00 AM |

### Job Types

**job-run**: Creates a NEW container for each execution (recommended for most tasks)
```ini
[job-run "my-job"]
schedule = 0 0 0 * * *
image = alpine:latest
command = echo "Hello from new container"
```

**job-exec**: Runs command in an EXISTING container
```ini
[job-exec "my-job"]
schedule = 0 0 0 * * *
container = my-container-name
command = echo "Hello from existing container"
```

### Adding a New Cron Job

1. Edit `ofelia.ini`:
```ini
[job-run "my-new-job"]
schedule = 0 0 6 * * 1
image = alpine:latest
command = echo "Runs every Monday at 6 AM"
```

2. Apply changes:
```bash
docker compose restart ofelia
```

3. Check logs:
```bash
docker compose logs -f ofelia
```

### Advanced Options

```ini
[job-run "advanced-example"]
schedule = 0 0 0 * * *
image = alpine:latest
network = reverse_traefik              # Connect to Docker network
volume = /host/path:/container/path    # Mount volumes (can repeat)
volume = /another:/path
environment = MY_VAR=value             # Environment variables
command = sh -c 'echo $MY_VAR'
```

### Finding Container by Service Label

Instead of hardcoding container names, use Docker labels:
```bash
docker ps -q -f label=com.docker.compose.service=traefik
```

This finds the container regardless of the compose project name.

### Discord Notifications

To receive alerts when jobs fail, use the included `scripts/notify-discord.sh` helper.

#### Setup

1. Create Discord webhook (Server Settings → Integrations → Webhooks)

2. Save webhook URL:
```bash
echo "https://discord.com/api/webhooks/ID/TOKEN" > .discord-webhook
chmod 600 .discord-webhook
```

#### Usage in Jobs

Mount the scripts directory and call `notify-discord.sh` on failure:

```ini
[job-run "my-job"]
schedule = 0 0 0 * * *
image = alpine:latest
volume = /path/to/.discord-webhook:/etc/discord-webhook:ro
volume = /path/to/scripts:/scripts:ro
command = sh -c 'do_something || /scripts/notify-discord.sh Job failed - error message here'
```

> **Note**: Ofelia's INI parser mangles quoted strings. Use the script to avoid quoting issues with curl/JSON.

#### Script Details

`scripts/notify-discord.sh` accepts the message as arguments:
```bash
/scripts/notify-discord.sh Your message here without quotes
```

The script reads the webhook URL from `/etc/discord-webhook` (mounted from `.discord-webhook`).

---

### Steps for Linux:

1. Exec Commands

*Change the PROJECT_DIR variable to your address, where you normally store projects.*

`export PROJECT_DIR="/opt/prj";`

`mkdir -p $PROJECT_DIR`

`cd $PROJECT_DIR`

`git clone git@github.com:nasatome/docker-network-utils.git`

```
cd docker-network-utils && \
cd reverse-proxy && \
cd traefik
```

```
cp .env.example .env && \
cp .cloudflare-api.key.example .cloudflare-api.key
```
2. Set variables in .env file

3. Change Password var TRAEFIK_BASIC_AUTH_USERS in .env file; You can use this command:

`docker run --rm httpd:2.4-alpine htpasswd -nbB CHANGE_USER CHANGE_PASSWORD; history -d $(history | tail -1 | awk '{print $1}') ; printf "\n\n"`

4. Check DNS KEY (cloudflare-api.key For Cloudflare Example)

Notes: 

For Traefik Help: 
`docker run --rm traefik:2.4 --help | less` 

Providers for Traefik 2.4
`https://doc.traefik.io/traefik/https/acme/#providers`

#### Other providers example: 
In the .env file change the TRAEFIK_DNS_PROVIDER variable: 
For digital ocean

``` 
TRAEFIK_DNS_PROVIDER=digitalocean
```

Create a file with the same name of TRAEFIK_DNS_PROVIDER, example:
`vi .TRAEFIK_DNS_PROVIDER-api.key`

now the file name looks like this `.digitalocean-api.key`

contains: 

```
DO_AUTH_TOKEN=<token_value>
```

5. Finally: Up the docker compose

`docker-compose pull && docker-compose down -v && docker-compose up -d`
