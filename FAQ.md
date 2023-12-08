## How to

### **Restart frappe dev server**
  - Open frappe container shell `fm shell <sitename>`
  - Run `bench restart`.

### Logs location
Here are the location you should check for logs.

#### CLI log 
CLI logs can be found at `/home/<user>/frappe/logs/fm.log`

#### Frappe dev server logs
Frappe dev server log can be found at `/home/<user>/frappe/sites/<sitename>/workspace/logs/bench-start.log`

### **Check frappe dev server logs**
  - `bench start` command logs can be found here:
    - In Container: `tail -f /workspace/logs/bench-start.log`
    - On Host: `tail -f /home/<currentuser>/frappe/example.localhost/workspace/logs/bench-start.log`
  - All other Bench-related logs are in the `./logs` directory relative to the Bench environment.

### **Install Frappeverse app**
  - Run `fm shell <sitename>` to open the site shell.
  - Change directory to frappe-bench.
  - Install the app e.g `erpnext`
    ```bash
    bench get-app erpnext
    ```
### **Install custom app**
  - Copy your custom app to `/home/<user>/frappe/<site>/workspace` dir.
  - Run `fm shell <sitename>` to open the site shell.
  - Change directory to frappe-bench.
  - Install the app
    ```bash
    bench get-app /workspace/custom-app
    ```

### **Create custom app**
  - To create a custom app, use the following command in the Frappe container shell within the Bench environment:
    ```bash
    bench new-app example_app
    ```

### **Run bench commands**
   - Open site shell. `fm shell <sitename>`
   - cd to frappe-bench. `cd frappe-bench`
   - You can run your bench commands here.

### **Restart bench environment server**
  To restart the `bench start` server, you can use the enhanced bench command within the environment. This will automatically restart the development server for your Frappe-based apps, ensuring that changes take effect immediately.

### **VSCode Integration**
  The `fm code <sitename>` command opens VSCode and attaches it to the container. This enables full-featured IDE development. Default extensions are provided, and additional extensions can be installed using the `--extension/-e` flag.

#### **Run bench commands in vscode**
  If you have used `fm code <sitename>`, make sure you are in the Bench environment directory. You can run Bench commands directly in the VSCode terminal.

#### **Restart frappe dev server in vscode**
  Run `bench restart` in vscode terminal.

### **Develop apps utilizing Google API**
  - Subdomains of `localhost`, like `example.localhost`, are not supported as a redirect URI in Google Cloud. To fix this issue:
    - Use `localhost` as the redirect URI in Google Cloud.
    - Run `ln -sfn <replace-with-current-sitename.localhost> localhost` in the `sites` directory relative to the root of the Bench environment.

### **`fm create <sitename>` command fails**
  - First delete the site or it will not run. `fm delete <sitename>`
  - Now follow this checklist for error and solution.

##### Checklist
   - `Error response from daemon: Get https://ghcr.io/v2/rtcamp/frappe-manager-mailhog/manifests/v0.8.3: denied: denied`
<br>When you're logged into the Docker ghcr.io registry and your GitHub Personal Access Token (PAT) has expired, you'll encounter this issue. There are two solutions available, so choose the one that suits you best:
       - Log out of the Docker ghcr.io registry by executing this command: `docker logout ghcr.io` then rerun fm command.
<br>OR
       - Generate a new PAT, use it for re-login into ghcr.io, and then rerun fm command."

