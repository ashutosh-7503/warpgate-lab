# Warpgate in front of MySQL: setup procedure (steps 1-6)

Warpgate v0.32.0 runs in Docker as a proxy between users and MySQL 8.4. Two users from different teams get read-only access to different tables. All commands run on the host, in the project root (`~/projects/warpgate-tut`), unless stated otherwise.

```
laptop (mysql CLI / TablePlus)
   |  TLS, user "alice:mysql-sales" + Warpgate password
   v
warpgate container  (:8888 admin UI, :33306 MySQL)
   |  TLS, stored MySQL account (wg-sales-ro / wg-support-ro)
   v
mysql container (not published to the host)
```

| Warpgate user | Role | Target | MySQL account | Tables (SELECT only) |
|---|---|---|---|---|
| `alice` | `sales-team` | `mysql-sales` | `wg-sales-ro` | `appdb.customers`, `appdb.orders` |
| `bob` | `support-team` | `mysql-support` | `wg-support-ro` | `appdb.tickets` |

## Step 1: Docker network and Warpgate setup

Create a private network so Warpgate and MySQL can reach each other by container name.
```bash
docker network create warpgate-net
```

Make a folder for Warpgate's config and database. It is mounted at `/data` in the container.
```bash
mkdir -p warpgate/data
```

Download the stable image and run the one-time interactive setup. It writes `warpgate.yaml`, the SQLite database, TLS cert and keys into `warpgate/data`, and creates the `admin` user. We answered "yes" to session recording and set an admin password.
```bash
docker pull ghcr.io/warp-tech/warpgate:latest
docker run --rm -it -v "$PWD/warpgate/data:/data" ghcr.io/warp-tech/warpgate setup
```

Start Warpgate on `warpgate-net`, publishing only the admin UI (8888) and the MySQL listener (33306). The other listeners from the generated config (SSH, Kubernetes, PostgreSQL) stay unreachable because their ports are not published.
```bash
docker run -d --name warpgate --network warpgate-net \
  -p 8888:8888 -p 33306:33306 \
  -v "$PWD/warpgate/data:/data" \
  ghcr.io/warp-tech/warpgate
docker logs warpgate
```
Admin UI: https://localhost:8888/@warpgate/admin (self-signed cert, accept the browser warning).

> Our first run missed `--network warpgate-net`. Warpgate then could not resolve `mysql`. Fix without recreating: `docker network connect warpgate-net warpgate`.

## Step 2: MySQL with sample data

Set passwords in the shell without echoing them or saving them in history. `read -rs` reads silently. Run one at a time.
```bash
read -rs MYSQL_ROOT_PASSWORD; export MYSQL_ROOT_PASSWORD
read -rs SALES_PW; export SALES_PW
read -rs SUPPORT_PW; export SUPPORT_PW
```

Start MySQL 8.4 on the same network. Its port is not published, so only Warpgate can reach it. `-e MYSQL_ROOT_PASSWORD` takes the value from the shell. The loop waits until MySQL accepts connections.
```bash
docker run -d --name mysql --network warpgate-net \
  -e MYSQL_ROOT_PASSWORD \
  -v mysqldata:/var/lib/mysql \
  mysql:8.4
until docker exec -e MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql mysql -uroot -e "SELECT 1" >/dev/null 2>&1; do sleep 2; done; echo ready
```

## Step 3: MySQL accounts and grants

Create `appdb` with three tables, and one MySQL account per team. Table limits live in these grants. Warpgate only picks which account a user's session uses. The heredoc is unquoted (`<<EOF`) so the shell fills in the passwords.
```bash
docker exec -i -e MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql mysql -uroot <<EOF
CREATE DATABASE appdb;
CREATE TABLE appdb.customers (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
CREATE TABLE appdb.orders (id INT PRIMARY KEY AUTO_INCREMENT, customer_id INT, amount DECIMAL(10,2));
CREATE TABLE appdb.tickets (id INT PRIMARY KEY AUTO_INCREMENT, subject VARCHAR(100), status VARCHAR(20));
INSERT INTO appdb.customers (name) VALUES ('acme'), ('globex');
INSERT INTO appdb.orders (customer_id, amount) VALUES (1, 100.50), (2, 75.00);
INSERT INTO appdb.tickets (subject, status) VALUES ('login broken', 'open'), ('refund', 'closed');
CREATE USER 'wg-sales-ro'@'%' IDENTIFIED BY '$SALES_PW';
GRANT SELECT ON appdb.customers TO 'wg-sales-ro'@'%';
GRANT SELECT ON appdb.orders TO 'wg-sales-ro'@'%';
CREATE USER 'wg-support-ro'@'%' IDENTIFIED BY '$SUPPORT_PW';
GRANT SELECT ON appdb.tickets TO 'wg-support-ro'@'%';
EOF
```

Check the grants.
```bash
docker exec -e MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql mysql -uroot \
  -e "SHOW GRANTS FOR 'wg-sales-ro'@'%'; SHOW GRANTS FOR 'wg-support-ro'@'%';"
```

