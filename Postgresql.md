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
listen_addresses = '*'
```
