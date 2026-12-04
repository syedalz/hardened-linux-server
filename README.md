# Hardened Linux Web Server

A bare Ubuntu Server VM turned into a secure, self-healing host for my [task-tracker](https://github.com/syedalz/task-tracker) FastAPI app, built step by step from official documentation, `man` pages, and log files rather than tutorials.

The goal is to practise the foundations of Linux administration in one cohesive system: access control, SSH hardening, firewalls, service management, least-privilege permissions, reverse proxying, TLS, and backups. After each milestone, I break things on purpose to check that the safety nets actually work.

## Status

| Milestone | Description                                | Status      |
| --------- | ------------------------------------------ | ----------- |
| 1         | Provision and lock down the server         | ✅ Complete |
| 2         | Run the app as a managed `systemd` service | ✅ Complete |
| 3         | Nginx reverse proxy and HTTPS              | ✅ Complete |
| 4         | Automated backups and log troubleshooting  | ⏳ Planned  |

## Architecture

```
  Windows host (browser, curl, SSH)
       │
       │  SSH :22 (key-only), HTTP :80, HTTPS :443
       ▼
┌────────────────────────────────────────────────────────────┐
│ web01 — Ubuntu Server 26.04 LTS (VMware VM)                │
│                                                            │
│  ufw firewall: deny all incoming except 22, 80, 443        │
│                                                            │
│  Nginx                                                     │
│   ├─ :80   → 301 redirect to https://                      │
│   └─ :443  → TLS termination, proxy to 127.0.0.1:8000      │
│                            │                               │
│                            ▼                               │
│  tasktracker.service (systemd)                             │
│  FastAPI app, user `tasktracker`, on 127.0.0.1:8000        │
│                            │                               │
│                            ▼                               │
│  PostgreSQL 18 (localhost:5432)                            │
└────────────────────────────────────────────────────────────┘
```

The app is never exposed to the network directly. It listens only on `127.0.0.1`, and users reach it only through Nginx, over HTTPS.

## Environment

- **Host:** Windows laptop running VMware Workstation
- **Server:** Ubuntu Server 26.04 LTS (regular install, not minimized, so `man` pages are available), 2 GB RAM, 20 GB disk with LVM
- **Installed extras:** OpenSSH server only, no optional snaps
- **Stack:** Nginx, Python virtual environment, FastAPI, PostgreSQL 18

## Milestone 1: Provision and lock down the server

**What I did**

- Used a non-root admin account with `sudo` (Ubuntu locks the `root` account by default), and practised creating and removing an additional admin user.
- Generated an **Ed25519** key pair on the Windows host (passphrase-protected) and installed the public key in `~/.ssh/authorized_keys` on the server, with `700` on `~/.ssh` and `600` on the key file.
- Hardened the SSH server (see [`configs/ssh/`](configs/ssh/)):
  - `PermitRootLogin no`
  - `PasswordAuthentication no`
  - `KbdInteractiveAuthentication no`
  - `X11Forwarding no`
- Configured `ufw` to deny all incoming traffic by default, allow outgoing, and allow only SSH (22), HTTP (80), and HTTPS (443), for both IPv4 and IPv6. SSH was allowed _before_ enabling the firewall, to avoid locking myself out.

**How I verified it**

- `ssh -v` shows authentication succeeding with `publickey`.
- Forcing a password-only login returns `Permission denied (publickey)`.
- Logging in as `root` is rejected.
- `sudo sshd -T` (the effective configuration) shows each hardened setting.
- `sudo ufw status verbose` shows the default-deny policy and only the three allowed ports.

## Milestone 2: Run the app as a managed service

**What I did**

- Installed PostgreSQL from `apt` and created a **dedicated database role** for the app, made the owner of the app's database, instead of using the `postgres` superuser. The password was set with `psql`'s `\password` command, so it never appears in command history.
- Created a **system user**, `tasktracker`, with its own group, a `nologin` shell, and its home set to the app's folder.
- Cloned the app into `/opt/tasktracker` and set **root as owner, `tasktracker` as group, with no access for others**:
  - Folders: `rwxr-x---`
  - Files: `rw-r-----`
- Created a Python virtual environment in `/opt/tasktracker/.venv`, installed the pinned dependencies with the environment's own `pip`, and created a `.env` file with the database settings, all with the same ownership and permissions.
- Wrote a `systemd` unit ([`configs/systemd/tasktracker.service`](configs/systemd/tasktracker.service)) that runs the app as `tasktracker`, from its working directory, listening only on `127.0.0.1:8000`, ordered after PostgreSQL, and restarting automatically if it crashes.

**How I verified it**

- `sudo ss -tlnp` shows the app listening on `127.0.0.1:8000`, not `0.0.0.0`.
- `curl http://127.0.0.1:8000/health` on the server returns OK, while port 8000 is unreachable from the Windows host.
- After `sudo kill -9 <main PID>`, `systemd` brings the app back within seconds, and `journalctl -u tasktracker` shows the kill and the scheduled restart.
- After a full reboot, the app comes back up on its own.

## Milestone 3: Nginx reverse proxy and HTTPS

**What I did**

- Installed Nginx and disabled Ubuntu's default site by removing its link from `sites-enabled` (the original stays in `sites-available`).
- Wrote my own site config ([`configs/nginx/tasktracker`](configs/nginx/tasktracker)) in `sites-available` and enabled it with a symbolic link in `sites-enabled`. It has two `server` blocks:
  - **Port 80:** a permanent redirect, `return 301 https://$host$request_uri;`, so every HTTP request lands on the same path over HTTPS, query string included.
  - **Port 443:** TLS enabled with `ssl` on the `listen` lines, limited to **TLS 1.2 and 1.3**, proxying to `http://127.0.0.1:8000` and forwarding the original request details with the `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers.
- Generated a **self-signed certificate** with the server's IP as its Subject Alternative Name (modern browsers ignore the common name and check only the SAN):

  ```bash
  sudo openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
    -keyout /etc/ssl/private/tasktracker.key \
    -out /etc/ssl/certs/tasktracker.crt \
    -subj "/CN=web01" \
    -addext "subjectAltName=IP:<vm-ip>"
  ```

  The private key is saved without a passphrase (`-nodes`) so Nginx can load it unattended at boot; it's protected instead by being readable only by root (`-rw-------`). Nginx's main process runs as root and loads it at startup, so its worker processes never need access.

**How I verified it**

- `sudo nginx -t` passes before every reload.
- `curl -I http://<vm-ip>/tasks/` returns `301 Moved Permanently` with `Location: https://<vm-ip>/tasks/`.
- `https://<vm-ip>` loads the app in the browser after the expected self-signed certificate warning (`curl -k` for command-line tests).
- `http://<vm-ip>:8000` is still unreachable from Windows.
- The app's logs in `journalctl` show the Windows host's address as the client, rather than `127.0.0.1`, confirming the forwarded headers reach the app.
- **Break-it drills:**
  - Stopping the app with `systemctl stop` makes Nginx return **502 Bad Gateway**, and `/var/log/nginx/error.log` shows the connection to the upstream being refused. Starting the app again restores the site.
  - A deliberate typo in the site config is caught by `nginx -t` before it can take the site down.

## Security decisions, and why

| Decision                                                                | Reason                                                                                                                                                                                                        |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key-only SSH                                                            | The private key never leaves my laptop; the server verifies a signature instead of receiving a password, so there's nothing to guess or intercept.                                                            |
| Root login disabled                                                     | `root` exists on every Linux system, so it's the first username attackers try. Admin work goes through `sudo`, which also logs who did what.                                                                  |
| X11 forwarding disabled                                                 | A headless server never needs to forward graphical programs. Turning off unused features shrinks the attack surface.                                                                                          |
| Default-deny firewall                                                   | Only the ports the server actually needs are reachable. Everything else is silently dropped.                                                                                                                  |
| App bound to `127.0.0.1`, not `0.0.0.0`                                 | **Defense in depth**: the firewall already blocks port 8000, but even if it were disabled or misconfigured, the app still wouldn't be reachable from the network, because it doesn't listen there at all.     |
| Dedicated `nologin` system user                                         | The app runs with only the access it needs, and the account can't be used to log in.                                                                                                                          |
| Root owns the code; the app can only read it                            | If the app were ever compromised, an attacker running as `tasktracker` couldn't modify its code to persist across restarts. Updating the code is a deliberate, privileged action.                             |
| `.env` readable only by root and the app's group                        | It holds the database password, so no other user can read it.                                                                                                                                                 |
| Dedicated database role, not the `postgres` superuser                   | Least privilege: the app's credentials only work for the app's own database.                                                                                                                                  |
| Service depends on `postgresql.service`, not the versioned cluster unit | The wrapper unit stands for "PostgreSQL is up" without naming a version, so the service keeps working after a PostgreSQL major-version upgrade.                                                               |
| Nginx as the single public entry point                                  | Nginx is built to face the internet (TLS, slow or misbehaving clients, logging), so the app doesn't have to. It's the same role a load balancer plays in the cloud.                                           |
| TLS terminated at Nginx                                                 | Nginx decrypts traffic and passes it to the app over plain HTTP on `127.0.0.1`, which is safe because that traffic never leaves the server. `X-Forwarded-Proto` tells the app the original request was HTTPS. |
| HTTP permanently redirected to HTTPS                                    | No traffic to the app travels unencrypted, even when someone types `http://`. A 301 lets browsers remember to go straight to HTTPS.                                                                           |
| Only TLS 1.2 and 1.3 allowed                                            | Older TLS and SSL versions have known weaknesses that can be used to break or weaken the encryption.                                                                                                          |
| TLS private key readable only by root                                   | Anyone holding the key could impersonate the server. Nginx's root-owned main process loads it at startup, so no other account needs access.                                                                   |

## Issues I debugged

**1. Password login still worked after disabling it.**
After setting `PasswordAuthentication no`, `sshd -T` still reported `yes`. The main `sshd_config` includes `/etc/ssh/sshd_config.d/*.conf` _before_ its own settings, and for SSH the **first** value read wins. The installer had created a file there with `PasswordAuthentication yes` (because I allowed password login during installation), which silently overrode my change. My first `grep` for it found nothing, because I searched in lowercase and the file used mixed case; `grep -ri` found it.
_Lesson:_ check the _effective_ configuration (`sshd -T`), not just the file you edited.

**2. `createuser` appeared to succeed, but the role didn't exist.**
I was still inside a `psql` session from an earlier step, so the shell command I typed was being buffered by `psql` as an unfinished SQL statement (the prompt had changed from `postgres=#` to `postgres-#`). `\du` correctly showed no new role.
_Lesson:_ always check which prompt you're at.

**3. Logging in to PostgreSQL without a password.**
After renaming the app's role to match my Linux username, `psql` logged in with no password. Connections over the local socket use **peer authentication**, which trusts the matching Linux user. Connecting with `-h localhost` uses password authentication instead, which is how the app connects. This also showed me the database role should belong to the _app_, not to my personal account.

**4. Granting privileges wasn't enough for the app to create tables.**
In PostgreSQL 15 and newer, `GRANT ALL PRIVILEGES ON DATABASE` lets a role connect, but not create tables in the `public` schema. I made the app's role the database **owner** instead, which avoided a "permission denied for schema public" error at startup.

**5. Permissions: numeric modes treat files and folders the same.**
A recursive numeric `chmod` (like `755` or `550`) gives files and folders identical permissions, even though folders need execute permission to be entered and code files don't need it at all. Since the default owner and group permissions were already right, `chmod -R o-rwx` removed access for others while leaving everything else untouched.

**6. Two bugs in my first `systemd` unit.**
I'd included `sudo -u tasktracker` in `ExecStart`, which is redundant (`User=` already runs the process as `tasktracker`) and would fail, since `tasktracker` can't use `sudo`. I'd also left out `WorkingDirectory`, so the relative path `app/main.py` and the app's `.env` lookup wouldn't have resolved.

**7. `Path does not exist app/main.py` when starting the app by hand.**
I ran the app from my home folder, so the relative path `app/main.py` pointed to `/home/<me>/app/main.py`. The app (and its `.env` lookup) has to start from `/opt/tasktracker`, which is exactly what `WorkingDirectory` handles for the service.
_Lesson:_ relative paths depend on where a process starts, so check the prompt's current folder.

**8. A `kill -9` test that killed itself.**
While testing automatic restarts, I looked up the service's PID using the wrong unit name (`task-tracker` instead of `tasktracker`). `systemctl show` returned `0` for the nonexistent unit, and `sudo kill -9 0` doesn't target "process 0": it signals **every process in the current process group**, so it killed the `sudo kill` command itself. It was harmless here, but a close relative, `kill -9 -1`, signals every process the caller can reach, which as root means the entire system.
_Lesson:_ verify a PID is a real, non-zero number before killing it, especially in scripts.

**9. `journalctl` didn't show the restart after a kill.**
`journalctl -u tasktracker -n 15` showed only the _new_ process's startup output, because the app prints a long banner at startup that pushed `systemd`'s "killed" and "scheduled restart" messages out of the last 15 lines. `--since "10 min ago"` showed the full sequence.

**10. Two Nginx config mistakes caught before they caused problems.**
My first HTTPS block used `listen 443` without the `ssl` parameter, which would have served plain, unencrypted HTTP on port 443. And Ubuntu's default site was still enabled; since it also claims `default_server` on port 80, Nginx would have refused to load my config with a duplicate default server error. Removing the default site's link and adding `ssl` fixed both.

## Repository layout

```
.
├── README.md
├── configs/
│   ├── nginx/        # tasktracker site config
│   ├── ssh/          # SSH server configuration
│   └── systemd/      # tasktracker.service unit
└── scripts/          # backup script (Milestone 4)
```

Secrets (`.env` files, private keys) are excluded with `.gitignore` and never committed. The TLS certificate is also left out, since it's tied to this VM's IP and is easy to regenerate with the command above.

## Next steps

- **Milestone 4:** a backup script (using PostgreSQL's own backup tooling for the database) scheduled with a `systemd` timer, plus troubleshooting drills using only `systemctl status`, `journalctl`, and Nginx's error log.
- **Automation:** a script that takes a fresh Ubuntu Server snapshot and performs every milestone automatically.
- **Static IP:** configure a fixed address with netplan, so the certificate's Subject Alternative Name always matches.
- **Extra hardening:** `systemd` sandboxing options for the service, and rate-limiting SSH connections in `ufw`.
