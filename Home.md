Welcome to the tryrocket-cloud wiki!

## Naming

*<company>-<product>-<product-type>-<region>-<protocol>-<env>-<backup-tool>*

- hetzner-storagebox-bx11-fsn1-sftp-restic
- ionos-objectstorage-eu-central-1-s3-restic

## TrueNAS

```bash
# check status
curl -X 'GET' \
                    'http://truenas.tryrocket.cloud/api/v2.0/system/ready' \
                    -H 'accept: application/json' \
                    -H 'Authorization: Bearer <api-key>'
```

## Network

```sh
# traffic scan
sudo tcpdump -i en0 udp port 53
```

## MikroTik as DNS Server

```sh
# kube-system/coredns
[ERROR] plugin/errors: 2 www.youtube.com. A: dns: overflow unpacking uint32
```

DNS server returned a bigger DNS UDP payload than RFC allows. And CoreDNS didn't really like it. 

More information: https://maciej.lasyk.info/2022/Apr/12/coredns-problems-with-mikrotik-router/

```sh
/ip dns set max-udp-packet-size=512
```

## Database

```sql
-- Create app user
CREATE ROLE "u-gitea" WITH
    LOGIN
    NOSUPERUSER 
    NOCREATEDB 
    NOCREATEROLE 
    NOINHERIT 
    NOREPLICATION 
    NOBYPASSRLS 
    CONNECTION LIMIT -1 
    PASSWORD 'test12132';

-- Create a database
CREATE DATABASE gitea OWNER "u-gitea";

-- Create vault user
CREATE ROLE "v-gitea" WITH 
    LOGIN 
    NOSUPERUSER 
    NOCREATEDB 
    CREATEROLE 
    NOINHERIT 
    NOREPLICATION 
    NOBYPASSRLS 
    CONNECTION LIMIT -1 
    PASSWORD 'test12132';
GRANT CONNECT ON DATABASE gitea TO "v-gitea";
GRANT "u-gitea" TO "v-gitea" WITH ADMIN OPTION;
```
