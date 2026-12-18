---
title: "RAID 5 amb XFS per a PostgreSQL"
date: 2026-12-04
lastmod: 2026-12-18
description: "Connexió de discos en calent, creació d'un RAID 5 amb mdadm, formateig amb XFS i blocs de 8 KB, muntatge persistent i trasllat del directori de dades de PostgreSQL 17"
summary: "Creació d'un RAID 5 amb discos connectats en calent, formatat amb XFS, per allotjar les dades de PostgreSQL"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "xfs", "postgresql", "virtualbox"]
series: ["RAID"]
series_order: 4
weight: 40
slug: raid5-xfs
---

{{< katex >}}

Com vàrem veure a la [introducció al RAID]({{< relref "/posts/sysadmin/raid/introduction/" >}}), un [*](RAID) 5 reparteix les dades en bandes (*stripes*) entre tots els discos de la matriu i, a cada banda, hi afegeix un bloc de paritat calculat a partir dels blocs de dades. La paritat es distribueix entre tots els discos, de manera que la capacitat útil és la de tots els discos manco un i la matriu tolera l'avaria d'un sol disc.

En aquest article afegirem 4 discos nous de 5 GB en calent per muntar un RAID 5 (`/dev/md2`) amb una capacitat útil de:

$$
(4 - 1) \times 5\ \text{GB} = \mathbf{15\ \text{GB}}
$$

El formatarem amb **[*](XFS)** utilitzant una mida de bloc de **8192 bytes** (alineada amb les pàgines internes de 8 KB de PostgreSQL, segons s'explica al final d'aquest article) i el muntarem a `/mnt/data` per traslladar-hi el directori de dades de **PostgreSQL**.

> Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió i de `~#` quan s'executa a la màquina virtual.

Pots aprofitar el terminal de la màquina virtual per a monitoritzar els missatges del nucli amb la comanda `sudo dmesg --follow` després d'haver iniciat sessió amb el teu usuari nominatiu. La resta de comandes les executarem com a `root` des d'una sessió SSH.

## Connexió dels discos

Anem a connectar quatre nous discos a la màquina virtual, que usarem per configurar un RAID 5 per a les dades del nostre servei PostgreSQL:

1. Amb la màquina virtual encesa, ves a `Storage > Devices > Controller: SATA` i prem la icona `Add hard drive`.

2. Usant el botó `Create`, crea **4 nous discos virtuals (VDI) de 5 GB**, reservats dinàmicament (opció per defecte), desant-los com a `debian-raid-2.vdi` fins a `debian-raid-5.vdi`. Aquests discos quedaran a l'apartat `Not attached` de la finestra `Medium selector`.

3. Per ordre de creació, selecciona cada disc i prem el botó `Choose`. El disc serà afegit al controlador SATA de la VM. Assegura't que estigui connectat al port SATA lliure corresponent (**Port 2** fins a **Port 5**, respectivament) i assegura't que quedi marcat com a `Hot-pluggable`. Usa el botó de baix `Add attachment` per a cada nou disc després del primer.

