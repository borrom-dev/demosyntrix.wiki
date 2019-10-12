## Login
```
sudo -u postgres psql
```

## Select database
```
\c {database_name}
```

## Remote connect config

```
cd /etc/postgresql/{version}/main/postgres.conf

=> listen_addresses = '*'
```
## Telnet connection test

```
```

## Upload file

```
scp  -r file root@api_address:

```

## Restart Nginx
```
 sudo systemctl restart {server_name}
```
or
```
sudo systemctl restart app.service
```

## Log service
```
journalctl -u {service_name} {option}
```

