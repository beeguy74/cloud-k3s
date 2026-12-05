# Implementation notes

This document explains every file of the deployment and the reasons behind it. The code files themselves carry no comments; all prose lives here.

## What gets deployed

One run of `uv run ansible-playbook site.yml` turns every host of the `cloud1` inventory group, each a fresh Ubuntu 22.04 with SSH and Python, into a WordPress server:

```
browser ──80/443──> nginx ──FastCGI :9000──> wordpress (php-fpm) ──3306──> mariadb
                      │                            │
                      └──── proxy :80 ────> phpmyadmin ──3306──────────────┘
```

- **nginx** is the only container that publishes ports (80 and 443). Port 80 only redirects to HTTPS.
- **wordpress** runs php-fpm. nginx serves static files itself and sends `.php` requests to it over FastCGI.
- **phpmyadmin** is reached at `/phpmyadmin/` through nginx.
- **mariadb** sits on an internal network: no published port, no internet access, and only `wordpress`, `phpmyadmin` and `wpcli` can reach it.
- **wpcli** and **certbot** are one-shot tool containers. They run only when the playbook calls them, then exit.

Each container runs one process: the subject's "1 process = 1 container" rule.

## Repository layout

| Path | Role |
|---|---|
| `ansible.cfg` | Points Ansible to `inventory.ini` and to the vault password file `.vault_pass` |
| `inventory.example.ini` | Template for the real inventory. Copy it to `inventory.ini` (git-ignored) and fill in IPs and domains |
| `site.yml` | The playbook: the roles `common`, `docker`, `app`, in that order, on group `cloud1`, as root (`become: true`) |
| `group_vars/all/vars.yml` | Plain variables. Secrets are mapped from vault names (`db_password: "{{ vault_db_password }}"`) |
| `group_vars/all/vault.yml` | Encrypted with ansible-vault: `vault_db_root_password`, `vault_db_password`, `vault_wp_admin_password`, `vault_duckdns_token` |
| `roles/common/` | Base packages and the ufw firewall |
| `roles/docker/` | Docker Engine and the Compose plugin from Docker's official apt repository |
| `roles/app/` | The application: Compose project, nginx configuration, TLS certificate, WordPress installation |
| `EVALUATION.md` | Step-by-step runbook for the defense |

## Role `common`

1. **Wait for cloud-init.** On a fresh cloud instance, cloud-init is still running apt during the first minutes. `cloud-init status --wait` blocks until it is done. The task never fails, so a server without cloud-init (for example one given by the evaluator) still works.
2. **Base packages:** `ca-certificates`, `curl`, `dnsutils` (for `dig`), `openssl` (self-signed fallback), `python3-debian` (needed by the `deb822_repository` module in the next role), and `ufw`. `cache_valid_time: 3600` keeps the apt cache refresh from reporting `changed` on every run. `lock_timeout: 300` waits for a running unattended upgrade instead of failing.
3. **Firewall**, in this order: allow 22/tcp, allow 80 and 443/tcp, default deny incoming, default allow outgoing, then enable. SSH is allowed before the firewall is enabled, so the playbook never locks itself out. ufw applies the rules to IPv4 and IPv6.

## Role `docker`

1. Removes packages that conflict with Docker's own (`docker.io`, `containerd`, `runc` and others). On a fresh image this is a no-op.
2. Adds Docker's apt repository with `deb822_repository`. The URL and suite come from facts (`ansible_distribution`, `ansible_distribution_release`), so the same role works on Debian. The module downloads the signing key itself.
3. Installs `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin` and `docker-compose-plugin`. The apt cache is refreshed only when the repository was just added or Docker is not installed yet. Without that, the `cache_valid_time` from `common` would skip the refresh and apt would not see the new repository.
4. Starts Docker and enables it at boot. This is what brings the stack back after a reboot.

Docker Engine 28 or later comes from Docker's repository. Ubuntu's `docker.io` package is older and does not block direct routed access to unpublished container ports.

## Role `app`

### Files on the server

Everything lives in `/opt/cloud1` (`project_dir` in `roles/app/defaults/main.yml`):

