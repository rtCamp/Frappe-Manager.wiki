Frappe-Manager (frappe-manager) is a tool that simplifies the process of creating and managing development environments for Frappe based apps.

- If you have created site named `example` then it's url will be http://example.localhost.
- **Default Branch**: In the `fm create <sitename>` command, the default `--frappe-branch` is set to `version-15`, and the default branch name for apps, specified with the `--apps` flag, is set to the default branch on GitHub.

### Operation Insights

- `frappe-manager` overrides the `bench restart` subcommand of `bench`. It adds functionality to restart the bench development server within bench environment.

`frappe-manager` provides these commands as main interface to interact with this project via `fm` cli

## `fm`

Frappe-Manager for creating frappe development environments.

### **Usage**:

```console
$ fm [OPTIONS] COMMAND [ARGS]...
```

#### **Options**:

* `-v, --verbose`: Enable verbose output.
* `-V, --version`: Show Version.
* `--install-completion`: Install completion for the current shell.
* `--show-completion`: Show completion for the current shell, to copy it or customize the installation.
* `--help`: Show this message and exit.

#### **Commands**:

* [`create`](https://github.com/rtCamp/Frappe-Manager/wiki/create): Create a new bench.
* [`delete`](https://github.com/rtCamp/Frappe-Manager/wiki/delete): Delete a bench.
* [`code`](https://github.com/rtCamp/Frappe-Manager/wiki/code): Open bench in vscode.
* [`list`](https://github.com/rtCamp/Frappe-Manager/wiki/list): Lists all of the available benches.
* [`info`](https://github.com/rtCamp/Frappe-Manager/wiki/info): Shows information about given bench.
* [`logs`](https://github.com/rtCamp/Frappe-Manager/wiki/logs): Show frappe server logs or container logs for a given bench.
* [`self`](https://github.com/rtCamp/Frappe-Manager/wiki/self): Perform operations related to the fm itself.
* [`services`](https://github.com/rtCamp/Frappe-Manager/wiki/services): Handle global services.
* [`shell`](https://github.com/rtCamp/Frappe-Manager/wiki/shell): Spawn shell for the give bench.
* [`ssl`](https://github.com/rtCamp/Frappe-Manager/wiki/ssl): Perform operations related to ssl.
* [`start`](https://github.com/rtCamp/Frappe-Manager/wiki/start): Start a bench.
* [`stop`](https://github.com/rtCamp/Frappe-Manager/wiki/stop): Stop a bench.
* [`update`](https://github.com/rtCamp/Frappe-Manager/wiki/update): Update bench.

#### Have questions? Check out our [FAQ section](https://github.com/rtCamp/Frappe-Manager/wiki/FAQ) for quick answers.
