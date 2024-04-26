## `fm ssl`

Perform operations related to ssl.

**Usage**:

```console
$ fm ssl [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `delete`
* `renew`

### `fm ssl delete`

**Usage**:

```console
$ fm ssl delete [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--help`: Show this message and exit.

### `fm ssl renew`

**Usage**:

```console
$ fm ssl renew [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--all / --no-all`: Renew ssl cert for all benches.  [default: no-all]
* `--help`: Show this message and exit.

