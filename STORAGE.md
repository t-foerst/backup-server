# Storage-Pool fuer Garage-Objektdaten

Die reinen Objektdaten von Garage (`data_dir`, die eigentlichen Backup-Bytes)
liegen auf einem **LVM-Pool** aus einer oder mehreren HDDs, der bei Bedarf um
weitere Platten erweitert wird. Die Metadaten (`meta_dir`, klein und
latenzempfindlich) bleiben bewusst auf der Systemplatte in einem normalen
Docker-Volume.

## Warum LVM linear (JBOD)

- Einfachste Erweiterung: neue Platte rein, ein Script ausfuehren, Kapazitaet
  ist online sofort verfuegbar - kein Rebuild/Resilver, keine Wartezeit.
- Kein RAID/Parity-Overhead - die volle Kapazitaet jeder Platte zaehlt.
- Bewusster Trade-off: **keine Redundanz**. Faellt eine Platte im Pool aus,
  ist das gesamte logische Volume betroffen (nicht nur die Dateien dieser
  einen Platte, wie es z.B. bei mergerfs waere). Das ist hier akzeptiert,
  weil die Backups selbst schon die Redundanz der Gesamtarchitektur sind -
  dieser Server haelt ohnehin nur eine Kopie (Garage laeuft mit
  `replication_factor = 1`).

## Einmaliges Setup (erste Platte)

```bash
lsblk                              # richtige, leere Platte identifizieren!
sudo ./scripts/lvm-init-pool.sh /dev/sdX
```

Das Script:
1. legt eine GPT-Partitionstabelle mit einer Partition an,
2. erstellt PV -> Volume Group `vg_backup` -> Logical Volume `lv_garage_data`,
3. formatiert mit XFS,
4. traegt den Mount per UUID in `/etc/fstab` ein und mountet unter
   `/mnt/backup-pool` (bzw. `BACKUP_POOL_MOUNT` aus `.env`, falls gesetzt).

Danach `docker compose up -d` (bzw. neu starten, falls schon gelaufen) -
`garage-data` wird dann von diesem Mount aus in den Container gebunden.

## Spaeter eine weitere Platte hinzufuegen

```bash
lsblk                              # neue, leere Platte identifizieren!
sudo ./scripts/lvm-add-disk.sh /dev/sdY
```

Das Script haengt die neue Platte an `vg_backup`, erweitert
`lv_garage_data` und vergroessert das XFS-Dateisystem online -
Garage/Docker muessen dafuer nicht gestoppt werden.

## Platte durch eine groessere ersetzen

Statt anzuhaengen laesst sich eine Platte auch online ersetzen. Dafuer
**nicht** `lvm-add-disk.sh` benutzen: Das vergroessert das XFS sofort ueber
beide Platten, und XFS laesst sich nicht wieder verkleinern.

Feste Namen aus `/dev/disk/by-id/` verwenden, `sdX` kann sich nach einem
Umbau verschieben. **Loescht die neue Platte vollstaendig.** In `tmux`
ausfuehren, `pvmove` dauert mehrere Stunden:

```bash
NEU=/dev/disk/by-id/ata-<neue Platte>
ALT=/dev/disk/by-id/ata-<alte Platte>

sudo wipefs -a $NEU
sudo parted -s $NEU mklabel gpt mkpart primary 0% 100%
sudo udevadm settle
sudo pvcreate $NEU-part1
sudo vgextend vg_backup $NEU-part1
sudo pvmove -i 60 $ALT-part1 $NEU-part1

sudo pvs -o pv_name,vg_name,pv_size,pv_used   # alte Platte: Used muss 0 sein
sudo vgreduce vg_backup $ALT-part1
sudo pvremove $ALT-part1
sudo lvextend -l +100%FREE /dev/vg_backup/lv_garage_data
sudo xfs_growfs /mnt/backup-pool
```

Garage kann dabei weiterlaufen, `/etc/fstab` bleibt unveraendert (gleiche
UUID). Ein abgebrochenes `pvmove` setzt `sudo pvmove` ohne Argumente fort.

## Kontrolle

```bash
sudo vgs vg_backup      # Volume Group: Gesamt-/freie Kapazitaet
sudo lvs vg_backup      # Logical Volume
df -h /mnt/backup-pool  # tatsaechlich genutzter/freier Platz im Dateisystem
```

## Wichtig

- Beide Scripts **loeschen die angegebene Platte vollstaendig**. Immer erst
  mit `lsblk` pruefen, dass das richtige Geraet angegeben wird.
- Faellt eine Platte im Pool aus, ist der gesamte Pool betroffen (siehe
  oben). Ein Ausfall ersetzt also nicht die Notwendigkeit, wichtige Daten
  zusaetzlich woanders zu sichern - dieser Server *ist* bereits das Backup,
  er sollte selbst kein Single Point of Failure fuer die einzige Kopie sein.
