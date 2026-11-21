<div align="center">
  <h1>arr-stack</h1>
  <p><strong>A Docker Compose media server and automation stack.</strong></p>
</div>

arr-stack combines a media server and the applications used to find, download, organize, and request media. It is split into two Compose projects so the core services and the automation services can be managed independently.

## Services

### Core stack

| Service | Container | Host port | Purpose |
| :--- | :--- | :--- | :--- |
| Jellyfin | `jellyfin` | `8096` | Media streaming and library management |
| Portainer | `portainer` | `9000`, `9443` | Docker container and stack management |
| qBittorrent | `qbittorrent` | `8080`, `6881` (TCP/UDP) | Torrent downloads |
| Dozzle | `aldmar-dozzle` | `8081` | Real-time Docker container logs |
| Jellystat | `jfstat` | `3000` | Jellyfin watch history and statistics |
| PostgreSQL | `jellystat-db` | none published | Database for Jellystat |

### Automation stack

| Service | Container | Host port | Purpose |
| :--- | :--- | :--- | :--- |
| Prowlarr | `arr-prowlarr` | `9696` | Indexer management and synchronization |
| Radarr | `arr-radarr` | `7878` | Movie discovery and library management |
| Sonarr | `arr-sonarr` | `8989` | TV-series discovery and library management |
| Bazarr | `arr-bazarr` | `6767` | Subtitle discovery and management |
| Cleanuparr | `arr-cleanuparr` | `11011` | Download and media cleanup automation |
| FlareSolverr | `arr-flaresolverr` | `8191` | Cloudflare challenge resolution |
| Seerr | `arr-seerr` | `5055` | User media requests |
| Maintainerr | `arr-maintainerr` | `6246` | Rules-based media library cleanup |

## Repository layout

```text
arr-stack/
├── .env.example
├── stacks/
│   ├── core/docker-compose.yml
│   └── arr/docker-compose.yml
└── README.md
```

The root `.env` file is shared by both Compose files and is excluded by `.gitignore`.

## Prerequisites

- Docker Engine or Docker Desktop
- Docker Compose v2 (`docker compose`)
- An external Docker network named `arr-network`
- Enough local storage for configuration, downloads, and media
- A host with a Linux-compatible `/dev/dri` device if Jellyfin hardware transcoding is required

Create the shared external network once:

```bash
docker network create arr-network
```

The network command is not destructive; Docker reports that the network already exists if it is run again.

## Configuration

Copy the environment template:

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Required | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `PUID` | Yes | UID used by LinuxServer containers | `1000` |
| `PGID` | Yes | GID used by LinuxServer containers | `1000` |
| `TZ` | Yes | IANA timezone used by the containers | `Europe/Tallinn` |
| `MEDIA_PATH` | Yes | Absolute host path for media and downloads | `/srv/media` |
| `CONFIG_PATH` | Yes | Absolute host path for persistent application configuration | `/srv/appdata` |
| `JELLYSTAT_DB_PASSWORD` | For Jellystat | Password for the Jellystat PostgreSQL database | a generated password |
| `JELLYSTAT_JWT_SECRET` | For Jellystat | Secret used to sign Jellystat sessions | a generated secret |

Find your UID and GID with:

```bash
id
```

Generate Jellystat secrets rather than committing predictable values:

```bash
openssl rand -base64 32
```

Use different generated values for `JELLYSTAT_DB_PASSWORD` and `JELLYSTAT_JWT_SECRET`.

> `TZ` falls back to `UTC` in most services and `Europe/Tallinn` in Jellystat when it is omitted.

### Storage layout

With `MEDIA_PATH=/srv/media` and `CONFIG_PATH=/srv/appdata`, the stacks use these host paths:

| Container path | Host path | Used by |
| :--- | :--- | :--- |
| `/media` | `${MEDIA_PATH}/media` | Jellyfin; Bazarr |
| `/downloads` | `${MEDIA_PATH}/downloads` | qBittorrent; Cleanuparr |
| `/data` | `${MEDIA_PATH}` | Radarr; Sonarr |
| `${CONFIG_PATH}/<service>/...` | Host configuration directory | Each application and database |

Do not rename the paths in `.env` while containers are running. If paths are changed, stop the stacks and update application settings and existing container mount paths consistently.

### Shared network behavior

Most services connect to the external `arr-network`, including qBittorrent, Jellystat, Prowlarr, Radarr, Sonarr, Bazarr, Cleanuparr, FlareSolverr, Seerr, and Maintainerr. Portainer and Jellyfin currently use Compose-generated default networks. This does not prevent the Compose files from being started, but it means they are not addressable by `arr-network` service names unless their Compose files are updated to attach them explicitly.

## Deployment

Run the following commands from the repository root.

Start the core stack:

```bash
docker compose --env-file .env -f stacks/core/docker-compose.yml up -d
```

Start the automation stack:

```bash
docker compose --env-file .env -f stacks/arr/docker-compose.yml up -d
```

