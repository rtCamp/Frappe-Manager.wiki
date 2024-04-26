## `fm logs`

Show frappe server logs or container logs for a given bench.

**Usage**:

```console
$ fm logs [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--service [frappe|nginx|mariadb|redis-queue|redis-cache|redis-socketio|schedule|socketio]`: Specify compose service name to show container logs.
* `-f, --follow`: Follow logs.
* `--help`: Show this message and exit.

**Examples**:

_show logs of frappe container_
```bash
fm logs example 
```

_show logs of nginx container and follow_
```bash
fm logs example --follow
```

