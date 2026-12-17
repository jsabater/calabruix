---
title: "Restauració, proves i retenció"
date: 2026-12-08
lastmod: 2026-12-08
description: "Simulació d'un desastre que el RAID no pot evitar, restauració d'una base de dades de PostgreSQL i d'un fitxer antic des d'un repositori de Borg, prova de restauració completa, mesura de l'RTO i política de retenció"
summary: "Restauració d'una base de dades i d'un fitxer des de Borg, prova de restauració completa i política de retenció"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "postgresql"]
series: ["Còpies de seguretat"]
series_order: 5
weight: 50
slug: restauracio
---

Quan parlam de còpies de seguretat, el que de veres importa no és només fer-les, sinó poder restaurar-les. En aquest article simularem un desastre davant el qual el [*](RAID) no ens pot ajudar, restaurarem una base de dades i un fitxer esborrat fa dies, farem una prova de restauració completa per mesurar l'[*](RTO) real i aplicarem una política de retenció al repositori.

Comprova abans de començar que les variables de Borg estan definides a la sessió. Si no és així, carrega-les amb `source /root/.config/borg/env`:

```bash
echo "$BORG_REPO"
borg list
```

## Simular un desastre

Comprova que el RAID 5 està en perfecte estat amb `cat /proc/mdstat` i, tot seguit, esborra la base de dades `employees`:

```bash
su --login postgres --command "psql --command 'DROP DATABASE employees;'"
su --login postgres --command "psql --list"
```

Si ara tornam a executar `cat /proc/mdstat`, veurem que el RAID continua en perfecte estat (`[UUUU]`), però les dades ja no hi són, car el `DROP DATABASE` s'ha escrit als quatre discos de la matriu alhora. Aquest és el cas en què el RAID no ens pot ajudar.

## Restaurar la base de dades

El darrer bolcat d'`employees` és al disc de còpies, a `/mnt/backups/postgresql/employees.dump`. La via més ràpida seria restaurar-lo amb `pg_restore` però, si l'error s'hagués produït abans, per exemple un `UPDATE` sense `WHERE` que ningú no detecta fins a l'endemà, la còpia de la nit hauria sobreescrit el bolcat bo amb un de les dades errònies. Borg, en canvi, guarda els bolcats de totes les còpies anteriors. Per això, en aquest exemple, restaurarem des de Borg.

`borg extract --stdout` envia el contingut d'un fitxer de l'arxiu a la sortida estàndard, de forma que podem passar-lo directament a `pg_restore` sense desar-lo al disc. Amb `--create`, `pg_restore` es connecta a la base de dades `postgres`, crea la base de dades `employees` i hi restaura el bolcat. Amb `time` mesurarem quant tarda, perquè és una part de l'[*](RTO):

```bash
LAST=$(borg list --short --last 1)
time borg extract --stdout ::"$LAST" \
  mnt/backups/postgresql/employees.dump \
  | su --login postgres --command "pg_restore --create --dbname=postgres"
```

Per comprovar que les dades restaurades són les mateixes que hi havia en el moment de la còpia, calculam les sumes de verificació de la base de dades restaurada i les comparam amb les que vàrem desar dins el mateix arxiu:

```bash
su --login postgres --command "psql -d employees --no-align --tuples-only" \
  < /root/employees-checksum.sql > /tmp/restored-checksum.txt
borg extract --stdout ::"$LAST" \
  mnt/backups/postgresql/employees.checksum \
  | diff - /tmp/restored-checksum.txt && echo "Identical data"
```

`diff -` llegeix el primer fitxer de l'entrada estàndard, que és on `borg extract --stdout` ha escrit les sumes desades. Els camins dins de l'arxiu no comencen per `/`, car Borg els desa en relatiu.

Mira ara el sou vigent dels empleats del 10001 al 10020, els dos grups als quals vàrem apujar el sou a l'article anterior:

```bash
su --login postgres --command "psql -d employees" << 'EOF'
  SELECT employee_id, amount, from_date
    FROM employees.salary
   WHERE employee_id BETWEEN 10001 AND 10020
     AND to_date = '9999-01-01'
ORDER BY employee_id;
EOF
```

Els empleats del 10001 al 10010 tenen a `from_date` la data en què els vàrem apujar el sou. Els del 10011 al 10020, en canvi, hi tenen una data antiga. Els empleats que no surten a la llista ja no són a l'empresa.

> S'han recuperat les dades de l'instant de la còpia. Els sous que vàrem apujar a l'experiment de l'article anterior, als empleats del 10011 al 10020, s'han perdut: ho vàrem fer després de la segona còpia i no n'hem tornat a fer cap altra d'`employees`. És l'[*](RPO) que vàrem veure a la [introducció]({{< relref "/posts/sysadmin/backup/introduction/" >}}): tot el que canvia entre la darrera còpia i el desastre no es pot recuperar.

## Recuperar un fitxer d'una còpia antiga

Recuperarem `doc3.txt`, que vàrem esborrar abans de la segona còpia i que, per tant, només és al primer arxiu.

`borg extract` escriu al directori actual, amb els camins relatius que hi ha dins l'arxiu. Per això sempre extraurem a un directori temporal i copiarem a mà el que necessitem. **Si extreus des de `/`, sobreescrius els fitxers del sistema.**

```bash
mkdir -p /tmp/restore
cd /tmp/restore

FIRST=$(borg list --short --first 1)
borg extract ::"$FIRST" srv/project/doc3.txt

cat srv/project/doc3.txt
cp -a srv/project/doc3.txt /srv/project/

cd /
rm -rf /tmp/restore
```

