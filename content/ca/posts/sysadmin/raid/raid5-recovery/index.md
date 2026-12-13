---
title: "Fallada i recuperació del RAID 5"
date: 2026-12-04
lastmod: 2026-12-13
description: "Simulació de l'avaria d'un disc de dades en RAID 5 amb PostgreSQL en marxa: càrrega de dades de prova, verificació de la integritat en mode degradat, substitució del disc, reconstrucció i verificació de la paritat"
summary: "Simulació de l'avaria d'un disc del RAID 5 amb PostgreSQL en marxa i verificació de les dades"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "xfs", "postgresql", "virtualbox"]
series: ["RAID"]
series_order: 6
weight: 60
slug: recuperacio-raid-5
---

En aquest article provocarem una fallada en un dels discos de dades de PostgreSQL i verificarem que no es perd cap registre de la base de dades. En un [*](RAID) 5 degradat les dades del disc perdut no són a cap altre disc: el nucli les ha de reconstruir a partir de la paritat cada vegada que s'hi accedeix.

Per això ens assegurarem que les lectures que facem en mode degradat arribin realment als discos i no es serveixin des de cap memòria cau.

> Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió i de `~#` quan s'executa a la màquina virtual.

El procediment de substitució del disc és el mateix que vàrem seguir amb el RAID 1. Torna a definir les variables `VM`, `CTL` i `DIR` al terminal de l'amfitrió si l'has tancat. Els valors per defecte eren els següents, que poden variar segons la teva instal·lació:

```bash
VM="debian-raid"
CTL="SATA"
DIR="$HOME/VirtualBox VMs/debian-raid"
```

## Comprovacions prèvies

Comprova que la matriu `md2` mostra **`[UUUU]`** i que no hi ha cap sincronització en curs. Just després de crear un RAID 5, `mdadm` en construeix la paritat (`recovery`) i s'ha d'esperar que acabi:

```bash
cat /proc/mdstat
mdadm --wait /dev/md2
mdadm --detail /dev/md2
```

## Carregar dades de prova