| File | Source | Notes |
|---|---|---|
| `docker-compose.yml` | `roles/app/files/docker-compose.yml`, copied unchanged | All secrets are `${VAR}` references |
| `.env` | `roles/app/templates/env.j2` | Rendered from the vault. Mode `0600`, task marked `no_log` |
| `nginx/default.conf` | `roles/app/templates/nginx.conf.j2` | Templated because it contains the server name. A change triggers the `Restart nginx` handler |
| `php/uploads.ini` | `roles/app/files/php/uploads.ini` | Raises the PHP upload limit to 64 MB, so image uploads work |
| `letsencrypt/` | Created by certbot or the self-signed task | Mounted read-only into nginx at `/etc/letsencrypt` |
| `content/cloud1-sample.png` | `roles/app/files/content/cloud1-sample.png` | Image of the sample page. Mounted read-only into `wpcli` at `/content` |
| `content/sample-page.html` | `roles/app/templates/sample-page.html.j2` | Content of the sample page, rendered with the image's new ID and URL |

### Compose project

- **Project name** `cloud1`, so volume names are stable: `cloud1_db_data`, `cloud1_wp_data`.
- **Volumes:** `db_data` holds the database, `wp_data` holds WordPress files and uploads. `wp_data` is mounted into `wordpress` and `wpcli` read-write, and into `nginx` read-only, all at `/var/www/html`, so the paths match in every container.
- **Networks:** `frontend` (nginx, wordpress, phpmyadmin, certbot) and `backend` with `internal: true` (mariadb, wordpress, phpmyadmin, wpcli).
- **Start order:** mariadb has a healthcheck (`healthcheck.sh --connect --innodb_initialized`, shipped with the image). `wordpress` and `phpmyadmin` wait for it to be healthy. nginx starts after them, because it resolves their names at startup.
- **Restart policy** `unless-stopped` on every long-running service.
- **Required variables** use `${VAR:?message}`, so Compose refuses to start with a missing secret instead of starting with an empty one.
- **`wpcli` runs as UID 33,** the `www-data` user of the php-fpm image, so files it touches keep the right owner. It also mounts `./content` read-only at `/content`, to read the sample page files.

### Task order

1. Create the directories, copy the Compose file and the PHP settings, render `.env` and the nginx configuration.
2. **TLS** (`tasks/tls.yml`), see below.
3. **Start the stack** with `community.docker.docker_compose_v2`, `wait: true`. The module reports `changed` only when containers are created or recreated, and recreates them when the Compose file or `.env` values change.
4. **WordPress** (`tasks/wordpress.yml`):
   - Wait until the php-fpm container has copied WordPress into the volume and written `wp-config.php`.
   - Run `wp core is-installed`. Return code 0 means installed, 1 means not installed.
   - Only when not installed: `wp core install` with the URL, title and admin account from the variables. The task is `no_log` because the password is on the command line.
5. **Sample page**, see below.

## Sample page content

The sample page (page ID 2, created by `wp core install`) carries content edited once by hand in WordPress: the title "Welcome to cloud-1" and an image above the default text. That content is kept in the repository as code, so every new server shows it.

- The page HTML is the template `roles/app/templates/sample-page.html.j2`. It was taken from the database of the first deployment.
- The image is `roles/app/files/content/cloud1-sample.png`.

How the playbook applies it:

