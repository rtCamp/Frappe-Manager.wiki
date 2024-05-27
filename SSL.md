## How to create a bench with ssl?

When setting up a bench, ensure to include the --ssl flag in the fm create command. This will utilize the Letsencrypt HTTP01 challenge to generate the SSL certificate. Additionally, remember to point the domain's DNS to the appropriate location.

```shell
fm create example.com --ssl letsencrypt
```


## How to update an existing bench with ssl?

To enable SSL in an existing bench, use the --ssl flag with the fm update command. This will utilize the Letsencrypt HTTP01 challenge to generate the SSL certificate. Additionally, remember to point the domain's DNS to the appropriate location.

```shell
fm update example.com --ssl letsencrypt
```

## How to remove ssl from existing bench with ssl?

To remove SSL from an existing bench, use the –ssl flag with the fm update command

```shell
fm update example.com --ssl disable
```

or alternatively you can use the fm ssl delete command

```shell
fm ssl delete example.com
```

## How to add automatic SSL renewal?

- For automatic SSL certificate renewal, add the following cron job. This cron will execute at midnight on the first day of each month.
- Configure this in `host` machine not in the containers.

### For specific bench

```shell
0 0 1 * * fm ssl renew example.com >> ~/frappe/logs/renew.logs
```

### For all benches

```shell
0 0 1 * * fm ssl renew --all >> ~/frappe/logs/renew.logs
```





Document Title

