---
title: "Automatització amb un timer de systemd"
date: 2026-12-08
lastmod: 2026-12-19
description: "Automatització de les còpies de seguretat amb Borg a través d'un script de còpia local i remota, un servei oneshot de systemd amb prioritat baixa i dependència del disc de còpies i un timer diari"
summary: "Servei oneshot i timer diari de systemd per automatitzar les còpies amb Borg"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "systemd"]
series: ["Backups"]
series_order: 8
weight: 80
slug: automatitzacio
---

En aquest article automatizarem el procés de còpies de seguretat que hem vist en articles anteriors, enviant una còpia a un segon servidor per [*](SSH), en mode *append-only*: escriurem un script que farà el bolcat de PostgreSQL, la còpia local, la retenció i la còpia remota, i el programarem perquè s'executi cada dia amb un servei i un *timer* de systemd.

Un ***timer*** de systemd és una unitat que activa un servei en un moment determinat, de manera semblant a una tasca de `cron`. Té alguns avantatges: la sortida de cada execució queda al registre del sistema (`journalctl`), el servei pot dependre d'altres unitats i, si la màquina estava aturada a l'hora prevista, la tasca es pot executar en engegar.

## L'script de còpia

Crea el fitxer `/usr/local/sbin/borg-backup` amb aquest contingut:

```bash
#!/bin/bash
# Borg backup: employees database, /etc and /srv
set -euo pipefail

# BORG_PASSCOMMAND, BORG_REPO (local repository) and REMOTE_REPO
source /root/.config/borg/env
DUMPS=/mnt/backups/postgresql
ARCHIVE="{hostname}-{now:%Y-%m-%dT%H:%M:%S}"

if ! mountpoint -q /mnt/backups; then
    echo "ERROR: /mnt/backups is not mounted" >&2
    exit 1
fi

echo "1. PostgreSQL dump and checksum"
su --login postgres 
   --command "pg_dump --format=custom --compress=0 employees" \
   > "$DUMPS/employees.dump"
su --login postgres \
   --command "psql -d employees --no-align --tuples-only" \
   < /root/employees-checksum.sql > "$DUMPS/employees.checksum"

echo "2. Backup to the local repository"
borg create --stats --compression zstd,3 "::$ARCHIVE" /etc /srv "$DUMPS"

echo "3. Retention in the local repository"
borg prune --list --keep-daily 7 --keep-weekly 4 --keep-monthly 6
borg compact

echo "4. Backup to the remote repository"
borg create --stats --compression zstd,3 "$REMOTE_REPO::$ARCHIVE" \
  /etc /srv "$DUMPS"
```

On:

* `set -euo pipefail`: si qualsevol pas falla, l'script s'atura i acaba amb error. Amb `-u`, també falla si s'usa una variable no definida: per exemple, si no hem afegit `REMOTE_REPO` al fitxer `env`. Amb `-o pipefail`, una canonada (*pipe*) falla si falla qualsevol de les seves ordres, no només la darrera.

* `source /root/.config/borg/env`: l'script no s'executa des d'una sessió interactiva, i per això no passa per `/root/.bashrc`. Carrega les variables del mateix fitxer, de manera que la configuració de Borg és en un sol lloc.

* `mountpoint`: el bolcat es fa al disc de còpies. Si no està muntat, l'script s'atura abans d'escriure'l al directori buit `/mnt/backups` del sistema arrel. Quan l'executa el servei, `RequiresMountsFor` ja ho garanteix, però l'script també s'ha de poder executar a mà amb seguretat.

* Primer es fa la còpia local, que és la més important, i després la remota. Si el servidor remot no és accessible, la còpia local ja s'ha fet, però el servei quedarà marcat com a fallit i es veurà als logs.

* La retenció només s'aplica al repositori local. Al remot, en mode *append-only*, `prune` i `compact` no alliberarien espai: aquest manteniment s'ha de fer des d'una màquina de confiança.

* Borg acaba amb el codi 1 quan hi ha avisos, per exemple si un fitxer ha canviat mentre es copiava. Amb `set -e`, això també atura l'script. És el comportament més prudent, car obliga a mirar el registre.

Fes-lo executable només per a `root`:

