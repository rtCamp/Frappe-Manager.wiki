## `fm create`

Create a new site.

Frappe will be installed by default.

**Usage**:

```console
$ fm create [OPTIONS] SITENAME
```

**Arguments**:

* `SITENAME`: Name of the site  [required]

**Options**:

* `-a, --apps TEXT`: FrappeVerse apps to install. App should be specified in format \<appname\>:\<branch\> or \<appname\>.
* `--developer-mode / --no-developer-mode`: Enable developer mode  [default: developer-mode]
* `--frappe-branch TEXT`: Specify the branch name for frappe app  [default: version-15]
* `--template / --no-template`: Create template site.  [default: no-template]
* `--admin-pass TEXT`: Default Password for the standard 'Administrator' User. This will be used as the password for the Administrator User for all new sites  [default: admin]
* `--enable-ssl / --no-enable-ssl`: Enable https  [default: no-enable-ssl]
* `--help`: Show this message and exit.


**Examples**:

_create example.localhost site with only frappe, version -> version-15_
```bash
fm create example
```

_create example.localhost site with only frappe, version -> develop_
```bash
fm create example --frappe-branch develop
```

_create example.localhost site with frappe, erpnext and hrms, version -> version-15_
```bash
fm create example --apps erpnext:version-15 --apps hrms:version-15
```

