## `fm shell`

Spawn shell for the give bench.

**Usage**:

```console
$ fm shell [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--user TEXT`: Connect as this user.
* `--service [frappe|nginx|mariadb|redis-queue|redis-cache|redis-socketio|schedule|socketio]`: Specify compose service name for which to spawn shell.  [default: BenchServicesEnum.frappe]
* `--help`: Show this message and exit.

**Examples**:

_Spawn shell for bench example, `frappe` user, service `frappe`__
```bash
fm shell example
```

_Spawn shell for bench example, `root` user, service `frappe`__
```bash
fm shell example --user root
```

_Spawn shell for bench example, `root` user, service `nginx`__
```bash
fm shell example --service nginx --user root
```