4. Una vegada afegits tots, prem el botó `OK` i veuràs al terminal de la VM a VirtualBox com es mostren els missatges del nucli anunciant la detecció del nou maquinari.
   ```log
   ata5: SATA link up 3.0 Gbps (SStatus 123 SControl 300)
   ata5.00: ATA-6: VBOX HARDDISK, 1.0, max UDMA/133
   ata5.00: 10485760 sectors, multi 128: LBA48 NCQ (depth 32)
   ata5.00: configured for UDMA/133
   scsi 4:0:0:0: Direct-Access     ATA      VBOX HARDDISK    1.0  PQ: 0 ANSI: 5
   sd 4:0:0:0: Attached scsi generic sg3 type 0
   sd 4:0:0:0: [sdc] 10485760 512-byte logical blocks: (5.37 GB/5.00 GiB)
   sd 4:0:0:0: [sdc] Write Protect is off
   sd 4:0:0:0: [sdc] Mode Sense: 00 3a 00 00
   sd 4:0:0:0: [sdc] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
   sd 4:0:0:0: [sdc] Preferred minimum I/O size 512 bytes
   sd 4:0:0:0: [sdc] Attached SCSI disk
   ```
   Verifica la detecció amb la comanda `lsblk` al terminal SSH:
   ```bash
   ~# lsblk
   NAME    MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
   sda       8:0    0    4G  0 disk
   ├─sda1    8:1    0  487M  0 part  /boot/efi
   ├─sda2    8:2    0  2.8G  0 part
   │ └─md0   9:0    0  2.8G  0 raid1 /
   └─sda3    8:3    0  746M  0 part
     └─md1   9:1    0  745M  0 raid1 [SWAP]
   sdb       8:16   0    4G  0 disk
   ├─sdb1    8:17   0  487M  0 part
   ├─sdb2    8:18   0  2.8G  0 part
   │ └─md0   9:0    0  2.8G  0 raid1 /
   └─sdb3    8:19   0  746M  0 part
     └─md1   9:1    0  745M  0 raid1 [SWAP]
   sdc       8:32   0    5G  0 disk
   sdd       8:48   0    5G  0 disk
   sde       8:64   0    5G  0 disk
   sdf       8:80   0    5G  0 disk
   ```
   Han d'aparèixer els quatre nous discos amb la mida que els hagis assignat. Els noms (`sdc`, `sdd`, `sde`, `sdf`) poden ser uns altres i no han de seguir necessàriament l'ordre dels ports.

   > Si, després d'haver afegit cada disc, prems el botó `OK`, veuràs aparèixer els discos d'un en un en comptes de tots de cop.

## Creació del RAID 5 i formateig amb XFS

Com que el propòsit dels nous discos és únic (emmagatzemar dades de PostgreSQL), no ens cal particionar-los, sinó que podem dedicar cada disc sencer al RAID 5. Abans de començar, visualitza l'estat actual de les matrius (*arrays*) RAID:

```bash
~# cat /proc/mdstat
Personalities : [raid1] [raid0] [raid6] [raid5] [raid4] [raid10]
md0 : active raid1 sdb2[1] sda2[0]
      2926592 blocks super 1.2 [2/2] [UU]

md1 : active raid1 sda3[0] sdb3[1]
      762880 blocks super 1.2 [2/2] [UU]

unused devices: <none>
```

Ara sí, anem a crear el RAID 5 seguint aquests passos:

1. **Crea la matriu RAID 5 (`/dev/md2`):** Com que els noms `sdX` no són persistents i no segueixen necessàriament l'ordre dels ports, identificarem els discos pel port on estan connectats, a través dels enllaços de `/dev/disk/by-path/`. A VirtualBox, el controlador SATA és a l'adreça PCI `0000:00:0d.0` i el sufix `ata-N` indica el port, numerat a partir de 1: els ports 2 al 5 són `ata-3` a `ata-6`.
   ```bash
   ls -l /dev/disk/by-path/ | grep -v part
   mdadm --create /dev/md2 --level=5 --raid-devices=4 --name=data \
     /dev/disk/by-path/pci-0000:00:0d.0-ata-{3,4,5,6}
   cat /proc/mdstat
   ```
   L'intèrpret expandeix `ata-{3,4,5,6}` en els quatre enllaços, en l'ordre dels ports. Així, el disc de cada port ocupa una posició coneguda dins la matriu (`RaidDevice`): el del `SATA Port 2` la posició 0, el del `SATA Port 3` la 1, i així successivament.

   L'opció `--name` posa un nom a la matriu, que `mdadm` desa a les metadades de cada disc precedit del nom del servidor: `debian-raid:data`. Així podem saber a quina matriu pertany un disc sense haver-la de muntar, fins i tot si el connectam a un altre equip. Sense aquesta opció, el nom seria el número del dispositiu, `debian-raid:2`. Comprova'l:
   ```bash
   mdadm --detail /dev/md2 | grep Name
   lsblk -o NAME,SIZE,TYPE,LABEL /dev/disk/by-path/pci-0000:00:0d.0-ata-{3,4,5,6}
   ```
   `lsblk` mostra el nom `debian-raid:data` com a etiqueta (`LABEL`) dels quatre discos.

   Veuràs els missatges de *feedback* del nucli al terminal on tens `dmesg --follow` executant-se. Avalua la conveniència d'activar el *write-intent bitmap* durant la creació de la matriu, o posteriorment a través de la comanda `mdadm --grow --bitmap=internal /dev/md2`.

   > Investiga la comanda `mdadm` si vols aprendre més, p. ex., `man mdadm`.

