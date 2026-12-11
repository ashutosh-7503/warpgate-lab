# Warpgate POC Spec

## Goal
Run Warpgate locally as a proxy between users and a **MySQL** database. Two users from different teams get access to different tables, read-only. Learn how Warpgate would fit in front of MySQL in future.


## Constraints
- **Do everything possible from the CLI.** Use the web UI only where no CLI way exists.
- Warpgate: latest stable (v0.32.0 at the time of writing). Use the latest stable docs: https://warpgate.null.page/
- Environment: local, Docker containers on network `warpgate-net`.
- The user runs everything. The assistant only guides.
- Image: `ghcr.io/warp-tech/warpgate`, data volume mounted at `/data`.
- Ports (each only if enabled during `warpgate setup`): 8888 admin UI/HTTP, 33306 MySQL.

## Model
- Teams are Warpgate **roles**.
- Users to roles: many-to-many (confirmed by release notes).
- Roles to targets: many-to-many (to be confirmed in the docs).
- A user can reach a target if at least one of their roles is assigned to it.
- A target holds one MySQL account. Table limits come from that account's grants, so different table sets need different accounts and targets.
- MySQL sees only the target's account, not the Warpgate user. Only Warpgate's logs show who did what (to be confirmed).

## Setup

| Item | Value |
|------|-------|
| MySQL accounts | `wg-sales-ro`: SELECT on `appdb.customers`, `appdb.orders`. `wg-support-ro`: SELECT on `appdb.tickets` |
| Targets | `mysql-sales` (uses `wg-sales-ro`), `mysql-support` (uses `wg-support-ro`) |
| Roles | `sales-team`, `support-team` |
| Role to target | `sales-team` -> `mysql-sales`, `support-team` -> `mysql-support` |
| Users | `alice` (`sales-team`), `bob` (`support-team`) |

## How users connect
Same Warpgate host and port. The username is `<warpgate-user>:<target>`. The password is the Warpgate password, not a MySQL one.
```
mysql -h <warpgate-host> -P 33306 -u alice:mysql-sales -p
mysql -h <warpgate-host> -P 33306 -u bob:mysql-support -p
```

## Port forwarding
The Warpgate container is on `warpgate-net` and publishes only the ports we need to the host:
- `-p 8888:8888`: admin UI and user portal (https://localhost:8888, self-signed cert, so expect a browser warning).
- `-p 33306:33306`: MySQL listener.

MySQL itself is not published. Only Warpgate reaches it, over `warpgate-net`. This is the point of the proxy.
SSH (2222), Kubernetes (8443) and PostgreSQL (55432) are enabled in the generated config but not published, so they are unreachable from the host. Optionally disable them later.

## Connecting with TablePlus (GUI)
Connection type: MySQL.
- Host: `127.0.0.1`, port: `33306`
- User: `alice:mysql-sales` (or `bob:mysql-support`)
- Password: the Warpgate password of that user
- SSL: must be ON (docs: Warpgate's MySQL listener only allows TLS). Its cert is self-signed (`/data/tls.certificate.pem`), so do not verify the CA. The client must allow cleartext password auth (`mysql_clear_password`, sent over TLS).
- Username separator: `alice:mysql-sales` or `alice#mysql-sales`.
- Limitation (docs): MySQL text protocol only, prepared statements are not supported. Some GUI clients and drivers may fail because of this.
- No tunnel is needed (unlike Teleport's `tsh proxy db`), because Warpgate speaks the MySQL protocol directly.

## Tests
- Alice reads `customers` and `orders`, not `tickets`.
- Bob reads `tickets`, not `customers` and `orders`.
- Alice tries `alice:mysql-support` and is rejected (role not assigned to that target).
- Neither user can write.
- The Warpgate session log shows who connected, to which target, and when.
- Time limits: try a role assignment with an expiry, and a ticket with an expiry and/or use count. Check whether an open session is cut off at expiry.
- **Find where Warpgate stores its logs** (sessions, recordings, query logs if any, application logs) and how to read them from the CLI and the admin UI.

## Steps (mark as done)
- [x] 1. Docker network (`warpgate-net`) and Warpgate setup (`warpgate setup` done, config in `warpgate/data/warpgate.yaml`, admin user `admin`, session recording on, MySQL listener on 33306)
- [x] 1b. Start the Warpgate container and log in to the admin UI
- [x] 2. MySQL 8.4 with sample data (`customers`, `orders`, `tickets`)
- [x] 3. MySQL accounts and grants (`wg-sales-ro`, `wg-support-ro`)
- [x] 4. Warpgate targets and roles via `warpgate config apply` (YAML in `warpgate/data/resources/`), users via `warpgate create-user`
- [x] 5. Connect as `alice` and `bob` (mysql CLI: `--ssl-mode=REQUIRED --enable-cleartext-plugin`). Table access checked for both.
- [x] 5b. Connect with TablePlus
- [x] 6. Run the tests
- [x] 7. Integrate rotation of passwords
- [x] 8. Find and read the logs (location, format, what is recorded for MySQL)
- [x] 9. Time limits: role assignment expiry, tickets, session approvals (check docs)

## Later (optional)
- MySQL TLS with a trusted CA: mkcert cert for host `mysql`, mount the CA into Warpgate's `/etc/ssl/certs`, set target `tls.verify: true`.
- Rotating credentials: MySQL account passwords stored in targets, and Warpgate user passwords.
- SSO (OIDC) so users log in with an existing identity provider instead of Warpgate passwords.
- SSO + GUI client (TablePlus): test access tickets vs in-browser approval. Check whether API tokens work as a MySQL password.

## Log hints from the generated config (`warpgate.yaml`)
- `database_url: sqlite:/data/db`: sessions and the audit data are in this SQLite file.
- `log.retention: 7days`, `log.audit_retention` about 1 year, `log.send_to: null` (no external log shipping), `log.format: text`.
- Session recording was enabled during setup. Where recordings are stored is to be checked in step 7.

## Open points
- Is the roles-to-targets link many-to-many? (docs)
- MySQL query logs: the docs say sessions show a query log in the admin UI (Recordings page). Check the detail in step 7.
- CLI setup (checked in the v0.32.0 binary): `warpgate config apply <path>` applies YAML resource files (targets, target groups, access roles, SSH client keys). The target's `roles` list is the role-to-target link. `warpgate create-user <name> -r <role>` creates users (password from `WARPGATE_NEW_USER_PASSWORD`). `warpgate config schema` prints the YAML schema.
- Is an open session cut off when access expires?
- Can everything be done from the CLI through the admin API, or is the web UI needed?
- Does Warpgate-to-MySQL TLS need setting up, and how?
