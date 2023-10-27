FrappeManager (frappemanager) is a tool that simplifies the process of creating and managing development environments for Frappe-based apps.

- If you have created site `frontend` then it's url will be http://fraontend.localhost.
- `frappe-manager` overrides the `bench` command provided by Frappe. It adds functionality to automatically restart the Bench development server on each invocation of the `bench` command within the Bench environment.
- **Site Management**: Only one site can be active at a time in a single machine. When the `site start` command is given, all other sites are stopped, and the specified site is started.
- **Default Branches**: In the `fm create <sitename>` command, the default `--frappe-branch` is set to `version-15`, and the default branch name for apps, specified with the `--apps` flag, is set to the default branch on GitHub.

## CLI Examples

### `fm create`
crate site `exmaple` with app 
#### frappe v14
```bash
fm create example
```
#### frappe v14
```bash
fm create example --frappe-branch version-14
```

#### `ERPNext` and `hrms` both develop and `frappe` v15
```bash
fm create example --apps erpnext:develop --apps hrms:develop
```

#### ERPNext v14, hrms v14 and frappe v14
```bash
fm create example --frappe-branch version-14 --apps erpnext:version-14 --apps hrms:version-14
```

### `fm delete`
#### delete a site named example
```bash
fm delete example
```

### `fm logs`
#### site example show logs of frappe container
```bash
fm logs example 
```
### site example show logs of nginx container and follow
```bash
fm logs example --follow
```

### `fm info`
#### Show information about the site named **example**
```bash
fm info example
```

### `fm list`
#### List all available sites
```bash
fm list
```

### `fm code`
#### Open the site `example` in VSCode
```bash
fm code example
```
#### Open the site `example` with force start
```bash
fm code example -f
```
#### add more extension other than default 
```bash
fm code example -e vscodevim.vim
```

### `fm start`
#### Start site example
```bash
fm start example
```

### `fm stop`
#### Stop site example
```bash
fm stop example
```

### `fm shell`
#### Spawn shell for site example, `frappe` user, service `frappe`
```bash
fm shell example
```
#### Spawn shell for site example, `root` user, service `frappe`
```bash
fm shell example --user root
```
#### Spawn shell for site example, `root` user, service `nginx`
```bash
fm shell example --service nginx --user root
```