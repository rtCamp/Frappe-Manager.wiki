## `fm start`

Start a bench.

**Usage**:

```console
$ fm start [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `-f, --force`: Force recreate bench containers
* `--help`: Show this message and exit.

**Notes**:
This command also detect chanegs from bench_config.toml and apply it to bench.

**Examples**:

_Start bench example_
```bash
fm start example
```

