FrappeManager (frappemanager) is a tool that simplifies the process of creating and managing development environments for Frappe-based apps.

- If you have created site named `frontend` then it's url will be http://frontend.localhost.
- `frappe-manager` overrides the `bench` command provided by Frappe. It adds functionality to automatically restart the Bench development server on each invocation of the `bench` command within the Bench environment.
- **Site Management**: Only one site can be active at a time in a single machine. When the `site start` command is given, all other sites are stopped, and the specified site is started.
- **Default Branches**: In the `fm create <sitename>` command, the default `--frappe-branch` is set to `version-15`, and the default branch name for apps, specified with the `--apps` flag, is set to the default branch on GitHub.