Com a dades de prova usarem [Chinook](https://github.com/lerocha/chinook-database)[^1], una base de dades de mostra que modela una botiga de música digital: artistes, àlbums, cançons, clients, factures i llistes de reproducció.

[^1]: Chinook és obra de Luis Rocha i es distribueix amb la llicència MIT.

En primer lloc, descarrega l'script i revisa'l:

```bash
curl -fsSL -o /tmp/Chinook_PostgreSql.sql \
  https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_PostgreSql.sql
head -n 30 /tmp/Chinook_PostgreSql.sql
```

Abans d'executar un script SQL descarregat d'Internet amb l'usuari administrador de PostgreSQL, s'ha de revisar què fa. Aquest, per exemple, esborra la base de dades `chinook` si existeix (`DROP DATABASE IF EXISTS chinook;`), la torna a crear, s'hi connecta (`\c chinook`) i després crea les taules i hi insereix les dades.

Després, carrega l'script:

```bash
su --login postgres --command \
  "psql --quiet --set ON_ERROR_STOP=1" < /tmp/Chinook_PostgreSql.sql
```

La redirecció `<` l'executa l'intèrpret de `root`, que és qui obre el fitxer i el passa a `psql` per l'entrada estàndard. Així, l'usuari `postgres` no necessita permisos sobre el fitxer. L'opció `ON_ERROR_STOP=1` atura la càrrega al primer error, en comptes de continuar i deixar la base de dades a mitges. El primer pic veuràs l'avís `NOTICE: database "chinook" does not exist, skipping`, que és normal.

Revisa el resultat la càrrega:

```bash
su --login postgres --command "psql -d chinook -c '\dt'"
su --login postgres \
   --command "psql -d chinook -c 'SELECT count(*) FROM track'"
```

Hi ha d'haver 11 taules, i la taula `track` ha de tenir 3.503 cançons.

Finalment, calcula una suma de verificació de totes les taules. Comença per desar la següent consulta en un fitxer `/root/chinook-checksum.sql`, ja que la reutilitzarem diverses vegades al llarg de l'article:

```sql
   SELECT 'album', count(*),
          md5(string_agg(t::text, '|' ORDER BY album_id))
     FROM album t
UNION ALL
   SELECT 'artist', count(*),
          md5(string_agg(t::text, '|' ORDER BY artist_id))
     FROM artist t
UNION ALL
   SELECT 'customer', count(*),
          md5(string_agg(t::text, '|' ORDER BY customer_id))
     FROM customer t
UNION ALL
   SELECT 'employee', count(*),
          md5(string_agg(t::text, '|' ORDER BY employee_id))
     FROM employee t
UNION ALL
   SELECT 'genre', count(*),
          md5(string_agg(t::text, '|' ORDER BY genre_id))
     FROM genre t
UNION ALL
   SELECT 'invoice', count(*),
          md5(string_agg(t::text, '|' ORDER BY invoice_id))
     FROM invoice t
UNION ALL
   SELECT 'invoice_line', count(*),
          md5(string_agg(t::text, '|' ORDER BY invoice_line_id))
     FROM invoice_line t
UNION ALL
   SELECT 'media_type', count(*),
          md5(string_agg(t::text, '|' ORDER BY media_type_id))
     FROM media_type t
UNION ALL
   SELECT 'playlist', count(*),
          md5(string_agg(t::text, '|' ORDER BY playlist_id))
     FROM playlist t
UNION ALL
   SELECT 'playlist_track', count(*),
          md5(string_agg(t::text, '|' ORDER BY playlist_id, track_id))
     FROM playlist_track t
UNION ALL
   SELECT 'track', count(*),
          md5(string_agg(t::text, '|' ORDER BY track_id))
     FROM track t
ORDER BY 1;
```

I continua executant-la:

```bash
su --login postgres --command "psql -d chinook --no-align --tuples-only" \
  < /root/chinook-checksum.sql | tee /root/checksum-before.txt
```

Per a cada taula, la consulta compta les files i calcula el resum MD5 de totes elles. `t::text` converteix cada fila sencera en text, `string_agg` les concatena separades per `|` i `ORDER BY` les ordena per la clau primària, perquè el resultat no depengui de l'ordre físic de les files al disc. Si una sola dada canviàs, el resum de la taula seria completament diferent.

Finalment, `ORDER BY 1` ordena el resultat pel nom de la taula: sense aquesta clàusula, PostgreSQL pot calcular les taules en paral·lel i retornar-les en qualsevol ordre, i en comparar dues sumes amb `diff` veuríem diferències encara que les dades fossin idèntiques.

## Identifica el disc avariat

Identifica el disc connectat al `SATA Port 4` (`ata-5`) de la mateixa forma que vàrem fer a l'[article anterior]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}) i comprova que és membre de `md2`:

```bash
ls -l /dev/disk/by-path/ | grep -v part
lsblk -d -o NAME,HCTL,SERIAL,SIZE
FAULTY=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-5) \
  || echo "ERROR: SATA Port 4 disk not found"
echo "FAULTY=$FAULTY"
mdadm --detail /dev/md2
```

A la taula final de `mdadm --detail`, anota la posició (`RaidDevice`) que ocupa el disc avariat: et permetrà saber quin caràcter de `[UUUU]` canviarà.

## Simular la fallada

```bash
mdadm --manage /dev/md2 --fail "$FAULTY" --remove "$FAULTY"
cat /proc/mdstat
```

Al terminal de `dmesg` veuràs missatges semblants a aquests:

```log
md/raid:md2: Disk failure on sde, disabling device.
md/raid:md2: Operation continuing on 3 devices.
```

Verifica que `md2` mostra estat degradat, amb 3 de 4 discos actius. Com que vàrem crear la matriu amb els discos en l'ordre dels ports, el del `SATA Port 4` ocupa la posició 2 i veuràs **`[UU_U]`**.

## Comprovar PostgreSQL

Si ara consultàssim la taula directament, és probable que PostgreSQL ens retornàs les dades des de la seva memòria (`shared_buffers`) o des de la memòria cau de pàgines del nucli, sense llegir res dels discos. Per obligar el sistema a llegir de la matriu degradada, aturam PostgreSQL (que buida `shared_buffers`), buidam la memòria cau del nucli i el tornam a arrencar:

```bash
systemctl stop postgresql
sync
echo 3 > /proc/sys/vm/drop_caches
systemctl start postgresql
systemctl status postgresql@17-main --no-pager
pg_isready
```

Torna a calcular la suma de verificació i compara-la amb l'original:

```bash
su --login postgres --command "psql -d chinook --no-align --tuples-only" \
  < /root/chinook-checksum.sql | tee /root/checksum-degraded.txt
diff /root/checksum-before.txt /root/checksum-degraded.txt \
  && echo "Identical data"
```

Ara escriu dades noves en mode degradat i calcula la suma de referència que farem servir després de la reconstrucció. Les claus primàries de Chinook no tenen seqüència associada, per això indicam els identificadors de manera explícita (el darrer artista és el 275):

```bash
su --login postgres --command "psql -d chinook" << 'EOF'
INSERT INTO artist (artist_id, name)
     VALUES (276, 'Maria del Mar Bonet'), (277, 'Antònia Font');
EOF
su --login postgres --command "psql -d chinook --no-align --tuples-only" \
  < /root/chinook-checksum.sql | tee /root/checksum-reference.txt
diff /root/checksum-before.txt /root/checksum-reference.txt
```

Aquest darrer `diff` ha de mostrar que només ha canviat la línia de la taula `artist`.

## Substitueix el disc avariat

Segueix els mateixos passos que vàrem seguir [amb el RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}), des d'avisar el nucli fins a identificar el disc nou, ara amb el `SATA Port 4` i un disc de 5 GB:

1. **Avisa el nucli** (al sistema convidat):
   ```bash
   echo 1 > "/sys/block/$(basename "$FAULTY")/device/delete"
   lsblk
   ```