Check running containers and status:

```bash
docker compose --env-file .env -f stacks/core/docker-compose.yml ps
docker compose --env-file .env -f stacks/arr/docker-compose.yml ps
```

Web interfaces:

| Service | URL |
| :--- | :--- |
| Jellyfin | `http://<host>:8096` |
| Portainer | `http://<host>:9000` or `https://<host>:9443` |
| qBittorrent | `http://<host>:8080` |
| Dozzle | `http://<host>:8081` |
| Jellystat | `http://<host>:3000` |
| Prowlarr | `http://<host>:9696` |
| Radarr | `http://<host>:7878` |
| Sonarr | `http://<host>:8989` |
| Bazarr | `http://<host>:6767` |
| Cleanuparr | `http://<host>:11011` |
| FlareSolverr | `http://<host>:8191` |
| Seerr | `http://<host>:5055` |
| Maintainerr | `http://<host>:6246` |

## Initial integration

After the containers are running:

1. Open Jellyfin and create an administrator account, add media libraries, and add `/media` as the library path.
2. Open qBittorrent and configure the default download directory. The container's shared download path is `/downloads`.
3. Open Prowlarr and add your indexers.
4. Open Radarr and Sonarr, add Prowlarr as the indexer source, and point each application to the media and download paths that match the mounts.
5. Add Radarr and Sonarr to Bazarr for subtitle discovery.
6. Open Seerr, connect it to Jellyfin, Radarr, and Sonarr, and allow the accounts or permissions you want.
7. Open Jellystat and connect it to your Jellyfin server.
8. Configure Cleanuparr and Maintainerr with the applications and cleanup rules you intend to use.
9. Configure FlareSolverr as a proxy in Prowlarr or indexer integrations that require it.

### Path mapping example

Radarr and Sonarr see the host media directory at `/data`, qBittorrent and Cleanuparr see downloads at `/downloads`, and Jellyfin/Bazarr see the media library at `/media`. Configure download clients and remote-path mappings consistently; container paths differ between applications in this repository.

For example, a host layout might be:

```text
/srv/media/
├── downloads/
├── media/
│   ├── movies/
│   └── tv/
```

Keep completed downloads and library files on the same underlying storage when possible to avoid copy-heavy imports.

## Management

View logs:

```bash
docker compose --env-file .env -f stacks/core/docker-compose.yml logs -f
docker compose --env-file .env -f stacks/arr/docker-compose.yml logs -f
```

Follow one container:

```bash
docker logs -f jellyfin
docker logs -f arr-sonarr
```

Stop the stacks:

```bash
docker compose --env-file .env -f stacks/arr/docker-compose.yml down
docker compose --env-file .env -f stacks/core/docker-compose.yml down
```

Update to the latest images declared in the Compose files:

```bash
docker compose --env-file .env -f stacks/core/docker-compose.yml pull
docker compose --env-file .env -f stacks/core/docker-compose.yml up -d

docker compose --env-file .env -f stacks/arr/docker-compose.yml pull
docker compose --env-file .env -f stacks/arr/docker-compose.yml up -d
```

All Compose services use `latest` except PostgreSQL, which uses `15-alpine`. `pull` followed by `up -d` recreates changed containers while retaining named host-path configuration.

## Security and permissions

- Expose only the ports you need, preferably behind a firewall or reverse proxy.
- Bind management tools and the admin interfaces to private networks or a VPN whenever possible.
- Portainer has access to the Docker socket and is equivalent to host-level administrative access.
- Dozzle has read-only access to the Docker socket and exposes container logs.
- Jellystat requires `JELLYSTAT_DB_PASSWORD` and `JELLYSTAT_JWT_SECRET` to remain stable after initialization.
- Ensure `PUID` and `PGID` own the directories under `CONFIG_PATH` and `MEDIA_PATH`.
- Changing ownership and permissions recursively can affect unrelated data; inspect paths before applying a broad `chown`.

For permission changes, verify the UID/GID and absolute host paths in `.env`, then apply ownership only to the configuration and media directories you intend to modify. Avoid broad recursive changes outside the stack paths.

## Troubleshooting

### External network is missing

If Compose reports that `arr-network` does not exist, create it:

```bash
docker network create arr-network
```

### Container paths or permissions are incorrect

1. Confirm `.env` contains absolute paths.
2. Confirm `PUID` and `PGID` match the owning user and group.
3. Confirm the host directories exist and are writable.
4. Check container logs for the specific service.

### `/dev/dri` is unavailable

Jellyfin may fail to start on a host that has no `/dev/dri` device. If hardware transcoding is not available on that host, remove this volume/device mapping from `stacks/core/docker-compose.yml`:

```yaml
    devices:
      - /dev/dri:/dev/dri
```

### Jellystat database initialization fails

Do not change `JELLYSTAT_DB_PASSWORD` after PostgreSQL initializes the data directory. To inspect the database and application logs:

```bash
docker logs jellystat-db
docker logs jfstat
```
