There are two configs that `fm` is configured with.

## `fm_config.toml`

Main config for `fm`.

### Sample `fm_config.toml`

```
version = "0.14.0"

[letsencrypt]
email = 'cloudflare@example.co'
api_key = '0123456789abcdef0123456789abcdef01234'
api_token = '0123456789abcdef0123456789abcdef01234567'
```

### Configuration parameters

| Attribute Name | User Editable | Example value                              | Description                                                                                                                                                                                                                                          |
|:--------------:|:-------------:|:------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `version`      | false         | "0.14.0"                                   | Denotes current version of fm.                                                                                                                                                                                                                       |
| `email`        | true          | "cloudflare@example.com"                   | The email address associated with Let's Encrypt. This is used for notifications, recovery and used with `api_key` for Global Api key of cloudflare. More [info](https://certbot-dns-cloudflare.readthedocs.io/en/stable/#certbot-cloudflare-key-ini) |
| `api_token`    | true          | "0123456789abcdef0123456789abcdef01234567" | Cloudflare Global API Key for Let's Encrypt DNS01 Challenge.                                                                                                                                                                                         |
| `api_key`      | true          | "0123456789abcdef0123456789abcdef01234"    | Cloudflare API token for Let's Encrypt DNS01 Challenge.                                                                                                                                                                                              |

## `bench_config.toml`

- Each bench have there own config as `bench_config.toml` in there root directory.
- The config gets created when bench is created and can be customized to enable disable specific features.
- After editing the config user have to run command `fm start <benchname>` to sync the configuration.

### Sample `bench_config.toml`

```
name = "fm.com"
developer_mode = false
admin_tools = false
environment_type = "prod"

[ssl]
ssl_type = "letsencrypt"
hsts = "off"
preferred_challenge = "http01"
email = "cloudflare@exampl.com"
api_key = '0123456789abcdef0123456789abcdef01234'
api_token = '0123456789abcdef0123456789abcdef01234567'
```

### Configuration parameters

| Attribute Name        | User Editable | Expected Values        | Example value                                    | Description                                                                                                                                                                                                                                          |
|:---------------------:|:-------------:|:----------------------:|:------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `name`                | false         | string                 | "fm.com"                                         | Denote bench name and site_name.                                                                                                                                                                                                                     |
| `developer_mode`      | true          | boolean                | false                                            | Sets frappe developer mode.                                                                                                                                                                                                                          |
| `admin_tools`         | true          | boolean                | false                                            | Enables admin tools(i.e mailhog and adminer) of fm.                                                                                                                                                                                                  |
| `environment_type`    | true          | "prod"<br>or "dev"     | "dev"                                            | Sets bench environment.                                                                                                                                                                                                                              |
| `ssl_type`            | true          | "letsencrypt"          | "letsencrypt"                                    | Sets ssl type which will be used by fm.                                                                                                                                                                                                              |
| `hsts`                | true          | string                 | "off"<br>or "max-age=2592000; includeSubDomains" | Sets hsts value which will be used by fm. When set to 'off' then hsts header will not be included.                                                                                                                                                   |
| `preferred_challenge` | true          | "http01"<br>or "dns01" | "http01"                                         | Certbot challenge method which will be used.                                                                                                                                                                                                         |
| `email`               | true          | email string           | "cloudflare@example.com"                         | The email address associated with Let's Encrypt. This is used for notifications, recovery and used with `api_key` for Global Api key of cloudflare. More [info](https://certbot-dns-cloudflare.readthedocs.io/en/stable/#certbot-cloudflare-key-ini) |
| `api_token`           | true          | string                 | "0123456789abcdef0123456789abcdef01234567"       | Cloudflare Global API Key for Let's Encrypt DNS01 Challenge.                                                                                                                                                                                         |
| `api_key`             | true          | string                 | "0123456789abcdef0123456789abcdef01234"          | Cloudflare API token for Let's Encrypt DNS01 Challenge.                                                                                                                                                                                              |
