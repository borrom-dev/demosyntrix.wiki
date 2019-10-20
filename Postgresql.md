## Create database user

## Set password for user

## Login
```
sudo -U postgres psql
```
## Create database for user

## Select database
```
\c {database_name}
```
## Connect to database in localhost

```
psql -U postgres -h localhost -W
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

## Basic telnet command
```
netstat -nlt
```
## Blog your droplet with firewall 

