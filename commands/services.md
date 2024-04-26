## `fm services`

Handle global services.

**Usage**:

```console
$ fm services [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* [`restart`](https://github.com/rtCamp/Frappe-Manager/wiki/services#fm-services-restart): Restarts global services.
* [`shell`](https://github.com/rtCamp/Frappe-Manager/wiki/services#fm-services-shell): Open shell for the specificed global service.
* [`start`](https://github.com/rtCamp/Frappe-Manager/wiki/services#fm-services-start): Starts global services.
* [`stop`](https://github.com/rtCamp/Frappe-Manager/wiki/services#fm-services-stop): Stops global services.

### `fm services restart`

Restarts global services.

**Usage**:

```console
$ fm services restart [OPTIONS] SERVICE_NAME:{global-db|global-nginx-proxy}
```

**Arguments**:

* `SERVICE_NAME:{global-db|global-nginx-proxy}`: Name of the services_manager.  [required]

**Options**:

* `--help`: Show this message and exit.

### `fm services shell`

Open shell for the specificed global service.

**Usage**:

```console
$ fm services shell [OPTIONS] SERVICE_NAME:{global-db|global-nginx-proxy}
```

**Arguments**:

* `SERVICE_NAME:{global-db|global-nginx-proxy}`: Name of the services_manager.  [required]

**Options**:

* `--user TEXT`: Connect as this user.
* `--help`: Show this message and exit.

### `fm services start`

Starts global services.

**Usage**:

```console
$ fm services start [OPTIONS] SERVICE_NAME:{global-db|global-nginx-proxy}
```

**Arguments**:

* `SERVICE_NAME:{global-db|global-nginx-proxy}`: Name of the services_manager.  [required]

**Options**:

* `--help`: Show this message and exit.

### `fm services stop`

Stops global services.

**Usage**:

```console
$ fm services stop [OPTIONS] SERVICE_NAME:{global-db|global-nginx-proxy}
```

**Arguments**:

* `SERVICE_NAME:{global-db|global-nginx-proxy}`: Name of the services_manager.  [required]

**Options**:

* `--help`: Show this message and exit.
