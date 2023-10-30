## `fm logs`

Show logs for the given site. 

**Usage**:

```console
$ fm logs [OPTIONS] SITENAME
```

**Arguments**:

* `SITENAME`: Name of the site.  [required]

**Options**:

* `--service TEXT`: Specify Service  [default: frappe]
* `--follow / --no-follow`: Follow logs.  [default: no-follow]
* `--help`: Show this message and exit.

**Examples**:

_site example show logs of frappe container_
```bash
fm logs example 
```

_site example show logs of nginx container and follow_
```bash
fm logs example --follow
```