Optional: confirm a MySQL password works directly, before giving it to Warpgate.
```bash
docker exec -e MYSQL_PWD="$SALES_PW" mysql mysql -uwg-sales-ro -e "SELECT CURRENT_USER();"
```

## Step 4: Warpgate roles, targets and users (CLI)

Warpgate v0.32.0 manages targets and access roles from YAML resource files (`warpgate config ...`) and creates users with `warpgate create-user`. No web UI needed.

Create the resources folder. Folders need `700` (the `x` bit), files `600`. A folder with `600` gives "Permission denied (os error 13)".
```bash
mkdir -p warpgate/data/resources
chmod 700 warpgate/data/resources
```

`warpgate/data/resources/roles.yaml`: the two access roles (teams). No secrets.
```yaml
apiVersion: warpgate/v1
kind: Role
metadata: { name: sales-team }
spec: { description: "Sales team" }
---
apiVersion: warpgate/v1
kind: Role
metadata: { name: support-team }
spec: { description: "Support team" }
```

`warpgate/data/resources/targets.yaml`: one target per MySQL account. `roles:` is the role-to-target assignment. Contains MySQL passwords: keep it `600` and out of git.
```yaml
apiVersion: warpgate/v1
kind: Target
metadata: { name: mysql-sales }
spec:
  roles: [sales-team]
  options:
    mysql:
      host: mysql
      port: 3306
      username: wg-sales-ro
      auth: { kind: password, password: "<SALES_PW value>" }
      default_database_name: appdb
      tls: { mode: required, verify: false }
---
apiVersion: warpgate/v1
kind: Target
metadata: { name: mysql-support }
spec:
  roles: [support-team]
  options:
    mysql:
      host: mysql
      port: 3306
      username: wg-support-ro
      auth: { kind: password, password: "<SUPPORT_PW value>" }
      default_database_name: appdb
      tls: { mode: required, verify: false }
```
- `tls: required, verify: false`: encrypted, but MySQL's self-signed cert is not checked. Fine for a local POC.
- Auth kinds available for MySQL targets: `password` or `iam_role` (AWS RDS only).

Validate (syntax and references), preview the changes, then apply (asks for confirmation). Re-run `plan` and `apply` after every YAML change. No restart needed.
```bash
chmod 600 warpgate/data/resources/*.yaml
docker exec warpgate warpgate config validate /data/resources
docker exec warpgate warpgate config plan /data/resources
docker exec -it warpgate warpgate config apply /data/resources
```

Create the users with their Warpgate passwords and roles. The password is read silently, passed by env var, then cleared.
```bash
read -rs ALICE_PW; docker exec -e WARPGATE_NEW_USER_PASSWORD="$ALICE_PW" warpgate warpgate create-user alice -r sales-team; unset ALICE_PW
read -rs BOB_PW; docker exec -e WARPGATE_NEW_USER_PASSWORD="$BOB_PW" warpgate warpgate create-user bob -r support-team; unset BOB_PW
```

## Step 5: Connect as both users

Username is `<warpgate-user>:<target>`, password is the Warpgate password. Warpgate only accepts TLS and cleartext password auth (inside TLS), hence the two flags. Use `127.0.0.1`: `localhost` makes the mysql client use a local Unix socket instead of TCP.
```bash
mysql -h 127.0.0.1 -P 33306 -u 'alice:mysql-sales' -p --ssl-mode=REQUIRED --enable-cleartext-plugin
mysql -h 127.0.0.1 -P 33306 -u 'bob:mysql-support' -p --ssl-mode=REQUIRED --enable-cleartext-plugin
```

TablePlus (no tunnel needed): host `127.0.0.1`, port `33306`, user `alice:mysql-sales`, Warpgate password, database `appdb`, SSL `REQUIRED` without CA verification.

## Step 6: Tests

Run in each session:
```sql
SELECT CURRENT_USER();
SELECT * FROM appdb.customers;
SELECT * FROM appdb.tickets;
INSERT INTO appdb.customers (name) VALUES ('mallory');
```

| Query | alice | bob |
|---|---|---|
| `CURRENT_USER()` | `wg-sales-ro@%` | `wg-support-ro@%` |
| `customers` | rows | denied |
| `tickets` | denied | rows |
| `INSERT` | denied | denied |

`CURRENT_USER()` shows the shared MySQL account behind the target. MySQL never sees `alice` or `bob`. Only Warpgate's logs do.

Wrong target, should be rejected (`sales-team` is not assigned to `mysql-support`):
```bash
mysql -h 127.0.0.1 -P 33306 -u 'alice:mysql-support' -p --ssl-mode=REQUIRED --enable-cleartext-plugin
```

## Troubleshooting

When the target side fails, the mysql client still logs in, then shows `ERROR 2013 Lost connection` on the first query and `ERROR 1045 Access denied` on reconnect. The real cause is in Warpgate's log:
```bash
docker logs --since 5m warpgate 2>&1 | grep -i error
```
- `failed to lookup address information`: Warpgate not on `warpgate-net`.
- `Access denied for user 'wg-sales-ro'@'172.21.0.x'`: the password in `targets.yaml` doesn't match MySQL. Fix it and re-apply.

See `LEARNINGS.md` for more details and `SPECS.md` for the plan and open points.