2. **Formatar el volum en XFS amb mida de bloc de 8192 bytes:**
   ```bash
   mkfs.xfs -b size=8192 -L data_raid5 /dev/md2
   ```
   Verifica el resultat amb `blkid /dev/md2`: hauria de mostrar `LABEL="data_raid5"` i `TYPE="xfs"`.

3. **Persistència de la matriu RAID:** Perquè el sistema reconegui i acobli la matriu RAID 5 de manera consistent a cada arrencada (evitant noms genèrics com `md127`), cal registrar-la a `/etc/mdadm/mdadm.conf` i actualitzar la imatge `initramfs`.
   ```bash
   mdadm --detail --scan | grep md2 >> /etc/mdadm/mdadm.conf
   update-initramfs -u -k all
   ```
   Verifica la sortida de la comanda `mdadm --detail --scan` abans d'aplicar-hi el filtre i redireccionar-ho al fitxer de configuració per assegurar-te del que fas: la línia ha de començar per `ARRAY /dev/md2` i ha d'incloure `name=debian-raid:data`.

   La imatge `initramfs` conté una còpia de `/etc/mdadm/mdadm.conf`, i per això s'ha de regenerar cada vegada que es modifica. Per defecte, `update-initramfs -u` només actualitza la imatge del nucli més recent. Amb `-k all` les actualitza totes, de manera que, si has instal·lat el [nucli més modern de *backports*]({{< relref "/posts/sysadmin/raid/configuration/" >}}), el nucli original també coneixerà la matriu nova.

   > Investiga el format del fitxer `/etc/mdadm/mdadm.conf` si vols aprendre més, p. ex., `man mdadm.conf`.

4. **Creació del punt de muntatge i persistència entre reinicis:** Una vegada assegurada la matriu, cream el directori `/mnt/data` i configuram `/etc/fstab` perquè el sistema de fitxers XFS es munti automàticament en iniciar el servidor:
   ```bash
   mkdir -p /mnt/data
   UUID_MD2=$(blkid -s UUID -o value /dev/md2)
   echo "UUID=$UUID_MD2  /mnt/data  xfs  noatime,nofail  0  2" >> /etc/fstab
   ```
   Fer servir l'[*](UUID) evita dependre de la lletra o número de dispositiu, `noatime` redueix escriptures en lectures (beneficiós per a bases de dades), i `nofail` impedeix que el sistema quedi aturat en arrencar si el volum no està disponible.

5. **Activació del punt de muntatge:** Podem activar els canvis sense necessitat de reiniciar mitjançant la comanda `systemctl daemon-reload`, que fa que `systemd` torni a llegir i recarregui la seva configuració en memòria a partir dels canvis als fitxers de configuració, en aquest cas a `/etc/fstab`.
   ```bash
   systemctl daemon-reload
   mount /mnt/data
   ```
   Verifica amb `df -hT /mnt/data` que `/dev/md2` està muntat a `/mnt/data` amb tipus `xfs` i té uns **15 GB** disponibles.

   > Investiga el format del fitxer `/etc/fstab` si vols aprendre més, p. ex., `man fstab`.

L'estructura queda preparada perquè, a la sèrie [Còpies de seguretat amb Debian]({{< relref "/posts/sysadmin/backup/" >}}), s'hi pugui afegir de manera anàloga el punt de muntatge `/mnt/backups`.

## Instal·lar PostgreSQL i moure les dades

