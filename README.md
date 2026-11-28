# Hardened Linux Web Server

A bare Ubuntu Server VM turned into a secure, self-healing host for my [task-tracker](https://github.com/syedalz/task-tracker) FastAPI app, built step by step from official documentation, `man` pages, and log files rather than tutorials.

The goal is to practise the foundations of Linux administration in one cohesive system: access control, SSH hardening, firewalls, service management, least-privilege permissions, reverse proxying, TLS, and backups. After each milestone, I break things on purpose to check that the safety nets actually work.

## Status

| Milestone | Description                                | Status      |
| --------- | ------------------------------------------ | ----------- |
| 1         | Provision and lock down the server         | ✅ Complete |
| 2         | Run the app as a managed `systemd` service | ✅ Complete |
| 3         | Nginx reverse proxy and HTTPS              | ⏳ Planned  |
| 4         | Automated backups and log troubleshooting  | ⏳ Planned  |

## Architecture

```
  Windows host
       │
       │  SSH (port 22, key-only)
       ▼
┌───────────────────────────────────────────────────────────┐
│ web01 — Ubuntu Server 26.04 LTS (VMware VM)               │
│                                                           │
│  ufw firewall: deny all incoming except 22, 80, 443       │
│                                                           │
│  Nginx :80 / :443  ──proxy──►  127.0.0.1:8000             │
│  (Milestone 3, planned)             │                     │
│                                     ▼                     │
│                    tasktracker.service (systemd)          │
│                    FastAPI app, runs as user `tasktracker`│
│                                     │                     │
│                                     ▼                     │
│                    PostgreSQL 18 (localhost:5432)         │
└───────────────────────────────────────────────────────────┘
```

The app is never exposed to the network directly. It listens only on `127.0.0.1`, and (once Milestone 3 is done) users reach it only through Nginx.

## Environment

- **Host:** Windows laptop running VMware Workstation
- **Server:** Ubuntu Server 26.04 LTS (regular install, not minimized, so `man` pages are available), 2 GB RAM, 20 GB disk with LVM
- **Installed extras:** OpenSSH server only, no optional snaps
- **App stack:** Python virtual environment, FastAPI, PostgreSQL 18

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

## Security decisions, and why

| Decision                                                                | Reason                                                                                                                                                                                                    |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key-only SSH                                                            | The private key never leaves my laptop; the server verifies a signature instead of receiving a password, so there's nothing to guess or intercept.                                                        |
| Root login disabled                                                     | `root` exists on every Linux system, so it's the first username attackers try. Admin work goes through `sudo`, which also logs who did what.                                                              |
| X11 forwarding disabled                                                 | A headless server never needs to forward graphical programs. Turning off unused features shrinks the attack surface.                                                                                      |
| Default-deny firewall                                                   | Only the ports the server actually needs are reachable. Everything else is silently dropped.                                                                                                              |
| App bound to `127.0.0.1`, not `0.0.0.0`                                 | **Defense in depth**: the firewall already blocks port 8000, but even if it were disabled or misconfigured, the app still wouldn't be reachable from the network, because it doesn't listen there at all. |
| Dedicated `nologin` system user                                         | The app runs with only the access it needs, and the account can't be used to log in.                                                                                                                      |
| Root owns the code; the app can only read it                            | If the app were ever compromised, an attacker running as `tasktracker` couldn't modify its code to persist across restarts. Updating the code is a deliberate, privileged action.                         |
| `.env` readable only by root and the app's group                        | It holds the database password, so no other user can read it.                                                                                                                                             |
| Dedicated database role, not the `postgres` superuser                   | Least privilege: the app's credentials only work for the app's own database.                                                                                                                              |
| Service depends on `postgresql.service`, not the versioned cluster unit | The wrapper unit stands for "PostgreSQL is up" without naming a version, so the service keeps working after a PostgreSQL major-version upgrade.                                                           |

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

## Repository layout

```
.
├── README.md
├── configs/
│   ├── ssh/          # SSH server configuration
│   └── systemd/      # tasktracker.service unit
└── scripts/          # backup script (Milestone 4)
```

Secrets (`.env` files, keys) are excluded with `.gitignore` and never committed.

## Next steps

- **Milestone 3:** Nginx reverse proxy on port 80, forwarding `Host` and `X-Forwarded-For`; HTTPS with a self-signed certificate; permanent redirect from HTTP to HTTPS.
- **Milestone 4:** a backup script (using PostgreSQL's own backup tooling for the database) scheduled with a `systemd` timer, plus troubleshooting drills using only `systemctl status`, `journalctl`, and Nginx's error log.
- **Automation:** a script that takes a fresh Ubuntu Server snapshot and performs every milestone automatically.
- **Extra hardening:** `systemd` sandboxing options for the service, and rate-limiting SSH connections in `ufw`.
