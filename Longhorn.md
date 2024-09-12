
## Create volume snapshot

    curl -X POST https://longhorn.tryrocket.cloud/v1/volumes/upsnap?action=snapshotCreate \
    -H "Content-Type: application/json" \
    -d '{
          "name": "hello",
          "labels": {
            "backup": "true",
            "environment": "prod"
          }
        }'

## List Volume snapshots

    curl -X POST 'https://longhorn.tryrocket.cloud/v1/volumes/upsnap?action=snapshotList' \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{}' | jq

## Snapshot delete

    curl -X POST 'https://longhorn.tryrocket.cloud/v1/volumes/upsnap?action=snapshotDelete' \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{"name":"hello"}' | jq

## Create volume from snapshot

    curl -X POST 'https://longhorn.tryrocket.cloud/v1/volumes' \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
      "name": "test",
      "fromBackup": "backup://nfs://192.168.178.120:/mnt/tank/backups-longhorn?backup=backup-1871de038be04e45&volume=upsnap",
      "size": "1Gi",
      "numberOfReplicas": 2
    }' | jq