Usarem la versió 17 de PostgreSQL, inclosa als repositoris de Debian 13 Trixie. En cas de necessitar una versió més moderna (18 o 19 en el moment d'escriure aquest document), hauríem d'usar [els repositoris oficials de PostgreSQL](https://wiki.postgresql.org/wiki/Apt) (PGDG).

1. **Instal·la PostgreSQL i verifica el seu directori de dades per defecte:**
   ```bash
   apt install postgresql
   su --login postgres --command \
     'psql --no-align --tuples-only --command="SHOW data_directory;"'
   ```
   La comanda `psql` retornarà `/var/lib/postgresql/17/main`.

   > Investiga [l'estructura de dades usada per PostgreSQL](https://www.postgresql.org/docs/current/storage-file-layout.html), p. ex., `tree -L 1 /var/lib/postgresql/17/main` (ves augmentant el nivell).

2. **Atura PostgreSQL i mou el directori complet a `/mnt/data/`:** Movem el directori `postgresql` sencer amb tot el seu contingut, preservant els permisos i el propietari `postgres:postgres`, i actualitzam el directori *home* de l'usuari `postgres` perquè coincideixi amb la nova ubicació de les dades.
   ```bash
   systemctl stop postgresql
   mv /var/lib/postgresql /mnt/data/
   usermod -d /mnt/data/postgresql postgres
   getent passwd postgres | cut -d ':' -f 6
   ```
   Verifica que la comanda `getent` mostra la nova ruta del directori *home* de l'usuari `postgres`.

   > Les eines de Debian per gestionar clústers de PostgreSQL (`pg_createcluster`, `pg_upgradecluster`) continuaran creant els clústers nous a `/var/lib/postgresql`. Si vols que els creïn a `/mnt/data/postgresql`, descomenta i modifica la directiva `data_directory` del fitxer `/etc/postgresql-common/createcluster.conf`.

3. **Actualitzar la ruta `data_directory` a la configuració de PostgreSQL i arrencar el servei:** La configuració de PostgreSQL es troba a dins `/etc/postgresql/17/main/`. Usarem `sed` per a automatitzar el canvi i després arrencarem el servei.
   ```bash
   sed -i "s|^data_directory = .*|data_directory = '/mnt/data/postgresql/17/main'|" \
     /etc/postgresql/17/main/postgresql.conf
   systemctl start postgresql
   ```

   > La comanda `sed` de dalt usa el caràcter `|` com a delimitador alternatiu de l'ordre de substitució perquè el text de reemplaçament conté rutes de directoris amb barres inclinades. Investiga la comanda `sed` si vols aprendre més, p. ex., `man sed`.

4. **Comprova l'estat del servei i la nova ubicació de les dades:**
   ```bash
   systemctl status postgresql@17-main --no-pager
   pg_isready
   su --login postgres --command \
     'psql --no-align --tuples-only --command="SHOW data_directory;"'
   su --login postgres --command "psql -c 'SELECT version();'"
   ```
   Verifica que `pg_isready` retorna `/var/run/postgresql:5432 - accepting connections` i que `SHOW data_directory` confirma `/mnt/data/postgresql/17/main`.

   > El servei `postgresql` només agrupa els clústers de PostgreSQL i apareix com a `active (exited)` encara que el clúster estigui aturat. L'estat real del servidor de bases de dades és el de la instància `postgresql@17-main`.

5. **Fes que el servei depengui del punt de muntatge:** Per assegurar-nos que `systemd` arrenqui el servei de PostgreSQL després de muntar `/mnt/data` i l'aturi abans de desmuntar-lo, afegirem una configuració d'extensió (*drop-in*) a `postgresql@.service`:
   ```bash
   mkdir -p /etc/systemd/system/postgresql@.service.d
   cat << 'EOF' > /etc/systemd/system/postgresql@.service.d/mnt-data.conf
   [Unit]
   RequiresMountsFor=/mnt/data
   EOF
   systemctl daemon-reload
   systemctl restart postgresql
   ```
   La directiva `RequiresMountsFor=` afegeix automàticament les dependències `Requires=` i `After=` sobre la unitat de muntatge corresponent (`mnt-data.mount`). Verifica-ho amb la següent comanda:
   
   ```bash
   systemctl show postgresql@17-main.service -p RequiresMountsFor -p After
   ```

   Fixa't que `RequiresMountsFor` també inclou `/etc/postgresql/17/main` i `/var/lib/postgresql/17/main`. Aquestes rutes venen de la unitat `postgresql@.service` del paquet, que les construeix a partir del nom de la instància (`17-main` es converteix en `17/main`), i no de la configuració de PostgreSQL. La nostra configuració d'extensió no les substitueix, sinó que hi afegeix `/mnt/data`.
   
   Que `/var/lib/postgresql/17/main` ja no existeixi no és cap problema, car `RequiresMountsFor=` no munta les rutes. Per a cada ruta, systemd cerca quins dels seus directoris superiors són punts de muntatge i fa que el servei depengui d'aquests muntatges. Per a `/mnt/data`, és `mnt-data.mount`. Per a les altres dues rutes, que són dins el sistema arrel, és la unitat del sistema arrel, `-.mount`, que sempre és muntada.

## Alineació de sectors i pàgines

En el disseny d'arquitectures d'emmagatzematge d'alt rendiment, un dels factors crítics per evitar l'amplificació d'escriptura (*write amplification*) i reduir la latència és **l'alineació estricta entre totes les capes de la pila d'emmagatzematge**: el maquinari físic, el sistema operatiu, el sistema de fitxers i l'aplicació.

* **Maquinari (disc):** Els discos empresarials moderns, especialment les unitats **[*](NVMe) de gamma *datacenter***, sovint fan feina nativament amb sectors físics de **4 KB** (en comptes dels tradicionals 512 bytes) i internament escriuen en unitats encara més grans.

* **Base de dades (PostgreSQL):** Internament, PostgreSQL gestiona i escriu les seves dades en blocs lògics (pàgines) d'una mida fixa de **8 KB** per defecte.

* **Sistema de fitxers i nucli de Linux:** Si formatam XFS amb blocs de 8 KB (`-b size=8192`) per fer-los coincidir amb la pàgina de PostgreSQL, aconseguim que cada pàgina que escriu el motor de base de dades es correspongui exactament amb un únic bloc del sistema de fitxers, que alhora és un múltiple de la mida de sector del disc.

  Ara bé, a l'arquitectura `x86_64` la mida de pàgina de memòria virtual (`PAGE_SIZE`) és de **4 KB**, i fins fa poc el nucli Linux no permetia muntar sistemes de fitxers amb blocs més grans que una pàgina. XFS admet blocs grans (*Large Block Size*, o LBS) des del nucli 6.12, que és la versió per defecte de Debian 13 Trixie, primer com a funcionalitat experimental i, en versions posteriors, com a funcionalitat estable. L'[article de configuració d'aquesta sèrie]({{< relref "/posts/sysadmin/raid/configuration/#nucli-més-modern" >}}) explica com instal·lar-ne una versió més recent.

* **Matriu RAID 5:** En un RAID 5 hi ha una capa més que s'ha de tenir en compte: la mida del *chunk* (per defecte, 512 KiB) i l'amplada de la banda (*stripe*), que és la mida del *chunk* multiplicada pel nombre de discos de dades (3 en el nostre cas). `mkfs.xfs` detecta aquesta geometria automàticament quan formata un dispositiu MD i hi alinea el sistema de fitxers, de manera que pugui escriure bandes senceres i evitar així la [penalització d'escriptura]({{< relref "/posts/sysadmin/raid/introduction/" >}}) del RAID 5. Ho pots comprovar amb els valors `sunit` i `swidth` de la sortida de `xfs_info /mnt/data`.

> Els discos virtuals d'aquesta pràctica presenten sectors de 512 bytes, com es veu als missatges del nucli de l'apartat on connectam els 4 discos en calent a VirtualBox. Per tant, l'alineació amb el maquinari que hem descrit és només il·lustrativa.
