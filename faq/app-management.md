# Frappe App Management

This guide covers how to manage Frappe apps, including installing official apps, custom apps, and creating new apps.

## Installing Official Frappe Apps

1. Open the site shell:
```bash
fm shell <sitename>
```

2. Change directory to frappe-bench

3. Install the app (e.g., `erpnext`):
```bash
bench get-app erpnext
```

4. Restart frappe python env dependent services:
```bash
fm restart <sitename>
```

## Installing Custom Apps

1. Copy your custom app to `/home/<user>/frappe/sites/<site>/workspace` dir.

2. Open the site shell:
```bash
fm shell <sitename>
```

3. Change directory to frappe-bench.

4. Install the app:
```bash
bench get-app /workspace/custom-app
```

5. Restart frappe python env dependent services:
```bash
fm restart <sitename>
```

## Creating New Apps

1. Open the Frappe container shell within the Bench environment:
```bash
bench new-app example_app
```

This will create a new Frappe app with the basic scaffolding you need to start development.
