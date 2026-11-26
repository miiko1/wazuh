# Wazuh single-node Docker stack

A Docker Compose deployment of the [Wazuh](https://wazuh.com/) security platform, based on the upstream Wazuh Docker single-node stack. It runs one Wazuh manager, one Wazuh indexer, and one Wazuh dashboard, with persistent storage, TLS between components, health checks, resource limits, and safer default network bindings.

The container images default to **Wazuh 4.14.9**.

> **Important:** this repository currently contains `compose.yml` but not the required `config/` directory or TLS certificates. Complete the bootstrap steps below before starting the stack.

## Stack overview

| Service | Purpose | Default published endpoint |
| --- | --- | --- |
| `wazuh.manager` | Collects and analyzes events, manages agents, and provides the Wazuh API | TCP `1514`, TCP `1515`, UDP `514`; API at `127.0.0.1:55000` |
| `wazuh.indexer` | Stores and indexes security data | Not published to the host |
| `wazuh.dashboard` | Web interface for monitoring, search, and administration | `https://127.0.0.1:8443` |

The manager and dashboard attach to both the `edge` and `data` networks. The indexer attaches only to the internal `data` network. Container state and application data are stored in named Docker volumes.

Additional defaults include automatic container restart, `no-new-privileges`, bounded local logs, startup dependency checks, and CPU, memory, and PID limits.

## Prerequisites

- A Linux Docker host is assumed by the commands in this document.
- Docker Engine with the Docker Compose v2 plugin (`docker compose`, not the legacy `docker-compose`).
- Git and permission to administer Docker.
- At least 4 CPU cores, 8 GB RAM, and 50 GB free disk space, following the [official single-node requirements](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html).

Set the kernel virtual-memory limit required by the indexer:

```bash
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-wazuh-max-map-count.conf
sudo sysctl --system
```

Without this setting, the indexer can fail or become unstable.

## Bootstrap

### 1. Clone this repository

```bash
git clone https://gitea.miikonet.net/miikonet/wazuh.git
cd wazuh
```

### 2. Obtain the matching upstream configuration

The bind mounts in `compose.yml` follow the upstream `single-node/config` layout. Copy configuration from the release matching the container images:

```bash
git clone --depth 1 --branch v4.14.9 \
  https://github.com/wazuh/wazuh-docker.git .wazuh-docker-upstream
cp -a .wazuh-docker-upstream/single-node/config ./config
cp .wazuh-docker-upstream/single-node/generate-indexer-certs.yml ./
rm -rf .wazuh-docker-upstream
```

Review the copied files before use, especially:

```text
config/
├── certs.yml
├── wazuh_cluster/wazuh_manager.conf
├── wazuh_dashboard/opensearch_dashboards.yml
├── wazuh_dashboard/wazuh.yml
└── wazuh_indexer/
    ├── internal_users.yml
    └── wazuh.indexer.yml
```

Keep `generate-indexer-certs.yml` locally for certificate regeneration; it is a helper file, not part of the running application stack.

### 3. Generate TLS certificates

For a test or private deployment using Wazuh's self-signed certificate generator:

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
```

Certificates are written to `config/wazuh_indexer_ssl_certs/`. The Compose file expects certificates for the manager, indexer, dashboard, and admin client, including the root CA and manager-specific CA files.

For production, organization-issued certificates may be used instead. Preserve the expected filenames and mount paths, and ensure certificate subject alternative names match service hostnames such as `wazuh.manager`, `wazuh.indexer`, and `wazuh.dashboard`. Protect all private keys and never commit them to Git.

### 4. Configure secrets and endpoints

Create `.env` in the repository root:

```dotenv
# Required secrets — replace every value before deployment.
INDEXER_PASSWORD=replace-with-a-strong-indexer-password
API_PASSWORD=replace-with-a-strong-api-password
DASHBOARD_PASSWORD=replace-with-a-strong-dashboard-service-password

# Optional service credentials.
API_USERNAME=wazuh-wui
DASHBOARD_USERNAME=kibanaserver

# Loopback-only administrative endpoints (safe defaults).
MANAGER_API_BIND=127.0.0.1
MANAGER_API_PORT=55000
DASHBOARD_BIND=127.0.0.1
DASHBOARD_PORT=8443

# Indexer JVM heap.
OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g
```

Restrict access to `.env`, for example with `chmod 600 .env`, and do not commit it.

**The indexer and dashboard service passwords must agree with the password hashes in `config/wazuh_indexer/internal_users.yml`.** Setting variables in `.env` does not rewrite that mounted file. Before the first start, either retain the upstream test credentials for a disposable local evaluation or update the relevant hashes using the [official Wazuh password-change procedure](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html). For an existing deployment, follow the complete rotation procedure rather than changing only `.env`.

### Environment variable reference

| Variable | Default | Description |
| --- | --- | --- |
| `INDEXER_PASSWORD` | **Required** | Password used by the manager and dashboard to authenticate as indexer `admin` |
| `API_PASSWORD` | **Required** | Password for the Wazuh API user |
| `DASHBOARD_PASSWORD` | **Required** | Password for the dashboard's indexer service user |
| `API_USERNAME` | `wazuh-wui` | Wazuh API username shared by manager and dashboard |
| `DASHBOARD_USERNAME` | `kibanaserver` | Dashboard service account at the indexer |
| `MANAGER_API_BIND` | `127.0.0.1` | Host address on which the manager API is published |
| `MANAGER_API_PORT` | `55000` | Host port for the manager API |
| `DASHBOARD_BIND` | `127.0.0.1` | Host address on which the dashboard is published |
| `DASHBOARD_PORT` | `8443` | Host HTTPS port for the dashboard |
| `OPENSEARCH_JAVA_OPTS` | `-Xms1g -Xmx1g` | Indexer JVM options |
| `WAZUH_MANAGER_IMAGE` | `wazuh/wazuh-manager:4.14.9` | Manager image override |
| `WAZUH_INDEXER_IMAGE` | `wazuh/wazuh-indexer:4.14.9` | Indexer image override |
| `WAZUH_DASHBOARD_IMAGE` | `wazuh/wazuh-dashboard:4.14.9` | Dashboard image override |
| `MANAGER_CPUS` / `MANAGER_MEMORY` / `MANAGER_PIDS` | `2.00` / `2G` / `512` | Manager container limits |
| `INDEXER_CPUS` / `INDEXER_MEMORY` / `INDEXER_PIDS` | `2.00` / `2G` / `512` | Indexer container limits |
| `DASHBOARD_CPUS` / `DASHBOARD_MEMORY` / `DASHBOARD_PIDS` | `1.00` / `1G` / `256` | Dashboard container limits |

Keep all three images on the same Wazuh version. If heap settings are increased, review the indexer's container memory limit and total host capacity as well.

## Start and verify

Validate interpolation and required variables, pull the images, and start the services:

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

The manager waits for a healthy indexer, and the dashboard waits for both services. Initial startup can take several minutes while images are downloaded and indexes are initialized.

Inspect logs when a service is starting or unhealthy:

```bash
docker compose logs -f --tail=100
# Or inspect one service:
docker compose logs -f --tail=100 wazuh.indexer
```

Open **https://localhost:8443** on the Docker host. Sign in as `admin` with the configured indexer admin password. If self-signed certificates are used, the browser will display a certificate warning.

Because the dashboard binds to loopback by default, a remote administrator can use an SSH tunnel instead of exposing it publicly:

```bash
ssh -L 8443:127.0.0.1:8443 user@docker-host
```

Then visit `https://localhost:8443` on the administrator's workstation.

## Connect agents and log sources

Agents reach the manager using the Docker host's resolvable DNS name or IP address. Configure that address during agent installation or in the agent's manager settings, then verify enrollment and connection in the dashboard.

| Port | Protocol | Use |
| --- | --- | --- |
| `1514` | TCP | Agent event traffic |
| `1515` | TCP | Agent enrollment |
| `514` | UDP | Syslog collection, when configured |
| `55000` | TCP | Wazuh manager API; loopback-only by default |
| `8443` | TCP | Dashboard HTTPS; loopback-only by default |

Ports `1514`, `1515`, and `514/udp` are published on all host interfaces by the current Compose file. Use host firewall rules to restrict them to trusted networks. Do not expose the manager API or dashboard by changing their bind address to `0.0.0.0` unless appropriate TLS, authentication, and network controls are in place.

## Routine operations

```bash
# Show service state and health.
docker compose ps

# Restart one service after a configuration change.
docker compose restart wazuh.manager

# Recreate services after changing images, environment, or mounts.
docker compose up -d

# Stop containers without deleting them or their volumes.
docker compose stop

# Remove containers and networks, retaining named volumes.
docker compose down
```

Docker does not dynamically reload mounted configuration. Restart or recreate the affected service after making changes.

## Data, backup, and recovery

Named volumes persist manager configuration and runtime state, Filebeat state, indexer data, and dashboard customization. Back up all of the following together:

- Docker named volumes belonging to the Compose project `wazuh`;
- the complete `config/` directory, including certificate material;
- `.env` or, preferably, the deployment's separately managed secrets;
- any local changes to `compose.yml`.

Store backups encrypted and restrict access because they contain sensitive security telemetry and credentials. Use a consistent backup method—such as an application-aware snapshot or a planned stop before copying volumes—and test restoration on a separate host. List the project's volumes with:

```bash
docker volume ls --filter label=com.docker.compose.project=wazuh
```

> **Destructive operation:** `docker compose down -v` deletes the stack's named volumes and their stored data. Do not use it for routine shutdown, upgrades, or troubleshooting.

## Upgrades

1. Back up volumes, configuration, certificates, and secrets; confirm that restoration works.
2. Review the release notes and deployment changes for the target Wazuh version.
3. Update all three image tags together, either in `compose.yml` or through the image override variables.
4. Compare the target release's upstream `single-node/config` files with local configuration. Merge changes deliberately; do not overwrite local rules, credentials, or certificates.
5. Apply the upgrade and verify health:

   ```bash
   docker compose pull
   docker compose up -d
   docker compose ps
   docker compose logs --tail=200
   ```

`pull_policy: always` checks for updated image content when services are created. Explicit version pins remain important for repeatable upgrades and rollback planning.

## Troubleshooting

### Compose reports missing files under `config/`

The repository is not fully bootstrapped. Repeat the configuration-copy and certificate-generation steps, and run all commands from the repository root so relative bind mounts resolve correctly.

### The indexer is unhealthy or repeatedly restarts

Check `docker compose logs wazuh.indexer`, confirm `vm.max_map_count` is at least `262144`, verify certificate filenames and permissions, and ensure the host has enough memory. Certificate hostname or CA mismatches can also prevent dependent services from becoming healthy.

### The dashboard starts but authentication fails

Confirm that `INDEXER_PASSWORD` and `DASHBOARD_PASSWORD` match the credentials represented in `internal_users.yml`. Changing `.env` alone does not rotate indexer user hashes. Also verify that `API_USERNAME` and `API_PASSWORD` are consistent between manager and dashboard settings.

### The dashboard or API is unreachable from another machine

This is expected with the default `127.0.0.1` bindings. Prefer an SSH tunnel or a correctly secured reverse proxy. Check host firewall rules before changing bind addresses.

### A port is already allocated

Inspect the conflicting host service and change `DASHBOARD_PORT` or `MANAGER_API_PORT` where applicable. Agent and syslog ports require editing the corresponding port mappings in `compose.yml`; update clients and firewall rules at the same time.

### Services are killed or performance is poor

Review Docker and kernel logs for out-of-memory events. Raise container limits or reduce workload only within available host capacity, and keep indexer JVM heap below its container memory limit to leave room for non-heap memory and file caches.

## Security notes

- Replace all upstream example credentials before any non-disposable deployment.
- Never commit `.env`, private keys, generated certificates, or real security telemetry.
- Keep the indexer unpublished and the `data` network internal.
- Retain loopback bindings for administrative interfaces unless remote exposure is deliberately secured.
- Restrict agent, enrollment, and syslog ports with firewall rules.
- Rotate credentials and certificates using a documented, tested process; do not edit only one component.
- Keep Docker, the host OS, and all Wazuh images updated, and test upgrades against backups.

## License

This repository is distributed under the **GNU General Public License v3.0 or later**. See [LICENSE](LICENSE).

Wazuh and its container images are separate upstream works with their own copyrights and license notices. Refer to the [Wazuh Docker repository](https://github.com/wazuh/wazuh-docker) and [Wazuh documentation](https://documentation.wazuh.com/) for upstream project information.
