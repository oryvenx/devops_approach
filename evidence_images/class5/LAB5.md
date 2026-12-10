# Lab 5 — Container Security

> Scope: steps 1–3 of the Class 5 handout (risk analysis, hardening, scan triage).
> The GitHub Actions step (step 4) is not covered in this report.

---

## Step 1 — Risk analysis of `insecure-compose.yaml`

| # | Unsafe setting | Service | Why it is risky |
|---|----------------|---------|-----------------|
| 1 | `user: "0"` | web | The app runs as root. If someone exploits the app, they get root inside the container, which makes it much easier to escape the container or tamper with files. |
| 2 | `privileged: true` | web | Gives the container every Linux capability and access to the host's devices. Escaping to the host becomes almost trivial. |
| 3 | `DB_PASSWORD: committed-classroom-example` | web | The secret is hard-coded in a file that is committed to Git. Anyone with read access to the repo (or its history) has the password. |
| 4 | `MYSQL_ROOT_PASSWORD: committed-classroom-example` | db | Same problem for the database **root** password, and it is the same value as the app password (password reuse). |
| 5 | `ports: ["8000:8000"]` | web | Binds to `0.0.0.0`, so the app is reachable from every network interface (LAN, Wi-Fi), not only from this machine. |
| 6 | `ports: ["3306:3306"]` | db | Exposes MySQL to the whole network. The app reaches the DB over the internal Compose network, so publishing this port is not needed at all. |
| 7 | No `read_only`, `cap_drop`, `no-new-privileges` | web | The root filesystem is writable and all default capabilities are kept, so an attacker can install tools or escalate privileges. |
| 8 | No `mem_limit` / `cpus` | web | One container can use all host memory/CPU (denial of service for the other services). |
| 9 | No DB `healthcheck` / `depends_on` condition | web, db | The app may start before MySQL is ready and fail its first requests. This is a reliability issue more than a security one. |
| 10 | `image: epita-flask:v1` with no digest | web | Weaker supply-chain guarantee: the tag can be re-pointed to different content. |

---

## Step 2 — Hardening (before / after)

### Diff: `insecure-compose.yaml` → `compose.yaml`

```diff
 services:
   web:
-    image: epita-flask:v1
-    user: "0"
-    privileged: true
+    build: .
+    image: epita-flask:development          # Dockerfile sets USER 10001
     environment:
-      DB_PASSWORD: committed-classroom-example
+      DB_HOST: ${DB_HOST:-db}
+      DB_USER: flask
+      DB_NAME: flask
+      DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
-    ports: ["8000:8000"]
+    ports:
+      - "127.0.0.1:${APP_PORT:-8000}:8000"
+    depends_on:
+      db:
+        condition: service_healthy
+    read_only: true
+    tmpfs: [/tmp]
+    cap_drop: [ALL]
+    security_opt: [no-new-privileges:true]
+    mem_limit: 256m
+    cpus: 1.0
   db:
     image: mysql:8.4
-    ports: ["3306:3306"]
     environment:
-      MYSQL_ROOT_PASSWORD: committed-classroom-example
+      MYSQL_DATABASE: flask
+      MYSQL_USER: flask
+      MYSQL_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
+      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
+    volumes:
+      - dbdata:/var/lib/mysql
+    healthcheck:
+      test: [CMD-SHELL, 'MYSQL_PWD="$${MYSQL_PASSWORD}" mysql -u flask -D flask -e "SELECT 1"']
+      interval: 5s
+      timeout: 5s
+      retries: 30
+      start_period: 30s
+volumes:
+  dbdata:
```

And in the `Dockerfile`:

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt \
    && useradd --uid 10001 --create-home appuser