L'opció `-a` de `cp` conserva el propietari, els permisos i les dates del fitxer original.

## Prova de restauració completa

Una còpia que no es prova no sabem si ens resoldrà el problema. Aquesta prova s'ha de fer periòdicament, idealment cada pic que se'n faci una. Una prova d'aquestes característiques inclou:

1. Restaurar el darrer arxiu sencer en un lloc separat.
2. Comprovar que les dades són correctes.
3. Mesurar quant es tarda.

En un entorn real, la prova es faria en una altra màquina, un entorn de proves. Aquí la farem al mateix servidor, però restaurant en un directori temporal `/var/tmp/restore-test` i amb un altre nom de base de dades `employees_test`.

La prova compararà els documents restaurats amb els que hi ha ara a `/srv/project`. Per això, primer feim una còpia nova, amb els mateixos passos de sempre:

```bash
# Bolcam la base de dades
su --login postgres \
   --command "pg_dump --format=custom --compress=0 employees" \
   > /mnt/backups/postgresql/employees.dump

# Calculam els checksums
su --login postgres \
   --command "psql -d employees --no-align --tuples-only" \
   < /root/employees-checksum.sql \
   > /mnt/backups/postgresql/employees.checksum

# Cream un nou arxiu al repositori de Borg
borg create --stats --compression zstd,3 \
  ::'{hostname}-{now:%Y-%m-%dT%H:%M:%S}' \
  /etc /srv /mnt/backups/postgresql
```

I ara, provam el procés de restauració:

```bash
rm -rf /var/tmp/restore-test
mkdir /var/tmp/restore-test
cd /var/tmp/restore-test

LAST=$(borg list --short --last 1)
time borg extract ::"$LAST"
diff -r srv/project /srv/project && echo "Identical documents"

su --login postgres --command "dropdb --if-exists employees_test"
su --login postgres --command "createdb employees_test"
time su --login postgres \
        --command "pg_restore --dbname=employees_test" \
        < mnt/backups/postgresql/employees.dump
su --login postgres \
   --command "psql -d employees_test --no-align --tuples-only" \
   < /root/employees-checksum.sql \
   | diff mnt/backups/postgresql/employees.checksum - \
   && echo "Identical database"
su --login postgres --command "dropdb employees_test"

cd /
rm -rf /var/tmp/restore-test
time borg check --verify-data
```

* Restauram el directori a `/var/tmp`, que és al disc: a Debian 13, `/tmp` és a la memòria RAM, i l'arxiu complet, amb el bolcat d'`employees`, ocupa més de 150 MB. Si tenim prou RAM assignada a la VM, podem usar `/tmp`.

* Restauram la base de dades amb el nom (`employees_test`) per no tocar la de producció. Les taules són a l'esquema `employees` dins la base de dades `employees_test` i, per això, la mateixa consulta de verificació hi funciona.

* En acabar, esborram la restauració, car conté una còpia de `/etc/shadow` i de les bases de dades.

* `borg check --verify-data` llegeix i desxifra totes les dades del repositori per comprovar que no hi ha cap tros corromput.

Anota el resultat de cada prova en un registre com aquest. La suma dels temps és una estimació de l'RTO real:

| Data | Arxiu | Temps d'extracció | Temps de comprovació | Resultat | Qui l'ha feta |
|:----:|:-----:|:----------------: |:-------------------: |:-------: |:------------: |
| ...  | ...   | ...               | ...                  | ...      | ...           |

> Fer aquesta prova cada setmana a mà és fàcil d'oblidar. A l'exercici final de l'article sobre [automatització]({{< relref "/posts/sysadmin/backup/automation/" >}}) la programarem perquè s'executi tota sola.

## Retenció i manteniment

Cada còpia diària afegeix un arxiu al repositori. Aplicarem la política padrí-pare-fill que vàrem veure a [la introducció]({{< relref "/posts/sysadmin/backup/introduction/" >}}): 7 còpies diàries, 4 de setmanals i 6 de mensuals. Abans d'aplicar-la, comprova què faria amb `--dry-run`:

```bash
borg prune --dry-run --list \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 6
```

Amb tres arxius fets el mateix dia, la sortida serà semblant a aquesta:

```text
Keeping archive (rule: daily #1):          debian-raid-2026-12-08T11:42:10 ...
Would prune:                               debian-raid-2026-12-08T10:15:37 ...
Keeping archive (rule: daily[oldest] #2):  debian-raid-2026-12-08T10:02:51 ...
```

Com que tots els arxius són del mateix dia, la regla diària només en conserva el darrer (`daily #1`). Quan una regla no es pot complir perquè encara no hi ha prou arxius (aquí, en falten de 6 dies diferents), Borg també conserva el més antic i el marca amb `daily[oldest]`. Així, aquest arxiu pot continuar envellint fins que un de més nou el substitueixi. Si et sembla correcte, aplica la política, allibera l'espai i comprova el repositori:

```bash
borg prune --list --keep-daily 7 --keep-weekly 4 --keep-monthly 6
borg compact
borg check
borg list
```

Les comandes `prune` i `delete` esborren els arxius, però l'espai que ocupaven als segments no s'allibera fins que s'executa `borg compact`. Ara també s'ha alliberat l'espai dels arxius de l'experiment de l'article anterior.

Ja tenim les dades originals al RAID 5 i una còpia al RAID 1, en suports diferents. A l'[article següent]({{< relref "/posts/sysadmin/backup/remote/" >}}) completarem l'estratègia 3-2-1 amb una tercera còpia fora del servidor.
