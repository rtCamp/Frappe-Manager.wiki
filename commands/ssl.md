## `fm ssl`

Perform operations related to ssl.

**Usage**:

```console
$ fm ssl [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* [`delete`](https://github.com/rtCamp/Frappe-Manager/wiki/ssl#fm-ssl-delete) : Delete bench ssl certficate.
* [`renew`](https://github.com/rtCamp/Frappe-Manager/wiki/ssl#fm-ssl-renew)  : Renew bench ssl certificate.

### `fm ssl delete`

Delete bench ssl certficate.

**Usage**:

```console
$ fm ssl delete [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--help`: Show this message and exit.

### `fm ssl renew`

Renew bench ssl certficate.

**Usage**:

```console
$ fm ssl renew [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--all / --no-all`: Renew ssl cert for all benches.  [default: no-all]
* `--help`: Show this message and exit.

