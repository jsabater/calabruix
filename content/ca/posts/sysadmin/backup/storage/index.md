---
title: "Un RAID 1 per a les còpies"
date: 2026-12-08
lastmod: 2026-12-08
description: "Connexió en calent de dos discos a VirtualBox, creació d'un RAID 1 dedicat a les còpies de seguretat, un sistema de fitxers ext4 adaptat a un repositori de Borg, muntatge persistent i instal·lació de BorgBackup a Debian 13 Trixie"
summary: "Un RAID 1 dedicat a les còpies, amb un ext4 adaptat a un repositori de Borg, i instal·lació de BorgBackup"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "raid", "mdadm", "ext4", "borg", "virtualbox"]
series: ["Backups"]
series_order: 2
weight: 20
slug: raid-1-copies
---

En aquest article posarem en pràctica els conceptes de còpies de seguretat apresos a l'[article anterior]({{< relref "/posts/sysadmin/backup/introduction/" >}}) fent ús del servidor `debian-raid` de la sèrie [RAID amb Debian]({{< relref "/posts/sysadmin/raid/" >}}).

Protegirem les dades següents:

* Una base de dades de PostgreSQL, `employees`, que carregarem a l'article de [còpies deduplicades amb Borg]({{< relref "/posts/sysadmin/backup/borg/" >}}).
* La configuració del sistema, a `/etc`.
* Un directori de documents, `/srv/project`.

Les còpies no poden guardar-se als mateixos discos que les dades originals. En aquest article afegirem dos discos nous al servidor, els combinarem en un [*](RAID) 1 dedicat a les còpies (`md3`), el formatarem amb un sistema de fitxers adaptat a l'ús que en farem i instal·larem Borg Backup. Les còpies són tan importants com les dades: amb un RAID 1, el disc de còpies tolera la fallada d'un dels dos discos.

> Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió i de `~#` quan s'executa a la màquina virtual.

Totes les comandes de la màquina virtual s'executen com a `root` des de la sessió SSH, igual que a la sèrie RAID.

> Al llarg de la sèrie desarem valors en variables de l'intèrpret (`DISK_A`, `T`, `BORG_REPO`...). Aquestes variables **es perden si tanques la sessió, si n'obres una altra o si reinicies la màquina virtual**. Si et passa, torna a executar les línies que les defineixen abans de continuar.

## Connectar els discos

Connectarem els discos en calent, **amb la màquina virtual en marxa**, com vàrem fer amb els discos del RAID 5. Ho farem amb `VBoxManage`, igual que a l'article de [recuperació del RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}).

Al terminal de l'amfitrió, defineix les variables `VM`, `CTL` i `DIR`. Els valors per defecte eren els següents, que poden variar segons la teva instal·lació:

```bash
VM="debian-raid"
CTL="SATA"
DIR="$HOME/VirtualBox VMs/debian-raid"
```

> Si el teu controlador només té 8 ports, abans de connectar els discos atura la màquina virtual, amplia'l a 10 amb `VBoxManage storagectl "$VM" --name "$CTL" --portcount 10` i torna-la a arrencar. El nombre de ports no es pot canviar amb la màquina virtual en marxa.

