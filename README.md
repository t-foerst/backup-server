# backup-server

Docker-basierter Backup-Server: **[Garage](https://garagehq.deuxfleurs.fr/)** (S3-Storage) + **[Netbird](https://netbird.io/)** (VPN) + **node_exporter** (Metrics).

Backup-Clients (restic, rclone, ...) laufen auf anderen Rechnern und schreiben per S3 übers Netbird-VPN auf diesen Server.

## Setup

```bash
./scripts/setup-env.sh   # .env mit Secrets anlegen
# NETBIRD_SETUP_KEY (aus Netbird-Dashboard) in .env eintragen
docker compose up -d
docker compose exec netbird netbird status   # Netbird-IP ablesen
```

Garage legt beim ersten Start automatisch Bucket + Access-/Secret-Key an (`.env`).

## Client-Beispiel (restic)

```bash
export AWS_ACCESS_KEY_ID=<GARAGE_DEFAULT_ACCESS_KEY>
export AWS_SECRET_ACCESS_KEY=<GARAGE_DEFAULT_SECRET_KEY>
restic -r s3:http://<netbird-ip>:3900/<GARAGE_DEFAULT_BUCKET> init
```

Path-style Addressing, Region `garage`, kein TLS (läuft schon verschlüsselt durchs VPN).

## Clients

| Client | Bucket | Key |
| --- | --- | --- |
| Velero (k3s) | `k3s-backup` | Default-Key |
| Home Assistant (HACS „S3 Compatible“) | `ha-backup` | `ha-backup` |

Neuer Client mit eigenem Bucket + Key:

```bash
docker compose exec garage /garage bucket create <name>
docker compose exec garage /garage key create <name>
docker compose exec garage /garage bucket allow --read --write --owner <name> --key <name>
```

## Mehr

- Storage/Disks (LVM-Pool, Erweiterung): [STORAGE.md](./STORAGE.md)
- Monitoring: node_exporter unter `<netbird-ip>:9100` (Prometheus-Target)
- ⚠️ Garage (3900) und node-exporter (9100) laufen auf allen Host-Interfaces, nicht nur Netbird - bei öffentlicher IP per Firewall auf `100.64.0.0/10` + `localhost` einschränken
