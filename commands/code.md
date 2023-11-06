## `fm code`

Open site in vscode. 

**Usage**:

```console
$ fm code [OPTIONS] SITENAME
```

**Arguments**:

* `SITENAME`: Name of the site.  [required]

**Options**:

* `--user TEXT`: Connect as this user.  [default: frappe]
* `-e, --extension TEXT`: List of extensions to install in vscode at startup.Provide extension id eg: ms-python.python  [default: dbaeumer.vscode-eslint, esbenp.prettier-vscode, ms-python.python, ms-python.black-formatter, ms-python.flake8, visualstudioexptteam.vscodeintellicode, VisualStudioExptTeam.intellicode-api-usage-examples]
* `-f, --force-start`: Force start the site before attaching to container.
* `--help`: Show this message and exit.

**Examples**:

_Open the site `example` in VSCode_
```bash
fm code example
```
_Open the site `example` with force start_
```bash
fm code example -f
```
_add more extension other than default_
```bash
fm code example -e vscodevim.vim
```
**Reference**:
- https://github.com/rtCamp/Frappe-Manager/issues/9