1. It reads page 2's content with `wp post get 2 --field=post_content`.
2. If the content does not contain `cloud1-sample` yet, it:
   - imports the image with `wp media import --post_id=2 --porcelain`, which prints the new attachment ID. The image gets a new upload path, so its URL is not known in advance;
   - reads the image URL (the attachment's `guid`);
   - renders the template with that ID and URL, and `{{ site_url }}` for the dashboard link, so the same content works on every domain;
   - updates page 2 from the rendered file, with the title.

The WP-CLI commands run as the admin user (`--user`). Without a user, WordPress would filter the HTML of the page, because only users with the `unfiltered_html` capability can save it unchanged.

A database dump would also restore the page, but it contains user emails and password hashes, so it must not go into a public repository. Local dumps go in `backup/`, which is git-ignored.

## TLS

The subject asks for TLS "when possible". The role picks one of two paths per host:

**Host has a `domain` variable** (DuckDNS name in the inventory):

1. Calls the DuckDNS update URL with the vault token, pointing the name at `ansible_host`. DuckDNS answers `OK` or `KO`.
2. Polls `dig +short <domain> A @ns1.duckdns.org` until it returns the host's IP. It asks DuckDNS's own name server, so local DNS caches do not matter.
3. Runs certbot once in its container, in `--standalone` mode, publishing port 80 for the HTTP-01 challenge. This runs before nginx starts, so port 80 is free. `creates:` skips the step when the certificate already exists.

**Host has no `domain`:** generates a self-signed certificate for the IP with `openssl`, at the same path layout. TLS still works; browsers show a warning.

**Staging vs production.** `acme_staging: true` (in `group_vars/all/vars.yml`) uses the Let's Encrypt staging CA. Instances are rebuilt often, and the production CA allows only 5 identical certificates per week per domain. For a trusted certificate, run with `-e acme_staging=false` on a fresh instance. A host that already has a staging certificate keeps it; delete `/opt/cloud1/letsencrypt` there first, or use a fresh instance.

**Renewal** is not automated. Instances live for hours, and certificates last 90 days. On a long-lived server, a scheduled `certbot renew` with nginx serving the challenge would be the next step.

## Network security

- **ufw** allows only 22, 80 and 443 inbound.
- **Docker publishes ports by NAT in PREROUTING,** before ufw's INPUT chain, so ufw cannot block a published port. The real protection for the database is that it is never published. Only nginx has a `ports:` entry.
- **mariadb is on an `internal` network:** unreachable from outside and without internet access.
- **Secrets** exist only in the encrypted vault and, on the server, in `/opt/cloud1/.env` (root only, mode 0600). Tasks that handle them use `no_log`.

## Persistence and reboot

- Data lives in the named volumes `db_data` and `wp_data`, and certificates in `/opt/cloud1/letsencrypt`. None of them are deleted by restarts, reboots or `docker compose down` without `-v`.
- After a reboot, systemd starts Docker (enabled by the `docker` role), and Docker starts every container with `restart: unless-stopped`.

## Idempotency

A second run must end with `changed=0`. How each step achieves it:

| Step | Why it reports `ok` the second time |
|---|---|
| apt tasks | Packages present; cache refreshed less than an hour ago |
| ufw tasks | Rules and policies already match |
| `deb822_repository` | Repository file unchanged |
| copy / template | Content unchanged (checksum) |
| cloud-init wait, DuckDNS update, DNS wait, `is-installed`, `wp-config.php` wait | Read-only checks, marked `changed_when: false` |
| certbot / openssl | `creates:` the certificate file |
| `docker_compose_v2` | No container needs creating or recreating |
| WordPress install | Skipped: `is-installed` returns 0 |
| Sample page read | Read-only check, marked `changed_when: false` |
| Sample page import and update | Skipped: page 2 already contains `cloud1-sample` |

## Several servers

Every host in group `cloud1` gets its own full stack. One run configures all of them in parallel: Ansible runs each task on all hosts (5 at a time by default) before moving to the next. Hosts differ only by their inventory line: `ansible_host` and `domain`.

## Known limits

- Vault values must not contain a single quote, because `.env` wraps values in single quotes.
- `ansible_host` must be the host's public IPv4: the DNS wait and the self-signed certificate use it as an IP address.
- Each host needs its own DuckDNS subdomain. Create it on duckdns.org before the first run.

## Troubleshooting

| Symptom | Where to look |
|---|---|
| A `no_log` task failed with "output hidden" | Re-run with `-e` overrides or temporarily without `no_log` |
| DuckDNS update fails | The token in the vault, and that the subdomain exists in your DuckDNS account |
| DNS wait times out | `dig +short <domain> @ns1.duckdns.org` from your laptop |
| certbot fails | `sudo docker compose -f /opt/cloud1/docker-compose.yml run --rm certbot certificates`, and port 80 reachable from outside |
| Site returns 502 | `sudo docker compose -f /opt/cloud1/docker-compose.yml logs wordpress nginx` |
| Containers state | `sudo docker compose -f /opt/cloud1/docker-compose.yml ps` |