USER 10001
```

### Controls chosen and their trade-offs

| Control | Fixes risk # | Usability trade-off |
|---------|--------------|---------------------|
| `USER 10001` (non-root) | 1 | Cannot bind ports < 1024 or write to root-owned paths. Fine here: gunicorn listens on 8000 and the app writes nothing to disk. |
| Remove `privileged` + `cap_drop: [ALL]` | 2, 7 | Tools such as `ping` or debugging with `strace` no longer work inside the container. Flask needs no capabilities. |
| `no-new-privileges:true` | 7 | `sudo`/setuid binaries cannot raise privileges. Nothing in the app needs that. |
| `read_only: true` + `tmpfs: [/tmp]` | 7 | You cannot `pip install` or edit files in a running container; you must rebuild the image. gunicorn still gets a writable `/tmp` for its worker files. |
| Secrets come from `.env` (git-ignored), `:?` makes them required | 3, 4 | Every developer has to create their own `.env`. Compose refuses to start if a secret is missing, which is a clear error instead of a silent empty password. |
| Separate app user `flask` and a different root password | 4 | One more secret to manage, but the app no longer runs with DB root rights. |
| Publish web on `127.0.0.1` only | 5 | Other machines on the LAN cannot reach the app (you need a reverse proxy to expose it). |
| Remove `3306` port on db | 6 | You cannot connect to MySQL from the host with a GUI client; use `docker compose exec db mysql ...` instead. |
| `mem_limit: 256m`, `cpus: 1.0` | 8 | Under heavy load the app could be throttled or OOM-killed; the limit must be adjusted if traffic grows. |
| DB `healthcheck` + `depends_on: service_healthy` | 9 | Slower start (waits for MySQL), but no failed requests at startup. |

### Proof the service still works with these controls

```bash
# local secrets file, never committed (listed in .gitignore)
cat > .env <<'EOF'
APP_PORT=8000
DB_PASSWORD=<local-app-password>
MYSQL_ROOT_PASSWORD=<different-local-root-password>
EOF
docker compose up -d --build
docker compose ps                  # db = healthy, web = running
curl -s http://127.0.0.1:8000/health
curl -s http://127.0.0.1:8000/db-time
```

Expected result:

```json
{"status":"ok"}
{"database_time":"2026-12-10 ...","version":"v2"}
```

Checking that the controls are really applied:

```bash
docker compose exec web id                       # uid=10001 (not root)
docker compose exec web touch /app/test          # fails: Read-only file system
docker inspect epita-flask-web-1 \
  --format '{{.HostConfig.Privileged}} {{.HostConfig.CapDrop}} {{.HostConfig.SecurityOpt}}'
# false [ALL] [no-new-privileges:true]
docker compose port db 3306                      # nothing published
```

Screenshots:

- `compose_ps_healthy.png` — both services up, db healthy
- `curl_health_dbtime.png` — `/health` and `/db-time` return 200
- `exec_id_readonly.png` — uid 10001 and read-only filesystem error

---

## Step 3 — Scan finding triage (`scan-findings.csv`)

| Finding | Component | Severity | Decision | Reason | Owner |
|---------|-----------|----------|----------|--------|-------|
| SYNTHETIC-1 | HTTP parser | Critical | **Fix now** (upgrade to the patched version, rebuild, redeploy) | It is reachable from public requests and a patch already exists. High impact + easy fix, so there is no reason to wait. | App / dev team (owns `requirements.txt` and the image) |
| SYNTHETIC-2 | Build-only compiler | High | **Investigate, then fix through the build** | It was found in the build stage. If it is not in the final runtime image, it is not exploitable at runtime and the risk is low; then use a multi-stage build so it never ships. If it *is* in the runtime image, remove it or upgrade it. Verify with a scan of the final image or `docker run --rm <image> which <compiler>`. | Platform / build owner (owns the `Dockerfile`) |
| SYNTHETIC-3 | Optional library | Medium | **Accept temporarily with a review date** | No patch exists, so it cannot be fixed yet. Reachability is unknown: the owner must check whether the app actually imports/uses it. If it is not used, remove the dependency; if it is used, add a mitigation and re-check when a patch is released (e.g. review in 30 days). | Owner of the dependency (dev team) |

**General rule used:** severity alone does not decide the priority. What matters is *reachability* (can an attacker trigger it?) and *fix availability* (is there a patch?).

---

## Credential check

- No real credential is committed. Real secrets live only in `.env`, which is listed in `.gitignore`.
- The only password values in the repo are the placeholder `committed-classroom-example` in `insecure-compose.yaml` (a **review fixture** that is never run) and `test` in the `*.env.example` files. Neither is used for a real system.
