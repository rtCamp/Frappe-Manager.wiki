## `fm code`

Open bench in vscode.

**Usage**:

```console
$ fm code [OPTIONS] [BENCHNAME]
```

**Arguments**:

* `[BENCHNAME]`: Name of the bench.

**Options**:

* `--user TEXT`: Connect as this user.  [default: frappe]
* `-e, --extension TEXT`: List of extensions to install in vscode at startup.Provide extension id eg: ms-python.python
* `-f, --force-start`: Force start the bench before attaching to container.
* `-d, --debugger`: Sync vscode debugger configuration.
* `-w, --work-dir TEXT`: Set working directory in vscode.  [default: /workspace/frappe-bench]
* `--help`: Show this message and exit.

**Examples**:

_Open the bench `example` in VSCode_
```bash
fm code example
```

_Open the bench `example` with force start_
```bash
fm code example -f
```

_Add custom extension other than default_
```bash
fm code example -e vscodevim.vim
```

_Sync Vscode Debugger configuration_
```bash
fm code example -d vscodevim.vim
```

**Reference**:
- https://github.com/rtCamp/Frappe-Manager/issues/9