Crea dos discos de 4 GB (la mida s'indica en MB) i connecta'ls als ports SATA 6 i 7, dos dels quatre que vàrem deixar lliures en [configurar el controlador]({{< relref "/posts/sysadmin/raid/installation/" >}}). El port 8 el farem servir més endavant per a un disc extern:

```bash
VBoxManage createmedium disk --filename "$DIR/debian-raid-6.vdi" --size 4096 --format VDI
VBoxManage createmedium disk --filename "$DIR/debian-raid-7.vdi" --size 4096 --format VDI
VBoxManage storageattach "$VM" --storagectl "$CTL" --port 6 --device 0 --type hdd --medium "$DIR/debian-raid-6.vdi"
VBoxManage storageattach "$VM" --storagectl "$CTL" --port 7 --device 0 --type hdd --medium "$DIR/debian-raid-7.vdi"
VBoxManage showvminfo "$VM" --machinereadable | grep '^"SATA-'
```

A la sortida de `showvminfo`, els ports `SATA-6-0` i `SATA-7-0` han de mostrar els fitxers VDI nous.

## Identificar els discos

A la màquina virtual, identifica els discos nous pel port, tal com vàrem fer a l'[article de recuperació del RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}). El `SATA Port 6` és `ata-7` i el `SATA Port 7` és `ata-8`:

```bash
ls -l /dev/disk/by-path/ | grep -v part
DISK_A=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-7) || echo "ERROR: SATA Port 6 disk not found"
DISK_B=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-8) || echo "ERROR: SATA Port 7 disk not found"
echo "DISK_A=$DISK_A DISK_B=$DISK_B"
lsblk -o NAME,HCTL,SERIAL,SIZE,TYPE,MOUNTPOINTS "$DISK_A" "$DISK_B"
wipefs "$DISK_A" "$DISK_B"
```

Si veus algun dels dos missatges d'error, no continuïs fins que `DISK_A` i `DISK_B` contenguin un nom de la forma `/dev/sdX`. Els discos nous han de ser de 4 GB i no han de tenir particions, i `wipefs` no ha de mostrar cap signatura.

> `wipefs` cerca signatures al principi i al final de cada disc, com les marques que deixen les taules de particions, els sistemes de fitxers i les metadades de RAID. Sense l'opció `-a` només les llista i no modifica res. Un disc nou no en té cap. Si en surt alguna, per exemple `linux_raid_member` o `ext4`, `DISK_A` o `DISK_B` apunten a un disc que ja s'usa, o a un disc d'un intent anterior d'aquest exercici. Si continuàssim, `mdadm --create` també ens avisaria i ens demanaria confirmació, però és fàcil respondre que sí sense llegir l'avís. Per això ho comprovam abans.

> Les variables `DISK_A` i `DISK_B` s'usen fins a la creació del RAID 1. Si obres un terminal nou o reinicies, les hauràs de tornar a definir.

## Crear el RAID 1

Igual que amb el RAID 5, usarem els discos sencers, sense particions. Amb l'opció `--name` posarem un nom a la matriu, `backups`, que `mdadm` desa a les metadades de cada disc:

```bash
mdadm --create /dev/md3 --level=1 --raid-devices=2 --metadata=1.2 \
  --name=backups "$DISK_A" "$DISK_B"
cat /proc/mdstat
```

`mdadm` avisa que la matriu té les metadades al principi i que potser no és adequada com a dispositiu d'arrencada. No és el nostre cas, i pots respondre `y`. No cal esperar que acabi la sincronització inicial per continuar.

`mdadm` afegeix al nom el del servidor, `debian-raid`. Com que el nom és a les metadades de cada disc, el podem veure sense muntar res, fins i tot amb un sol disc connectat a un altre equip:

```bash
mdadm --detail /dev/md3 | grep Name
lsblk -o NAME,SIZE,TYPE,LABEL "$DISK_A" "$DISK_B"
```

`lsblk` mostra el nom `debian-raid:backups` com a etiqueta (`LABEL`) dels dos discos.

Tot seguit, registra la matriu a `/etc/mdadm/mdadm.conf` i actualitza la imatge `initramfs`, com vàrem fer a l'[article de configuració del RAID 5]({{< relref "/posts/sysadmin/raid/raid5/" >}}):

```bash
mdadm --detail --scan | grep md3 >> /etc/mdadm/mdadm.conf
update-initramfs -u -k all
```

Comprova la sortida de `mdadm --detail --scan` abans d'aplicar-hi el filtre: la línia nova ha de començar per `ARRAY /dev/md3` i ha d'incloure `name=debian-raid:backups`, de manera que el fitxer ja indica quina matriu és la de les còpies. Amb `-k all`, `update-initramfs` actualitza la imatge de tots els nuclis instal·lats, i no només la del més recent.

## Sistema de fitxers

Un repositori de Borg 1.4 guarda les dades en **segments**, dins dels directoris `data/0`, `data/1`, etc. Cada segment pot arribar a uns 500 MiB, però Borg en tanca un cada vegada que acaba una operació. Per això, en aquesta sèrie, on cada còpia afegeix pocs MB, veurem molts segments petits; en un servidor amb còpies grans, els segments són pocs i grans. A més dels segments, hi ha pocs fitxers petits (`config`, `index.N`, `hints.N`...). Això ens permet ajustar el format d'`ext4`:

* **`-T largefile`:** Per defecte, `ext4` reserva un inode per cada 16 KiB d'espai. En un disc de 4 GB són uns 262.144 inodes, que no usarem mai. Amb `largefile` se'n reserva un per cada MiB (uns 4.096 inodes), i les taules d'inodes ocupen molt manco.

* **`-O bigalloc -C 64K`:** La mida de bloc d'`ext4` no pot superar la mida de pàgina de memòria, que és de 4 KiB a `x86_64`. Es pot crear un `ext4` amb `-b 8192`, però el nucli es nega a muntar-lo (`bad block size 8192`). Fixa't en la diferència amb [*](XFS), que des del nucli 6.12 sí que admet blocs més grans que la pàgina, com vàrem veure a l'[article de RAID 5]({{< relref "/posts/sysadmin/raid/raid5/" >}}). La característica `bigalloc` agrupa els blocs de 4 KiB en clústers de 64 KiB, que passen a ser la unitat d'assignació. Amb fitxers grans, això redueix la fragmentació i la mida dels mapes de bits. El preu és que cada fitxer ocupa com a mínim 64 KiB, cosa que aquí no té importància.

* **`-m 0`:** Per defecte, `ext4` reserva un 5% de l'espai per a `root`. Té sentit al sistema de fitxers arrel, però no en un disc que només conté còpies.

* **`-L backups`:** Una etiqueta per reconèixer el sistema de fitxers.

No cal indicar els paràmetres d'alineació `stride` ni `stripe_width`, perquè un RAID 1 no reparteix les dades en bandes com el RAID 5:

```bash
mkfs.ext4 -T largefile -O bigalloc -C 64K -m 0 -L backups /dev/md3
dumpe2fs -h /dev/md3 2>/dev/null \
  | grep -E '^(Inode count|Block size|Cluster size|Reserved block count):'
```

`dumpe2fs` ha de mostrar blocs de 4096 bytes, clústers de 65536 bytes, uns pocs milers d'inodes i cap bloc reservat.

## Muntatge persistent

De manera anàloga al que vàrem fer amb el RAID 5 a `/mnt/data`, muntarem el disc de còpies a `/mnt/backups`:

```bash
mkdir -p /mnt/backups
UUID_MD3=$(blkid -s UUID -o value /dev/md3)
echo "UUID=$UUID_MD3  /mnt/backups  ext4  defaults,noatime,nofail,x-systemd.device-timeout=10s  0  2" >> /etc/fstab
systemctl daemon-reload
mount /mnt/backups
findmnt /mnt/backups
df -h /mnt/backups
df -i /mnt/backups
```

* `nofail` i `x-systemd.device-timeout=10s`: si el disc de còpies no hi és, el sistema ha d'arrencar igualment, i no s'ha d'esperar 90 segons. Ja ho vàrem veure amb la partició EFI a l'[article de recuperació del RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}).

* `noatime`: no actualitza la data d'accés de cada fitxer que es llegeix, perquè en un disc de còpies no ens aporta res.

`df -i` mostra el nombre d'inodes del sistema de fitxers, que ha de coincidir amb el que hem vist amb `dumpe2fs`.

## Instal·lar Borg

Debian 13 inclou Borg 1.4 (paquet `borgbackup`) i també una versió beta de Borg 2 (paquet `borgbackup2`). Borg 2 aporta millores interessants, com guardar repositoris per SFTP, [*](S3) o `rclone` sense instal·lar Borg al servidor, recuperar arxius esborrats i etiquetar-los, però encara és una versió de proves, no és compatible amb els repositoris de Borg 1.x i en canvia moltes ordres.

Per a un sistema en producció, usarem sempre les versions estables del programari:

```bash
apt install borgbackup
borg --version
```

El servidor ja està preparat per rebre còpies de seguretat. A l'[article següent]({{< relref "/posts/sysadmin/backup/tar/" >}}) en farem les primeres amb `tar`.
