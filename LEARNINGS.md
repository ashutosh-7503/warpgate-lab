# Learnings

## Setup
- `warpgate setup` enables SSH, HTTP, Kubernetes, MySQL and PostgreSQL listeners by default. Only ports published with `-p` are reachable from the host.
- Warpgate tightens file modes under `/data` (option `--skip-securing-files` turns this off).
- A folder needs the `x` bit to be entered. `chmod 600` on a folder makes its files unreadable ("Permission denied (os error 13)", `ls` shows `?????????`). Use `700` for folders, `600` for files.

## CLI management (v0.32.0)
- `warpgate config validate|plan|apply <dir>` manages targets, target groups, access roles and SSH client keys from YAML. It reads every `*.yaml`/`*.yml` in the folder, so resources can be split into several files.
- A target's `spec.roles` list is the role-to-target assignment.
- `warpgate create-user <name> -r <role>` creates users. The password comes from `-p` or `WARPGATE_NEW_USER_PASSWORD`.
- `warpgate config schema` prints the YAML schema. MySQL target auth kinds: `password` or `iam_role` (AWS RDS only). No client-cert auth to MySQL.
- After editing YAML, run `plan` then `apply` again. No restart needed.

## Debugging connections
- The mysql client can log in to Warpgate even if the target is broken. The error shows up on the first query as `ERROR 2013 Lost connection`, then `ERROR 1045 Access denied` on auto-reconnect. The real cause is in `docker logs warpgate`.
- `failed to lookup address information: Name or service not known`: the Warpgate container was not on `warpgate-net`. Fixed with `docker network connect warpgate-net warpgate`.
- `Access denied for user 'wg-sales-ro'@'172.21.0.3'`: the password stored in the target didn't match MySQL. With a quoted heredoc (`<<'EOF'`) the shell doesn't expand `$VAR`, so the literal text is written.

## Connecting
- Warpgate's MySQL listener only accepts TLS and uses `mysql_clear_password` (sent inside TLS). mysql CLI needs `--ssl-mode=REQUIRED --enable-cleartext-plugin`.
- Username format: `<warpgate-user>:<target>` or `<warpgate-user>#<target>`. Password is the Warpgate password.
- Server version shows as `8.0.3-Warpgate`.
- Use `127.0.0.1`, not `localhost`. The MySQL client treats `-h localhost` as "use the local Unix socket" (`/var/run/mysqld/mysqld.sock`) and ignores the port, so it never reaches Warpgate's TCP port. `127.0.0.1` forces TCP. Alternative: `-h localhost --protocol=TCP`. GUI clients may behave the same way.
- No tunnel is needed for GUI clients (unlike Teleport's `tsh proxy db`). Port 33306 is published from the container and Warpgate speaks MySQL directly.

## TablePlus and cleartext auth
- Warpgate's MySQL listener only offers `mysql_clear_password`. This is not configurable. Warpgate needs the real password to check it against its own user store and policies, so it can't use MySQL's hash-based challenge methods.
- MySQL client libraries refuse cleartext auth unless the client enables it. TablePlus error: `Authentication plugin 'mysql_clear_password' cannot be loaded: plugin not enabled`.
- Fix without changing TablePlus: start it with `LIBMYSQL_ENABLE_CLEARTEXT_PLUGIN=1` (read by libmysqlclient). Works on Linux (tested). Keep SSL `REQUIRED`, since the password is only protected by TLS.
- TablePlus has no UI option for this (open request: TablePlus-Linux issue #135). Org-wide rollout means pushing the environment variable to machines (device management), not updating TablePlus.
