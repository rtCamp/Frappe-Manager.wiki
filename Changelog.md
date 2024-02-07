**From: `v0.8.3` to `v0.9.0`**
- Sites from directory `~/frappe` moved to internal subdirectory `~/frappe/sites`.

**From: `v0.9.0` to `v0.10.0`**
- Introduced new docker compose project services at `~/frappe/services.`
- Database migration from previous site specific mariadb to global mariadb.
- Introduction of dynamic handling of workers, workers which are specified in `common-site-config.json` reflects into container.