```bash
chmod 700 /usr/local/sbin/borg-backup
```

Abans de programar-lo, executa'l una vegada a mà per comprovar que funciona:

```bash
/usr/local/sbin/borg-backup
echo "Exit code: $?"
```

## El servei i el timer

Crea el servei `/etc/systemd/system/borg-backup.service`:

```ini
[Unit]
Description=Borg backup
Wants=network-online.target
After=network-online.target postgresql.service
RequiresMountsFor=/mnt/backups

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/borg-backup
Nice=19
IOSchedulingClass=idle
```
On:

* `Type=oneshot`: el servei executa l'script i acaba; no és un dimoni.

* `Wants` i `After=network-online.target`: la còpia remota necessita la xarxa, i per això el servei espera que estigui configurada. També s'executa després de PostgreSQL, que ha d'estar en marxa per fer el bolcat.

* `RequiresMountsFor=/mnt/backups`: si el disc de còpies no està muntat, el servei falla en lloc d'escriure al disc del sistema.

* `Nice=19` i `IOSchedulingClass=idle`: la còpia té la prioritat més baixa de CPU i de disc, per no alentir PostgreSQL.

El servei no té secció `[Install]`, perquè no l'activarem mai directament en arrencar: l'activarà el *timer*.

Crea ara el *timer* `/etc/systemd/system/borg-backup.timer`. Per defecte, un *timer* activa el servei amb el mateix nom:

```ini
[Unit]
Description=Daily Borg backup

[Timer]
OnCalendar=*-*-* 02:30:00
RandomizedDelaySec=15min
Persistent=true

[Install]
WantedBy=timers.target
```

On:

* `OnCalendar`: cada dia a les 02:30. Pots comprovar una expressió amb `systemd-analyze calendar "*-*-* 02:30:00"`, que mostra la propera data en què es complirà.

* `RandomizedDelaySec`: afegeix un retard aleatori de fins a 15 minuts, perquè diversos servidors no facin la còpia alhora al mateix servidor remot.

* `Persistent=true`: si la màquina estava aturada a l'hora prevista, la còpia es fa en engegar.

## Activar-lo i provar-lo

Fes que systemd llegeixi les unitats noves, activa el *timer* i comprova quan s'executarà per primera vegada:

```bash
systemctl daemon-reload
systemctl enable --now borg-backup.timer
systemctl list-timers borg-backup.timer
```

Per no haver d'esperar fins a les 02:30, executa el servei en aquest moment i comprova'n el resultat i el registre:

```bash
systemctl start borg-backup.service
systemctl status borg-backup.service --no-pager
journalctl -u borg-backup.service --no-pager | tail -n 30
borg list
borg list "$REMOTE_REPO"
```

`systemctl start` no torna fins que el servei `oneshot` acaba. Als dos repositoris hi ha d'haver un arxiu nou i al registre es veurà la sortida de cada pas de l'script, incloses les estadístiques de Borg.

Per veure com s'activa tot sol, pots canviar temporalment `OnCalendar` per `*:0/10` (cada 10 minuts), fer `systemctl daemon-reload` i observar la sortida de `systemctl list-timers` i de `journalctl -u borg-backup.service --follow`. No et descuidis de tornar-lo a deixar com estava.

> Si una execució falla, `systemctl --failed` mostra el servei `borg-backup.service` en estat `failed`. En un servidor real, convé que aquesta fallada generi un avís, per exemple amb l'opció `OnFailure=` del servei o amb una eina de monitoratge.

## Exercici: prova setmanal de restauració

Automatitza la [prova de restauració completa]({{< relref "/posts/sysadmin/backup/restore/" >}}) de l'article sobre restauració amb un segon servei, `restore-test.service`, i un segon *timer*, `restore-test.timer`, que l'activi cada diumenge a les 04:00 (`OnCalendar=Sun 04:00`).

L'script ha de restaurar el darrer arxiu del repositori local en un directori temporal, restaurar la base de dades `employees` amb un altre nom, comparar-ne les sumes de verificació amb les desades a l'arxiu i esborrar-ho tot en acabar. Ha d'acabar amb error si les sumes no coincideixen, de manera que `systemctl --failed` ho mostri.
