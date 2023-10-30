## `fm shell`

Open shell for the give site. 

**Usage**:

```console
$ fm shell [OPTIONS] SITENAME
```

**Arguments**:

* `SITENAME`: Name of the site.  [required]

**Options**:

* `--user TEXT`: Connect as this user.
* `--service TEXT`: Specify Service  [default: frappe]
* `--help`: Show this message and exit.

**Examples**:

_Spawn shell for site example, `frappe` user, service `frappe`__
```bash
fm shell example
```
_Spawn shell for site example, `root` user, service `frappe`__
```bash
fm shell example --user root
```
_Spawn shell for site example, `root` user, service `nginx`__
```bash
fm shell example --service nginx --user root
```

