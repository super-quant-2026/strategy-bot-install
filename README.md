# Strategy Bot — Installer

One-line installer for the encrypted runtime image. Source code is
in a separate private repository; this repo only ships the
`install.sh` + docker-compose + env template.

## Install (Ubuntu / Debian, x86_64)

```bash
sudo bash <(curl -sSL https://raw.githubusercontent.com/super-quant-2026/strategy-bot-install/main/install.sh)
```

The installer:

1. Installs Docker + Docker Compose plugin (skips if already present).
2. Creates `/opt/strategy-bot/` and downloads `docker-compose.encrypted.yml` + `.env.example` there.
3. On first install, creates `.env` with a random `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`
   and `WATCHTOWER_TOKEN`. `ADMIN_PREFIX` is **not** randomised: it keeps the fixed
   default `super-quant`. Set your own in `.env` if you want the path obscured.
4. Pauses for you to review `.env`.
5. Pulls `ghcr.io/super-quant-2026/strategy-bot:latest` (or `IMAGE_TAG`) from GHCR.
6. Starts the stack and waits for `/health` to come up.

After install, the dashboard is at `http://<server-ip>:3030/super-quant/` (or your
`ADMIN_PREFIX`). The initial password is `superquant123`. That URL and password are
the same on every install, so log in and change the password in Settings before you
expose the port.

## Pin a specific version

```bash
IMAGE_TAG=v0.2.0 sudo bash <(curl -sSL https://raw.githubusercontent.com/super-quant-2026/strategy-bot-install/main/install.sh)
```

## Manual deploy (no installer)

```bash
mkdir -p /opt/strategy-bot && cd /opt/strategy-bot
curl -O https://raw.githubusercontent.com/super-quant-2026/strategy-bot-install/main/docker-compose.encrypted.yml
curl -O https://raw.githubusercontent.com/super-quant-2026/strategy-bot-install/main/.env.example
cp .env.example .env && nano .env       # set DB_PASSWORD, MYSQL_ROOT_PASSWORD, WATCHTOWER_TOKEN
docker compose -f docker-compose.encrypted.yml pull
docker compose -f docker-compose.encrypted.yml up -d
```

## Update

```bash
cd /opt/strategy-bot
docker compose -f docker-compose.encrypted.yml pull
docker compose -f docker-compose.encrypted.yml up -d
```

To switch to a different version, set `IMAGE_TAG` in `.env` (or override on
the command line: `IMAGE_TAG=v0.2.0 docker compose -f docker-compose.encrypted.yml up -d`).

These commands update the images only, never `docker-compose.encrypted.yml`
itself. To pick up a fix to the compose file, re-run the installer: it
downloads the current compose file, keeps your existing `.env`, then pulls
and restarts. If you pin a version, pass the same `IMAGE_TAG=...` again,
because the installer exports `IMAGE_TAG=latest` otherwise and that overrides
the value in `.env`.

## Uninstall

```bash
cd /opt/strategy-bot
docker compose -f docker-compose.encrypted.yml down -v   # `-v` deletes the database volume too
rm -rf /opt/strategy-bot
```

## Security checklist

- Change the initial password (`superquant123`) in Settings before exposing port 3030.
  The password is stored as a hash in the database, not in `.env`.
- Exchange API keys: enable trading only, **never enable withdrawal**.
- Whitelist this server's IP on every exchange API key console where supported.
- Firewall: only expose port 3030 to addresses you trust. See below: **ufw
  alone does not do this.**

### Docker-published ports bypass ufw

Docker publishes container ports with its own iptables rules, which packets
hit before ufw's `INPUT` chain, so `ufw deny 3030` (or ufw allowing only SSH)
does not stop the dashboard from answering on the public IP. See Docker's
[Docker and ufw](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw).

Either filter port 3030 upstream (your cloud provider's security group /
firewall), or publish the dashboard on loopback only by adding this to
`/opt/strategy-bot/.env`:

```bash
PORT=127.0.0.1:3030
```

then apply it with
`cd /opt/strategy-bot && docker compose -f docker-compose.encrypted.yml up -d`.
The compose file maps `"${PORT:-3030}:3030"`, so this publishes
`127.0.0.1:3030:3030`. Reach the dashboard through an SSH tunnel
(`ssh -L 3030:127.0.0.1:3030 <user>@<server-ip>`, then open
`http://localhost:3030/super-quant/`) or a reverse proxy on the host.
MySQL is already bound to `127.0.0.1:3307`.
