# Manual Customer Server Setup Guide

A step-by-step guide to deploy a single Frappe/ERPNext customer server with SSL on a fresh VPS.

## Prerequisites

- A fresh Ubuntu VPS with root access
- A domain (e.g. `docker.greycube.in`) with DNS A record pointing to the VPS IP
- Port 80 and 443 open in firewall/security group

---

## 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
```

---

## 2. Clone the repository

```bash
git clone https://github.com/frappe/frappe_docker.git
cd frappe_docker
```

---

## 3. Create `apps.json`

Create a file called `apps.json` with the apps you want to install:
For Private apps use `GITHUB_USERNAME` and `PERSONAL_ACCESS_TOKEN(PAT)`

```json
[
  {
    "url": "https://github.com/frappe/erpnext",
    "branch": "version-16"
  },
  {
    "url": "https://github.com/frappe/hrms",
    "branch": "version-16"
  },
  {
    "url": "https://GITHUB_USERNAME:PAT@github.com/nilesh-greycube/test_app.git",
    "branch": "main"
  }
]
```

---

## 4. Build the custom image

```bash
docker build \
  --build-arg=FRAPPE_PATH=https://github.com/frappe/frappe \
  --build-arg=FRAPPE_BRANCH=version-16 \
  --secret=id=apps_json,src=apps.json \
  --tag=custom:16 \
  --file=images/layered/Containerfile .
```

---

## 5. Configure `.env`

```bash
cp example.env .env
```

Edit `.env` with these values (replace `docker.greycube.in` with your domain):

```env
CUSTOM_IMAGE=custom
CUSTOM_TAG=16
PULL_POLICY=never

# Database (used by compose.mariadb-shared.yaml)
DB_PASSWORD=admin
DB_HOST=mariadb-database
DB_PORT=3306

# Traefik dashboard (set to localhost to disable dashboard access)
HASHED_PASSWORD=password
TRAEFIK_DOMAIN=localhost
EMAIL=admin@greycube.in

# SSL certificate
LETSENCRYPT_EMAIL=admin@greycube.in

# Site routing
ROUTER=frappe
SITES_RULE=Host(`docker.greycube.in`)
```

---

## 6. Create Docker networks

These must exist before starting the stack:

```bash
docker network create traefik-public
docker network create mariadb-network
```

---

## 7. Start all services

```bash
docker compose -p frappe \
  -f compose.yaml \
  -f overrides/compose.mariadb-shared.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.traefik.yaml \
  -f overrides/compose.traefik-ssl.yaml \
  -f overrides/compose.multi-bench.yaml \
  -f overrides/compose.multi-bench-ssl.yaml \
  up -d
```

Verify everything is running:

```bash
docker ps
```

You should see containers for: `traefik`, `mariadb-database`, `redis-cache`, `redis-queue`, `frontend`, `backend`, `websocket`, `scheduler`, `queue-short`, `queue-long`.

---

## 8. Create the site

```bash
docker exec -it frappe-backend-1 bash
```

Inside the container:

```bash
bench new-site docker.greycube.in \
    --db-root-username root \
    --db-root-password admin \
    --admin-password admin \
    --mariadb-user-host-login-scope='%' \
    --install-app erpnext \
    --install-app hrms

bench use docker.greycube.in
exit
```

> **Note:** Replace `docker.greycube.in` with your actual domain and `YOUR_ADMIN_PASSWORD` with a secure password.

---

## 9. Access the site

Open `https://docker.greycube.in` in your browser.

- **Username:** `Administrator`
- **Password:** whatever you set in `--admin-password`

SSL certificate will be issued automatically by Let's Encrypt (may take a minute on first access).

---

## Other Useful Commands

### Check Traefik logs (SSL cert status)

```bash
docker logs frappe-traefik-1
```

> The `localhost` ACME error is harmless — it only affects the Traefik dashboard, not your site.

### Reset admin password

```bash
docker exec -it frappe-backend-1 bench --site docker.greycube.in set-admin-password NEW_PASSWORD
```

### Stop everything

```bash
docker compose -p frappe \
  -f compose.yaml \
  -f overrides/compose.mariadb-shared.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.traefik.yaml \
  -f overrides/compose.traefik-ssl.yaml \
  -f overrides/compose.multi-bench.yaml \
  -f overrides/compose.multi-bench-ssl.yaml \
  down
```

### Clean everything (removes all data!)

```bash
docker rm -f $(docker ps -aq)
docker volume rm -f $(docker volume ls -q)
docker network prune -f
```

### Add another site later

Update `SITES_RULE` in `.env`:

```env
SITES_RULE=Host(`docker.greycube.in`) || Host(`docker1.greycube.in`) || Host(`docker2.greycube.in`)
```

Then recreate:

```bash
docker compose -p frappe \
  -f compose.yaml \
  -f overrides/compose.mariadb-shared.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.traefik.yaml \
  -f overrides/compose.traefik-ssl.yaml \
  -f overrides/compose.multi-bench.yaml \
  -f overrides/compose.multi-bench-ssl.yaml \
  up -d
```

Then we can create new site:

```bash
docker exec -it frappe-backend-1 bash -c "\
  bench new-site docker1.greycube.in \
    --db-root-username root \
    --db-root-password admin \
    --admin-password admin \
    --mariadb-user-host-login-scope='%' \
    --install-app erpnext \
    --install-app payments
    "
```

### Add another app later

Update `apps.json`:
Add app you want to add below:
for private apps, add `GITHUB_USERNAME` and `PERSONAL_ACCESS_TOKEN(PAT)`

```json
[
  {
    "url": "https://github.com/frappe/erpnext",
    "branch": "version-16"
  },
  {
    "url": "https://github.com/frappe/hrms",
    "branch": "version-16"
  },
  {
    "url": "https://GITHUB_USERNAME:GITHUB_PAT@github.com/nilesh-greycube/test_app.git",
    "branch": "main"
  }
]
```

Then rebuild image:

```bash
docker build --no-cache \
  --build-arg=FRAPPE_PATH=https://github.com/frappe/frappe \
  --build-arg=FRAPPE_BRANCH=version-16 \
  --secret=id=apps_json,src=apps.json \
  --tag=custom:16 \
  --file=images/layered/Containerfile .
```

Compose Again:

```bash
docker compose -p frappe \
  -f compose.yaml \
  -f overrides/compose.mariadb-shared.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.traefik.yaml \
  -f overrides/compose.traefik-ssl.yaml \
  -f overrides/compose.multi-bench.yaml \
  -f overrides/compose.multi-bench-ssl.yaml \
  up -d
```

In case there is error for `traefik-public` or `mariadb-network` create them:

```bash
docker network create traefik-public
docker network create mariadb-network
```

Now app should be visible in apps Folder in bench:

```bash
docker exec -it frappe-backend-1 bash
```

> **Note:** If app is taken directy in bench via `bench get-app` it will not persist after exiting container. So we have to get apps only using `apps.json`

> **Note:** If app is updated and we have to pull latest version, we have to rebuild image with --no-cache flag, it will pull latest version of branch mentioned in `apps.json`.

### Copy Dump files to Bench in container

First put all dump files in the dumps folder in container

Using docker cp we will copy dump folder to bench dir:

```bash
docker cp /root/frappe_docker/dumps frappe-backend-1:/home/frappe/frappe-bench/
```

We can also copy each file separately to bench:

```bash
docker cp /root/frappe_docker/dumps/databse_file.sql.gz frappe-backend-1:/home/frappe/frappe-bench/
```