2. **Retira el disc virtual** (a l'amfitrió) i espera que el sistema convidat registri la desconnexió:
   ```bash
   VBoxManage storageattach "$VM" --storagectl "$CTL" --port 4 --device 0 --medium none
   ```

3. **Esborra el disc:** Un cop desconnectat, elimina el disc avariat del registre de VirtualBox i esborra'n el fitxer:
   ```bash
   VBoxManage closemedium disk "$DIR/debian-raid-4.vdi" --delete
   VBoxManage list hdds | grep Location
   ```

   > Si hi ha una instantània que depèn d'aquest disc, `closemedium` fallarà. En aquest cas, l'esborrarem a la verificació final, quan haguem comprovat que tot funciona i haguem eliminat la instantània.

4. **Crea i connecta el disc nou** (a l'amfitrió):
   ```bash
   VBoxManage createmedium disk --filename "$DIR/debian-raid-4-new.vdi" --size 5120 --format VDI
   VBoxManage storageattach "$VM" --storagectl "$CTL" --port 4 --device 0 --type hdd --medium "$DIR/debian-raid-4-new.vdi"
   ```

5. **Identifica el disc nou** (al sistema convidat). Ha de tenir 5 GB, cap partició i cap superbloc MD:
   ```bash
   NEW=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-5) \
     || echo "ERROR: SATA Port 4 disk not found"
   echo "NEW=$NEW"
   lsblk -o NAME,HCTL,SERIAL,SIZE,TYPE,MOUNTPOINTS "$NEW"
   mdadm --examine "$NEW"
   ```

## Reincorporació del disc

Com que els discos del RAID 5 s'usen sencers, sense particions, no cal clonar cap taula de particions. Afegeix el disc nou a la matriu:

```bash
mdadm --manage /dev/md2 --add "$NEW"
watch -n 1 'cat /proc/mdstat'
```

Prem `Ctrl+C` un cop completada la barra de `recovery`.

Mentre dura la reconstrucció, pots comprovar des d'un altre terminal que PostgreSQL continua responent consultes. La velocitat de reconstrucció està limitada pels valors de `/proc/sys/dev/raid/speed_limit_min` i `/proc/sys/dev/raid/speed_limit_max` (en KB/s), que permeten prioritzar la reconstrucció o el servei.

> Si la matriu té activat el *write-intent bitmap* (vegeu l'[artcile de creació del RAID 5 i formateig amb XFS]({{< relref "/posts/sysadmin/raid/raid5/" >}})) i hi tornam a afegir el mateix disc que s'havia retirat, `mdadm` només resincronitza els blocs modificats mentre ha estat fora de la matriu. Amb un disc nou, la reconstrucció sempre és completa.

## Verificació final

1. **Estat de la matriu:** `cat /proc/mdstat` mostra **`[UUUU]`** a `md2`, i `mdadm --detail /dev/md2` mostra l'estat `clean`.

2. **Integritat de les dades:** Torna a buidar les memòries cau i compara la suma de verificació amb la de referència:
   ```bash
   systemctl stop postgresql
   sync
   echo 3 > /proc/sys/vm/drop_caches
   systemctl start postgresql
   systemctl status postgresql@17-main --no-pager
   pg_isready
   su --login postgres --command \
     "psql -d chinook --no-align --tuples-only" \
     < /root/chinook-checksum.sql \
     | tee /root/checksum-final.txt
   diff /root/checksum-reference.txt /root/checksum-final.txt \
     && echo "Identical data"
   ```

3. **Verificació de la paritat (*scrubbing*):** Demana al nucli que llegeixi tota la matriu i comprovi que la paritat és coherent amb les dades:
   ```bash
   echo check > /sys/block/md2/md/sync_action
   watch -n 1 cat /proc/mdstat
   cat /sys/block/md2/md/mismatch_cnt
   ```
   Quan acabi la verificació (`check`), `mismatch_cnt` ha de valer `0`. Debian programa aquesta verificació periòdicament per a totes les matrius. Pots comprovar com està programada amb `systemctl list-timers | grep -i mdcheck` o, si no apareix cap temporitzador, al fitxer `/etc/cron.d/mdadm`.

4. **Reinici:** Reinicia la màquina virtual per comprovar que arrenca correctament. Comprova també que el disc nou ha quedat marcat com a *hot-pluggable*:
   ```bash
   VBoxManage showvminfo "$VM" --machinereadable \
     | grep -E '^"SATA-(hot-pluggable-)?4-0"'
   ```

5. **Neteja:** Si vas fer una instantània abans de [simular la fallada del RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}) i tot funciona correctament, ja la pots eliminar. Atura la VM i, des del terminal de l'amfitrió, consulta'n el nom i elimina-la:
   ```bash
   VBoxManage snapshot "$VM" list
   VBoxManage snapshot "$VM" delete "<nom de la instantània>"
   ```
   Després, esborra els discos retirats al RAID 1 i al RAID 5, si encara són al registre de VirtualBox:
   ```bash
   VBoxManage list hdds | grep Location
   VBoxManage closemedium disk "$DIR/debian-raid-1.vdi" --delete
   VBoxManage closemedium disk "$DIR/debian-raid-4.vdi" --delete
   ```
   Si `closemedium` indica que un disc encara té imatges diferencials que en depenen (fitxers de la carpeta `Snapshots`), esborra primer aquestes imatges amb la mateixa comanda.
