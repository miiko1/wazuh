# Wazuh single-node Docker stack

A Docker Compose deployment of the [Wazuh](https://wazuh.com/) security platform, based on the upstream Wazuh Docker single-node stack. It runs one Wazuh manager, one Wazuh indexer, and one Wazuh dashboard on a single Linux Docker host.

The container images default to **Wazuh 4.14.9**. The stack includes persistent storage, TLS between components, health checks, resource limits, bounded logs, and loopback-only administrative endpoints.

> **Important:** this repository contains `compose.yml` but not the required `config/` directory or TLS certificates. Complete every bootstrap step before starting the stack.
>
> **Security:** the quick-start values below are Wazuh's public upstream demo credentials. Use them only for a disposable local evaluation. Complete [Change the default credentials](#change-the-default-credentials) before a production or shared deployment.

**On the homelab estate** this stack is the intended Wazuh deployment on the Docker host (192.168.1.50): Caddy fronts the loopback-bound dashboard at `wazuh.miikonet.net` → `https://192.168.1.50:8443` (skip-verify, self-signed certs). As of 2026-12-23 no Wazuh containers are running on that host — the Dockhand stack directory there currently holds a clone of upstream `wazuh/wazuh-docker`, not this repo — so deploy this repo's stack explicitly (bootstrap below, then `docker compose up -d`) before pointing agents at it.

## Contents

- [Stack overview](#stack-overview)
- [Prerequisites](#prerequisites)
- [Bootstrap](#bootstrap)
- [Start and verify](#start-and-verify)
- [Change the default credentials](#change-the-default-credentials)
- [Connect agents and log sources](#connect-agents-and-log-sources)
- [Routine operations](#routine-operations)
- [Data, backup, and recovery](#data-backup-and-recovery)
- [Upgrades](#upgrades)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)
- [References](#references)
- [Support](#support)
- [License](#license)

## Stack overview

| Service | Purpose | Default published endpoint |
| --- | --- | --- |
| `wazuh.manager` | Collects and analyzes events, manages agents, and provides the Wazuh API | TCP `1514`, TCP `1515`, UDP `514`; API at `127.0.0.1:55000` |
| `wazuh.indexer` | Stores and indexes security data | Not published to the host |
| `wazuh.dashboard` | Web interface for monitoring, search, and administration | `https://127.0.0.1:8443` |

The manager and dashboard attach to both the `edge` and `data` networks. The indexer attaches only to the internal `data` network. Container state and application data are stored in named Docker volumes.

```
                    host
 1514/tcp ──┐  agent events
 1515/tcp ──┤  agent enrollment          ┌─────────────────────────────┐
  514/udp ──┼──────────────────────────► │ wazuh.manager ──┐           │
 55000/tcp ─┤  API (loopback bind)       │ wazuh.dashboard │           │
  8443/tcp ─┘  dashboard (loopback bind) └───┬─────────────┴───────┐   │
                                             │ edge net            │   │
                                     ┌───────▼───────┐    ┌────────▼─┐ │
                                     │ wazuh.indexer │◄───│ (both)   │ │
                                     │  (internal    │    └──────────┘ │
                                     │   data net)   │                 │
                                     └───────────────┘                 │
   volumes: manager state x9, filebeat x2, indexer data, dashboard x2  │
   config/ (bind, ro): TLS certs + cluster/indexer/dashboard configs   ─┘
```

Additional defaults include automatic container restart, `no-new-privileges`, bounded local logs, startup dependency checks, and CPU, memory, and PID limits.

This is a single-node deployment, not a highly available cluster. It does not configure host firewall rules, a reverse proxy, automated backups, or an external secret manager.

## Prerequisites

- A Linux Docker host is assumed by the commands in this document.
- Docker Engine with the Docker Compose v2 plugin (`docker compose`, not the legacy `docker-compose`).
- Git and permission to administer Docker.
- At least 4 CPU cores, 8 GB RAM, and 50 GB free disk space, following the [Wazuh 4.14 single-node requirements](https://documentation.wazuh.com/4.14/deployment-options/docker/wazuh-container.html#prerequisites).

Check the installed tools:

```bash
git --version
docker version
docker compose version
```

Set the kernel virtual-memory limit required by the indexer:

```bash
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-wazuh-max-map-count.conf
sudo sysctl --system
sysctl -n vm.max_map_count
```

The final command must print `262144` or a larger value. Without this setting, the indexer can fail or become unstable.

## Bootstrap

Run all commands from the repository root unless stated otherwise.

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

Run the copy command only when `./config` does not already exist. On an existing deployment, compare and merge configuration instead of overwriting local rules, credentials, or certificates.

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

Keep `generate-indexer-certs.yml` locally for deliberate certificate regeneration; it is a helper file, not part of the running application stack.

### 3. Generate TLS certificates

For a test or private deployment using Wazuh's self-signed certificate generator:

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
```

Certificates are written to `config/wazuh_indexer_ssl_certs/`. Before starting the stack, confirm that the directory contains:

```text
admin-key.pem
admin.pem
root-ca-manager.pem
root-ca.pem
wazuh.dashboard-key.pem
wazuh.dashboard.pem
wazuh.indexer-key.pem
wazuh.indexer.pem
wazuh.manager-key.pem
wazuh.manager.pem
```

For production, organization-issued certificates may be used instead. Preserve the expected filenames and mount paths, and ensure certificate subject alternative names match service hostnames such as `wazuh.manager`, `wazuh.indexer`, and `wazuh.dashboard`. Include any external DNS name used to access the dashboard in its certificate.

Protect all private keys and never commit generated certificates. Regenerating certificates can overwrite existing material and disrupt a running deployment; back up the configuration first rather than using generation as a general troubleshooting step.

### 4. Configure secrets and endpoints

Create `.env` in the repository root (`.env.example` lists every variable with its default) and set the passwords. For a **disposable local evaluation only**, use:

```dotenv
# Public upstream demo credentials. Do not use for production or shared systems.
INDEXER_PASSWORD=SecretPassword
API_PASSWORD=MyS3cr37P450r.*-
DASHBOARD_PASSWORD=kibanaserver

# Default service accounts.
API_USERNAME=wazuh-wui
DASHBOARD_USERNAME=kibanaserver

# Loopback-only administrative endpoints.
MANAGER_API_BIND=127.0.0.1
MANAGER_API_PORT=55000
DASHBOARD_BIND=127.0.0.1
DASHBOARD_PORT=8443

# Indexer JVM heap.
OPENSEARCH_JAVA_OPTS="-Xms1g -Xmx1g"
```

These demo values match the password hashes and dashboard configuration in the Wazuh 4.14.9 upstream files.

Restrict access to `.env` and do not commit it:

```bash
chmod 600 .env
```

For a non-disposable deployment, use unique passwords and complete [Change the default credentials](#change-the-default-credentials). **Changing `.env` alone does not update Wazuh's stored credentials.**

### Environment variable reference

| Variable | Default | Description |
| --- | --- | --- |
| `INDEXER_PASSWORD` | **Required** | Password used by the manager and dashboard to authenticate as indexer `admin` |
| `API_PASSWORD` | **Required** | Password for the Wazuh API user; must also match the dashboard's mounted Wazuh configuration |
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

The `.env` file supplies values for Compose interpolation. Compose passes credentials to containers only because `compose.yml` explicitly maps them under `environment`. The file is not encrypted and is not an external secret manager.

## Start and verify

Validate interpolation and required variables without printing resolved credentials:

```bash
docker compose config --quiet
```

Pull the images and start the services:

```bash
docker compose pull
docker compose up -d --wait --wait-timeout 300
docker compose ps
```

The manager waits for a healthy indexer, and the dashboard waits for both services. Initial startup can take several minutes while images are downloaded and indexes are initialized. The expected result is three healthy services.

If startup times out or a service is unhealthy, inspect its state and logs before retrying:

```bash
docker compose ps
docker compose logs --tail=100
# Or inspect one service:
docker compose logs --tail=100 wazuh.indexer
```

Open **[https://localhost:8443](https://localhost:8443)** on the Docker host. For the disposable evaluation, sign in as `admin` with the demo password `SecretPassword`. If self-signed certificates are used, the browser will display a certificate warning.

Treat the output of `docker compose config` as sensitive because it contains resolved credentials. Do not upload it to issues or public CI artifacts.

Because the dashboard binds to loopback by default, a remote administrator can use an SSH tunnel instead of exposing it publicly. Run this command on the administrator's workstation:

```bash
ssh -L 8443:127.0.0.1:8443 user@docker-host
```

Replace `user@docker-host` with the actual SSH destination. Keep the session open, then visit `https://localhost:8443` on the workstation.

## Change the default credentials

Use the official [Wazuh 4.14 Docker password-change procedure](https://documentation.wazuh.com/4.14/deployment-options/docker/changing-default-password.html), adapted to this repository's environment variables. Review that procedure before starting, and use the instructions for the exact target version when upgrading.

Credentials must be changed in every location used by their components:

| Identity | Required coordinated changes |
| --- | --- |
| Indexer `admin` | Set `INDEXER_PASSWORD` in `.env` and apply a new `admin` hash in `config/wazuh_indexer/internal_users.yml` using Wazuh's procedure |
| Indexer `kibanaserver` | Set `DASHBOARD_PASSWORD` in `.env` and apply a new `kibanaserver` hash in `config/wazuh_indexer/internal_users.yml` using Wazuh's procedure |
| Wazuh API `wazuh-wui` | Set `API_PASSWORD` in `.env` and update the matching host's `password` in `config/wazuh_dashboard/wazuh.yml` |

Before rotating credentials:

1. Use a maintenance window and back up the configuration, secrets, and named volumes.
2. Log out of the dashboard; persistent session cookies can cause errors after password changes.
3. Choose unique passwords that satisfy Wazuh 4.14's length and complexity requirements.
4. Change one indexer user at a time and apply each new hash with Wazuh's `securityadmin.sh` procedure.
5. Recreate affected services with `docker compose up -d`, then verify dashboard sign-in, indexer authentication, API connectivity, and manager data retrieval.

Do not change only `.env`, only a password hash, or only `wazuh.yml`. Partial changes leave components inconsistent. Changing a username also requires that the replacement account exists and has suitable privileges.

The upstream `internal_users.yml` contains additional demo users. Remove or rotate unused demo accounts through the supported Wazuh security-configuration process; the three Compose password variables do not cover every demo account.

## Connect agents and log sources

Agents reach the manager using the Docker host's resolvable DNS name or IP address, not the internal Compose hostname `wazuh.manager`. Install a compatible agent using the [Wazuh 4.14 agent documentation](https://documentation.wazuh.com/4.14/installation-guide/wazuh-agent/index.html), configure the Docker host as its manager, and verify enrollment and connection in the dashboard.

| Port | Protocol | Use |
| --- | --- | --- |
| `1514` | TCP | Agent event traffic |
| `1515` | TCP | Agent enrollment |
| `514` | UDP | Syslog collection, when configured |
| `55000` | TCP | Wazuh manager API; loopback-only by default |
| `8443` | TCP | Dashboard HTTPS; loopback-only by default |

Ports `1514`, `1515`, and `514/udp` are published on all host interfaces by the current Compose file. Use host firewall rules to restrict them to trusted networks. Do not expose the manager API or dashboard by changing their bind address to `0.0.0.0` unless appropriate TLS, authentication, and network controls are in place.

Start with one test agent. Confirm that it is active and that a test event appears in the dashboard before onboarding additional agents.

## Routine operations

```bash
# Show service state and health.
docker compose ps

# Follow recent logs.
docker compose logs -f --tail=100

# Restart one service after a configuration change.
docker compose restart wazuh.manager

# Recreate services after changing images, environment, or mounts.
docker compose up -d

# Stop containers without deleting them or their volumes.
docker compose stop

# Start previously created containers.
docker compose start

# Remove containers and networks, retaining named volumes.
docker compose down
```

Docker does not dynamically reload mounted configuration. Restart or recreate the affected service after making changes.

Health checks report readiness, but plain Compose does not restart a container solely because its health check fails. Monitor unhealthy states, restarts, disk usage, and resource pressure separately.

> **Destructive operation:** `docker compose down -v` deletes the stack's named volumes and their stored data. Do not use it for routine shutdown, upgrades, or troubleshooting.

## Data, backup, and recovery

Named volumes persist manager configuration and runtime state, Filebeat state, indexer data, and dashboard customization. Back up all of the following together:

- Docker named volumes belonging to the Compose project `wazuh`;
- the complete `config/` directory, including certificate material;
- `.env` or, preferably, the deployment's separately managed secrets;
- the exact `compose.yml` and any local overrides used for the deployment.

List the project's volumes with:

```bash
docker volume ls --filter label=com.docker.compose.project=wazuh
```

Store backups encrypted and restrict access because they contain sensitive security telemetry and credentials. Use a consistent backup method, such as an application-aware snapshot or a planned stop before copying volumes, and test restoration on an isolated host.

For a planned-stop backup:

1. Run `docker compose stop`.
2. Back up the volumes, configuration, secrets, and Compose files with approved Docker or host backup tooling.
3. Run `docker compose start` and verify health with `docker compose ps`.
4. Transfer the encrypted backup off the host and apply a retention policy.

To test recovery, restore the same Compose files, configuration, certificates, secrets, and all named volumes into the `wazuh` Compose project before starting the application. Verify service health, dashboard authentication, indexed data, and agent configuration. Avoid exposing a recovery test to production agent traffic or conflicting published ports.

## Upgrades

1. Back up volumes, configuration, certificates, secrets, and Compose files; confirm that restoration works.
2. Review the release notes and deployment changes for the target Wazuh version.
3. Record the current image references and configuration for rollback.
4. Update all three image tags together, either in `compose.yml` or through the image override variables.
5. Compare the target release's upstream `single-node/config` files with local configuration. Merge changes deliberately; do not overwrite local rules, credentials, or certificates.
6. Apply the upgrade and verify health:

   ```bash
   docker compose config --quiet
   docker compose pull
   docker compose up -d --wait --wait-timeout 300
   docker compose ps
   docker compose logs --tail=200
   ```

7. Verify dashboard sign-in, API connectivity, agent connections, event ingestion, and searches.

`pull_policy: always` checks for updated image content when services are created. It does not replace explicit version pins, configuration comparison, tested backups, or rollback planning.

Rollback can involve persistent-data compatibility. Do not assume that older images can safely use data written by a newer version. Consult the target release's rollback guidance and restore the complete pre-upgrade backup when required rather than repeatedly starting incompatible versions against the same volumes.

## Troubleshooting

### Compose reports a required-variable error

Confirm that `.env` exists in the repository root and defines `INDEXER_PASSWORD`, `API_PASSWORD`, and `DASHBOARD_PASSWORD`. Run `docker compose config --quiet` again after correcting it. Do not reset an existing deployment to demo credentials.

### Compose reports missing files under `config/`

The repository is not fully bootstrapped, or commands were run from the wrong directory. Repeat the configuration-copy and certificate-generation steps, and run all commands from the repository root so relative bind mounts resolve correctly. On an existing deployment, merge configuration rather than overwriting local changes.

### The indexer is unhealthy or repeatedly restarts

Check the logs and kernel setting:

```bash
docker compose logs --tail=200 wazuh.indexer
sysctl -n vm.max_map_count
```

Confirm that `vm.max_map_count` is at least `262144`. Verify certificate filenames, permissions, CA chains, hostnames, and key pairs, and ensure the host has enough memory and disk space. Certificate mismatches can also prevent dependent services from becoming healthy.

### The dashboard starts but authentication fails

Confirm that `INDEXER_PASSWORD` and `DASHBOARD_PASSWORD` match the active indexer credentials. Changing `.env` alone does not rotate indexer user hashes.

Also verify that `API_USERNAME` and `API_PASSWORD` are consistent between the manager and dashboard and that the `wazuh-wui` password in `config/wazuh_dashboard/wazuh.yml` matches `API_PASSWORD`. Follow the complete [credential-change procedure](#change-the-default-credentials) instead of editing only one location.

### Startup times out or the dashboard is not ready

Initial startup can take several minutes. Temporary dependency-connection messages can occur during initialization. If they continue after the indexer and manager are healthy, inspect:

```bash
docker compose logs --tail=100 wazuh.indexer wazuh.manager wazuh.dashboard
```

A longer wait timeout can help a slow host, but it does not fix invalid credentials, certificates, or configuration.

### The dashboard or API is unreachable from another machine

This is expected with the default `127.0.0.1` bindings. Prefer an SSH tunnel or a correctly secured reverse proxy. Check host firewall rules before changing bind addresses. Do not use `0.0.0.0` as a connectivity shortcut.

### A port is already allocated

Inspect the conflicting host service and change `DASHBOARD_PORT` or `MANAGER_API_PORT` where applicable, then run `docker compose up -d`. Agent and syslog ports require editing the corresponding port mappings in `compose.yml`; update clients and firewall rules at the same time.

### Services are killed or performance is poor

Review Docker and kernel logs for out-of-memory events and check available disk space. Raise container limits or reduce workload only within available host capacity. Keep indexer JVM heap below its container memory limit to leave room for non-heap memory and file caches.

### Agents cannot enroll or connect

Confirm that agents use the Docker host's DNS name or IP address, not `wazuh.manager`. Check host firewall rules for `1514/tcp` and `1515/tcp`, verify agent and manager compatibility, and inspect `docker compose logs --tail=200 wazuh.manager`. Do not open administrative ports to solve an agent-port problem.

## Security notes

- Replace or remove all upstream demo accounts before any non-disposable deployment.
- Never commit `.env`, private keys, generated certificates, backups, or real security telemetry.
- Restrict Docker host access; anyone with Docker administration access can inspect container configuration.
- Keep the indexer unpublished and the `data` network internal.
- Retain loopback bindings for administrative interfaces unless remote exposure is deliberately secured.
- Restrict agent, enrollment, and syslog ports with firewall rules.
- Rotate credentials and certificates using a documented, tested process; do not edit only one component.
- Base resource limits on measured workloads and monitor health, restarts, disk usage, and resource pressure.
- Keep Docker, the host OS, and all Wazuh images updated, and test upgrades and rollback against backups.
- Review `docker compose config` locally before deployment, but never publish its resolved output.

## References

The following sources support the requirements, configuration, and procedures in this README:

- [Wazuh 4.14 Docker deployment](https://documentation.wazuh.com/4.14/deployment-options/docker/wazuh-container.html): system requirements, host preparation, certificates, exposed ports, and single-node deployment.
- [Wazuh 4.14 Docker password changes](https://documentation.wazuh.com/4.14/deployment-options/docker/changing-default-password.html): indexer and Wazuh API credential-rotation procedures.
- [Wazuh 4.14 agent installation](https://documentation.wazuh.com/4.14/installation-guide/wazuh-agent/index.html): supported agent-installation and manager-configuration guidance.
- [Wazuh Docker `v4.14.9` source](https://github.com/wazuh/wazuh-docker/tree/v4.14.9/single-node): the exact upstream single-node Compose file, configuration directory, and certificate generator used by this repository.
- [Docker Compose documentation](https://docs.docker.com/compose/): Compose v2 concepts, environment variables, networking, secrets, and production usage.
- [Docker Compose file reference](https://docs.docker.com/reference/compose-file/): service, volume, network, health-check, logging, and resource-limit syntax.
- [Docker volume documentation](https://docs.docker.com/engine/storage/volumes/): named-volume lifecycle, backup, restore, and migration.
- [Documentation best practices for GitHub and Gitea](https://github.com/miiko1/Documentation-best-practices-for-GitHub-and-Gitea): documentation structure, examples, portability, accessibility, and review guidance.
- [Docker Compose best practices](https://github.com/miiko1/docker-compose-best-practices): security-conscious Compose configuration, validation, deployment, and operational guidance.

## Support

Report documentation or deployment defects in the [repository issue tracker](https://gitea.miikonet.net/miikonet/wazuh/issues). Include the repository revision, Wazuh version, Docker and Compose versions, host OS, the command run, and redacted logs.

Never post `.env`, unredacted `docker compose config` output, passwords, password hashes from a real deployment, private keys, tokens, personal data, or security telemetry.

For help with Wazuh itself, use the [Wazuh 4.14 documentation](https://documentation.wazuh.com/4.14/) and upstream community channels.

## License

This repository is distributed under the **GNU General Public License v3.0 or later**. See [LICENSE](LICENSE).

Wazuh and its container images are separate upstream works with their own copyrights and license notices. Refer to the [Wazuh Docker repository](https://github.com/wazuh/wazuh-docker/tree/v4.14.9) and [Wazuh documentation](https://documentation.wazuh.com/4.14/) for upstream project information.
