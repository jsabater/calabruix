---
title: "Fallada i recuperació del RAID 1"
date: 2026-12-04
lastmod: 2026-12-08
description: "Simulació de l'avaria d'un disc del sistema en RAID 1: identificació persistent dels discos, partició EFI, retirada en calent, substitució amb VBoxManage, clonació de la taula GPT i reconstrucció de les matrius"
summary: "Simulació d'avaria del RAID 1 del sistema, substitució en calent i reconstrucció de les matrius i de la partició EFI"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "uefi", "gpt", "virtualbox"]
series: ["RAID"]
series_order: 5
weight: 50
slug: recuperacio-raid-1
---

Un dels objectius principals de fer feina amb [*](RAID) és garantir la continuïtat del servei davant fallades de maquinari.

Quan un disc pateix errors greus d'escriptura o es desconnecta en calent, el controlador del nucli detecta errors d'entrada/sortida (I/O) i el subsistema MD del nucli marca automàticament la unitat com a defectuosa (*faulty*) per evitar corrupció de dades. El conjunt RAID passa a operar en **mode degradat** (*degraded*).

En un RAID 1, el sistema continua llegint i escrivint al disc que queda, que és una còpia exacta (mirall) del que s'ha perdut. En un RAID 5, com veurem a l'[article següent]({{< relref "/posts/sysadmin/raid/raid5-recovery/" >}}), la informació del disc perdut es reconstrueix al vol a partir dels blocs de paritat distribuïts a la resta de discos. El dèmon `mdadm` (servei `mdmonitor`) detecta el canvi d'estat i en deixa constància al registre del sistema.

Si consultàssim el registre del sistema després d'una avaria real del segon disc (mitjançant `journalctl -t kernel -t mdadm`), observaríem una seqüència d'esdeveniments similar a aquesta:

```log
kernel: sd 3:0:0:0: [sdb] tag#14 FAILED Result: hostbyte=DID_BAD_TARGET driverbyte=DRIVER_OK cmd_age=0s
kernel: I/O error, dev sdb, sector 1050624 op 0x1:(WRITE) flags 0x800 phys_seg 1 prio class 2
kernel: md/raid1:md0: Disk failure on sdb2, disabling device.
kernel: md/raid1:md0: Operation continuing on 1 devices.
mdadm[642]: Fail event detected on md device /dev/md0, component device /dev/sdb2
mdadm[642]: DegradedArray event detected on md device /dev/md0
```

> Les línies `I/O error` només apareixen amb una avaria real. Quan simulem la fallada amb `mdadm --fail`, com farem tot seguit, només veurem les línies `md/raid1`.

En aquest article simularem l'avaria crítica del segon disc del sistema (el connectat al `SATA Port 1`), la seva substitució per un disc nou i la reconstrucció de les matrius i de la partició d'arrencada EFI. Seguirem el mateix ordre que en un servidor físic amb badies extraïbles: retirar el disc de les matrius, avisar el nucli que el traurem, treurer-lo físicament, posar el disc nou i reincorporar-lo a les matrius.

> Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió i de `~#` quan s'executa a la màquina virtual.

## Persistència dels noms

**Els noms `sdX` no són persistents.** El nucli assigna els noms `sda`, `sdb`, `sdc`... segons l'ordre en què detecta els discos, i aquest ordre pot canviar en reiniciar, sobretot si falta un disc o n'hi ha de connectats en calent.

Les matrius no en surten perjudicades, perquè `mdadm` les munta per l'[*](UUID) dels superblocs i `/etc/fstab` també usa UUID, però les comandes que escrivim nosaltres sí: si els noms s'han intercanviat, `sgdisk --replicate` podria copiar la taula de particions d'un disc buit damunt del disc bo.

Per això, en aquest article identificarem sempre els discos pel port on estan connectats i pel seu número de sèrie, mai pel nom.

**No reiniciïs la màquina virtual fins haver acabat el procediment**. Si ho has de fer, torna a identificar els discos abans de continuar.

## Preparació de la VM

Aquest és un bon moment per crear una instantània amb `Machine > Take Snapshot`. Si alguna cosa surt malament, podràs tornar a aquest punt.

> Si en reproduir el procediment trobes errors en desconnectar o connectar discos, repeteix-lo sense instantànies, car aquestes creen imatges diferencials dels discos connectats.

Les operacions sobre els discos virtuals les farem amb `VBoxManage` des d'un terminal de l'amfitrió, en comptes de la interfície gràfica. Així, cada pas queda separat, és reproduïble i, si falla, mostra un missatge d'error clar.

> `VBoxManage` és l'eina de línia de comandes de VirtualBox i s'instal·la amb el mateix paquet `virtualbox` a l'amfitrió (al teu ordinador). Executa-la amb el teu usuari habitual, car VirtualBox registra les màquines virtuals per a cada usuari. Pots comprovar que veus la màquina amb `VBoxManage list vms`.

Al llarg d'aquest article i del següent tendràs, per tant, tres terminals oberts: un a l'amfitrió per a `VBoxManage`, una sessió SSH a la VM com a `root` per a la resta de comandes i un altre amb `dmesg --follow` pels missatges del *kernel*.

Defineix aquestes variables, ajustant els valors a la teva instal·lació de VirtualBox i al nom que has donat a la VM durant la seva creació:

```bash
VM="debian-raid"
CTL="SATA"
DIR="$HOME/VirtualBox VMs/debian-raid"
```

Comprova el nom del controlador SATA, assignat a la variable `CTL`:

```bash
VBoxManage showvminfo "$VM" --machinereadable | \
  grep -i storagecontrollername
```

Pots veure quin fitxer VDI hi ha connectat a cada port, el seu UUID i si és *hot-pluggable* amb:

```bash
VBoxManage showvminfo "$VM" --machinereadable | grep '^"SATA-'
```

Comprova a la sortida que els sis discos tenen l'atribut *hot-pluggable* activat (`on`). Els discos del RAID 5 els vàrem connectar amb la màquina en marxa, i VirtualBox no permet canviar aquest atribut mentre la VM està encesa: si algun no el té, atura la VM, marca'l com a `Hot-pluggable` a `Settings > Storage` i torna-la a arrencar abans de continuar.

## Comprovacions prèvies

Mai s'ha de retirar un disc mentre una matriu s'està sincronitzant. Visualitza l'estat actual de les matrius MD:

```bash
cat /proc/mdstat
```

Totes dues matrius han de mostrar `[UU]` i no hi ha d'haver cap sincronització en curs ni pendent. Si `md1` encara apareix com a `active (auto-read-only)` amb `resync=PENDING`, passa-la a mode de lectura i escriptura i espera que acabi la sincronització, com vàrem fer durant la [configuració post-instal·lació]({{< relref "/posts/sysadmin/raid/configuration/" >}}):

```bash
mdadm --readwrite /dev/md1
mdadm --wait /dev/md1
cat /proc/mdstat
```

Comprova també que l'estat de les dues matrius és `clean`:

```bash
mdadm --detail /dev/md0
mdadm --detail /dev/md1
```

## Identificació dels discos

Tal com es fa en un centre de dades amb les badies etiquetades, començarem per fer una taula que relacioni el port SATA de cada disc amb el seu nom actual al sistema, el seu número de sèrie i el fitxer VDI corresponent. Usarem dues fonts d'informació independents:

* **Ubicació física (port):** Els enllaços de `/dev/disk/by-path/` codifiquen el controlador i el port on està connectat cada disc. A VirtualBox, el controlador IDE de la unitat òptica és a l'adreça PCI `0000:00:01.1` i el controlador AHCI (SATA), a `0000:00:0d.0`. El sufix `ata-N` indica el port, numerat a partir de 1: el `SATA Port 0` és `ata-1`, el `SATA Port 1` és `ata-2`, etc. Per a cada port hi trobaràs dos enllaços equivalents, `ata-N` i `ata-N.0` (format nou, que afegeix el número de dispositiu dins el port).
  ```bash
  ls -l /dev/disk/by-path/ | grep -v part
  ```

  La columna `HCTL` de `lsblk` (*Host:Channel:Target:LUN*) també reflecteix el port, però de manera indirecta: el primer número és el *host* SCSI, i el controlador IDE es detecta abans que l'AHCI i ocupa els *hosts* `0` i `1`. Per això, en aquesta màquina virtual, el `SATA Port N` correspon al *host* `N + 2`. No ho donis per fet en altres màquines: depèn dels controladors que hi hagi i de l'ordre en què es detecten.

* **Identitat (número de sèrie):** VirtualBox genera el número de sèrie de cada disc virtual a partir de l'UUID del fitxer VDI: comença per `VB`, seguit dels primers 8 caràcters hexadecimals de l'UUID, un guionet i els 8 últims amb l'ordre dels bytes invertit. Per exemple, el disc amb l'UUID `1e1d9cf5-cfc9-4f2a-94f6-3da27f4363ec` té el número de sèrie `VB1e1d9cf5-ec63437f`. Pots comparar-lo amb la sortida de `VBoxManage showvminfo` de l'apartat anterior de preparació de la màquina virtual o, si hi ha instantànies, cercar aquests 8 caràcters a la sortida de `VBoxManage list hdds`. El número de sèrie també forma part del nom dels enllaços de `/dev/disk/by-id/`.
  ```bash
  lsblk -d -o NAME,HCTL,SERIAL,SIZE
  ls -l /dev/disk/by-id/ | grep -v part
  ```

Completa la taula següent. Les columnes `by-path` i `HCTL` indiquen els valors esperats; si no coincideixen amb els que observes a la teva màquina virtual, corregeix-los:

| Port SATA | `by-path` | `HCTL` | Número de sèrie | Nom actual | Fitxer VDI | Ús |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | `pci-0000:00:0d.0-ata-1` | `2:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-0.vdi` | RAID 1 (`md0`, `md1`) |
| 1 | `pci-0000:00:0d.0-ata-2` | `3:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-1.vdi` | RAID 1 (`md0`, `md1`) |
| 2 | `pci-0000:00:0d.0-ata-3` | `4:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-2.vdi` | RAID 5 (`md2`) |
| 3 | `pci-0000:00:0d.0-ata-4` | `5:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-3.vdi` | RAID 5 (`md2`) |
| 4 | `pci-0000:00:0d.0-ata-5` | `6:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-4.vdi` | RAID 5 (`md2`) |
| 5 | `pci-0000:00:0d.0-ata-6` | `7:0:0:0` | `VB________-________` | `/dev/sd_` | `debian-raid-5.vdi` | RAID 5 (`md2`) |

> Fixa't en la columna `Nom actual`: és molt probable que els noms no segueixin l'ordre dels ports. A més, els noms poden canviar d'una arrencada a l'altra.

Un cop verificada la taula, desa en variables el nom actual del disc que es manté (`HEALTHY`, `SATA Port 0`) i el del disc que fallarà (`FAULTY`, `SATA Port 1`). Adapta els noms dels enllaços als que t'ha mostrat `ls`:

```bash
HEALTHY=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-1) || \
  echo "ERROR: SATA Port 0 disk not found"
FAULTY=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-2) || \
  echo "ERROR: SATA Port 1 disk not found"
echo "HEALTHY=$HEALTHY FAULTY=$FAULTY"
lsblk -o NAME,HCTL,SERIAL,SIZE,TYPE,MOUNTPOINTS "$HEALTHY" "$FAULTY"
```

A partir d'aquí, totes les comandes usaran aquestes variables. Si obres un terminal nou o reinicies, les hauràs de tornar a definir.

> L'opció `-e` fa que `readlink` falli si l'enllaç no existeix, p. ex., si executes la comanda a l'amfitrió en comptes de la VM, si el port és incorrecte o si no s'ha detectat el disc. No continuïs fins que la variable contengui un valor `/dev/sdX`.

## La partició EFI

La partició EFI no forma part de cap matriu RAID. Per tant, només una de les dues està muntada a `/boot/efi`. L'altra és la còpia que vàrem configurar a l'[article de configuració post-instal·lació]({{< relref "/posts/sysadmin/raid/configuration/" >}}), que només es munta a `/boot/efi2` mentre `update-grub` hi copia el contingut de `/boot/efi`. Si la partició muntada a `/boot/efi` és la del disc que retirarem, ens quedaríem amb un sistema de fitxers muntat damunt d'un disc inexistent i, en reiniciar, el sistema esperaria el dispositiu durant uns segons i entraria en mode d'emergència, perquè l'entrada de `/boot/efi` que crea l'instal·lador a `/etc/fstab` no inclou l'opció `nofail`.

> No et refiïs del comentari `# /boot/efi was on /dev/sdX during installation` de `/etc/fstab`: indica el nom que tenia el disc durant la instal·lació, que pot no coincidir amb l'actual.

### Millorar l'arrencada

Primer afegirem les opcions `nofail` i `x-systemd.device-timeout=10s` a la línia de `/boot/efi`:

```bash
sed -i -E "s|(/boot/efi[[:space:]]+vfat[[:space:]]+)umask=0077([[:space:]])|\1umask=0077,nofail,x-systemd.device-timeout=10s\2|" /etc/fstab
systemctl daemon-reload
```

> Opcionalment, usa el paràmetre `-i.bak` de `sed` per desar una còpia de l'original a `/etc/fstab.bak` i comprova les diferències amb `diff`.

L'expressió regular cerca la línia on apareixen `/boot/efi`, `vfat` i `umask=0077` separats per espais (`[[:space:]]+`), i afegeix les noves opcions darrere `umask=0077`. Els parèntesis capturen els fragments que volem conservar, i `\1` i `\2` els tornen a escriure al resultat. Si executes la comanda dues vegades, no duplica les opcions, perquè després del primer canvi `umask=0077` ja no va seguit d'un espai sinó d'una coma.

Les dues opcions tenen aquesta funció:

* `nofail`: si el dispositiu no hi és, l'arrencada continua en lloc d'entrar en mode d'emergència.
* `x-systemd.device-timeout=10s`: `systemd` espera el dispositiu un màxim de 10 segons, en comptes dels 90 per defecte.

Tanmateix, si arrencam en aquesta nova situació, `/boot/efi` quedarà sense muntar sense cap avís. Les actualitzacions de [*](GRUB) escriurien aleshores al directori buit `/boot/efi` del sistema arrel, i no a la partició EFI. Per això, després de qualsevol arrencada amb un disc avariat, s'ha de comprovar amb `findmnt /boot/efi` que la partició està muntada.

### Canviar de partició 

Quan arrencam amb un disc avariat, hem de canviar la partició EFI si la muntada és la del disc avariat. Comencem per comprovar quina partició està muntada:

```bash
findmnt -n -o SOURCE /boot/efi
echo "${FAULTY}1"
```

Si coincideix amb la partició EFI del disc avariat (`${FAULTY}1`), passa a usar la del disc bo, que és la còpia de `/boot/efi2`: intercanviarem les dues particions a `/etc/fstab`. En cas contrari, la partició del disc avariat és la de `/boot/efi2`, que no està muntada, i pots passar directament a l'apartat següent d'aquest article.

1. Obtén els identificadors dels sistemes de fitxers de les particions EFI del disc bo i del disc avariat:
   ```bash
   UUID_HEALTHY=$(blkid -s UUID -o value "${HEALTHY}1")
   UUID_FAULTY=$(blkid -s UUID -o value "${FAULTY}1")
   echo "UUID_HEALTHY=$UUID_HEALTHY UUID_FAULTY=$UUID_FAULTY"
   ```
   Cada variable ha de contenir un valor de la forma `XXXX-XXXX`: els sistemes de fitxers FAT no tenen un UUID complet, sinó un número de sèrie de volum de 8 dígits hexadecimals. **Si alguna variable queda buida, no continuïs.**

2. Desmunta la partició EFI, intercanvia els identificadors a `/etc/fstab` i comprova el canvi. Aquest cop, la còpia de seguretat té el sufix `.bak-uuid`, per no sobreescriure la que hem fet abans:
   ```bash
   umount /boot/efi
   sed -i -E \
     -e "s|^UUID=[^[:space:]]+([[:space:]]+/boot/efi[[:space:]])|UUID=${UUID_HEALTHY}\1|" \
     -e "s|^UUID=[^[:space:]]+([[:space:]]+/boot/efi2[[:space:]])|UUID=${UUID_FAULTY}\1|" \
     /etc/fstab
   ```
   Cada expressió regular només afecta la línia que comença per `UUID=` i té el punt de muntatge indicat, seguit d'un espai: per això la primera no afecta la línia de `/boot/efi2`. Substitueix l'identificador antic (`[^[:space:]]+`, és a dir, tot el que hi ha fins al primer espai) pel nou i conserva la resta de la línia (`\1`). Ara `/boot/efi` apunta a la partició del disc bo, i `/boot/efi2`, a la del disc avariat, que substituirem més endavant en aquest article.

   > Opcionalment, usa el paràmetre `-i.bak` de `sed` per desar una còpia de l'original a `/etc/fstab.bak` i comprova les diferències amb `diff`.

3. Recarrega la configuració de `systemd`, munta la partició i comprova-ho:
   ```bash
   systemctl daemon-reload
   mount /boot/efi
   findmnt -n -o SOURCE,OPTIONS /boot/efi
   ls /boot/efi/EFI
   ```
   `findmnt` ha de mostrar la partició EFI del disc bo (`${HEALTHY}1`), i `ls` hi ha de mostrar com a mínim els directoris `BOOT` i `debian`. Si el directori `EFI` és buit o no existeix, la còpia de la partició EFI no es va fer: fes-la ara, abans de continuar.

## Marcar i retirar el disc

Marca com a defectuoses (`--fail`) i retira (`--remove`) les particions del disc avariat de les dues matrius:

```bash
mdadm --manage /dev/md0 --fail "${FAULTY}2" --remove "${FAULTY}2"
mdadm --manage /dev/md1 --fail "${FAULTY}3" --remove "${FAULTY}3"
cat /proc/mdstat
```

Al terminal on tens en execució la comanda `dmesg --follow` podràs veure missatges semblants a aquests:

```log
md/raid1:md0: Disk failure on sdb2, disabling device.
md/raid1:md0: Operation continuing on 1 devices.
```

Verifica que els volums `md0` i `md1` apareixen en estat degradat, però que el servidor continua funcionant amb total normalitat. L'ordre dels caràcters entre claudàtors correspon a la posició (`RaidDevice`) de cada membre a la matriu: si el disc avariat ocupava la posició 1, veuràs **`[U_]`** i, si ocupava la posició 0, veuràs `[_U]`. Ho pots comprovar amb:

```bash
mdadm --detail /dev/md0
```

Abans de continuar, comprova que el disc avariat ja no té cap ús: no ha de formar part de cap matriu, no ha de tenir cap partició muntada i l'única àrea d'intercanvi activa ha de ser `/dev/md1`:

```bash
lsblk "$FAULTY"
swapon --show
```

## Avisar el nucli

En un servidor real, abans de treure un disc d'una badia s'ha d'indicar al nucli que el dispositiu deixarà d'existir. Així el nucli buida les memòries cau, allibera el dispositiu i no intenta recuperar-se d'errors d'un disc que ha desaparegut de cop:

```bash
echo 1 > "/sys/block/$(basename "$FAULTY")/device/delete"
lsblk
```

Al terminal de `dmesg` veuràs uns missatges semblants a:

```log
sd 3:0:0:0: [sdb] Synchronizing SCSI cache
sd 3:0:0:0: [sdb] Stopping disk
```

I `lsblk` ja no mostrarà el disc:

```bash
~# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINTS
sda       8:0    0    4G  0 disk
├─sda1    8:1    0  487M  0 part  /boot/efi
├─sda2    8:2    0  2.8G  0 part
│ └─md0   9:0    0  2.8G  0 raid1 /
└─sda3    8:3    0  746M  0 part
  └─md1   9:1    0  745M  0 raid1 [SWAP]
sdc       8:32   0    5G  0 disk
└─md2     9:2    0   15G  0 raid5 /mnt/data
sdd       8:48   0    5G  0 disk
└─md2     9:2    0   15G  0 raid5 /mnt/data
sde       8:64   0    5G  0 disk
└─md2     9:2    0   15G  0 raid5 /mnt/data
sdf       8:80   0    5G  0 disk
└─md2     9:2    0   15G  0 raid5 /mnt/data
sr0      11:0    1 50.9M  1 rom
```

## Retirar el disc

Des del terminal de l'amfitrió, desconnecta el disc del `SATA Port 1`:

```bash
VBoxManage storageattach "$VM" --storagectl "$CTL" --port 1 --device 0 --medium none
```

Comprova al terminal de `dmesg` que el nucli registra la caiguda de l'enllaç SATA i no mostra cap error. Hauries de veure un missatge semblant a aquest:

```log
ata4: SATA link down (SStatus 0 SControl 300)
```

Un cop desconnectat, elimina el disc avariat del registre de VirtualBox i esborra'n el fitxer:

```bash
VBoxManage closemedium disk "$DIR/debian-raid-1.vdi" --delete
VBoxManage list hdds | grep Location
```

> Si hi ha una instantània que depèn d'aquest disc, `closemedium` fallarà. En aquest cas, l'esborrarem a la verificació final de l'[article següent]({{< relref "/posts/sysadmin/raid/raid5-recovery/" >}}), quan haguem comprovat que tot funciona i haguem eliminat la instantània.

En aquest moment, el servidor funciona amb un sol disc, com passaria en un servidor real mentre s'espera el disc de recanvi.

Fixa't que desconnectam el disc avariat i connectam el nou en dues operacions separades, i que esperam que el sistema convidat hagi registrat la desconnexió abans de fer la connexió. Si es fan totes dues alhora (p. ex., des de la finestra de configuració de VirtualBox amb un sol `OK`), el nucli troba un disc diferent al mateix port sense haver vist cap desconnexió, la revalidació del dispositiu falla i el sistema pot quedar penjat.

## Connectar el disc nou

Des del terminal de l'amfitrió, crea un nou disc virtual de 4 GB (la mida s'indica en MB) i connecta'l al mateix `SATA Port 1`. El fitxer ha de tenir un nom diferent del del disc retirat:

```bash
VBoxManage createmedium disk --filename "$DIR/debian-raid-1-new.vdi" --size 4096 --format VDI
VBoxManage storageattach "$VM" --storagectl "$CTL" --port 1 --device 0 --type hdd --medium "$DIR/debian-raid-1-new.vdi"
```

Al terminal de la VM hauries de veure uns missatges semblants a aquests:

```log
ata4: SATA link up 3.0 Gbps (SStatus 123 SControl 300)
ata4.00: ATA-6: VBOX HARDDISK, 1.0, max UDMA/133
ata4.00: 8388608 sectors, multi 128: LBA48 NCQ (depth 32)
ata4.00: configured for UDMA/133
scsi 3:0:0:0: Direct-Access     ATA      VBOX HARDDISK    1.0  PQ: 0 ANSI: 5
sd 3:0:0:0: Attached scsi generic sg2 type 0
sd 3:0:0:0: [sdb] 8388608 512-byte logical blocks: (4.29 GB/4.00 GiB)
sd 3:0:0:0: [sdb] Write Protect is off
sd 3:0:0:0: [sdb] Mode Sense: 00 3a 00 00
sd 3:0:0:0: [sdb] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
sd 3:0:0:0: [sdb] Preferred minimum I/O size 512 bytes
sd 3:0:0:0: [sdb] Attached SCSI disk
```

> No afegeixis l'opció `--hotpluggable on`: amb la màquina virtual en marxa, `VBoxManage` respon amb l'error `The machine is not mutable (state is Running)`. A la verificació final comprovarem si el disc nou ha quedat marcat com a *hot-pluggable*.

## Identificar el disc nou

Si no has vist el nucli detectant el disc nou automàticament al terminal de `dmesg`, reescaneja els busos SCSI:

```bash
for host in /sys/class/scsi_host/host*
do
  echo "- - -" > "$host/scan"
done
```

Identifica el disc nou pel seu port i comprova que és el que esperam: ha de tenir 4 GB, cap partició i cap superbloc MD:

```bash
NEW=$(readlink -e /dev/disk/by-path/pci-0000:00:0d.0-ata-2) || \
  echo "ERROR: SATA Port 1 disk not found"
echo "NEW=$NEW"
lsblk -o NAME,HCTL,SERIAL,SIZE,TYPE,MOUNTPOINTS "$NEW"
mdadm --examine "$NEW"
```

`mdadm --examine` ha de respondre `No md superblock detected`. Comprova també que el número de sèrie ha canviat respecte del disc retirat.

> El disc nou no té per què rebre el nom `sdb`. El nucli només reutilitza el nom d'un disc retirat si totes les referències a l'antic s'han alliberat; si no, li assigna el següent nom lliure.

## Taula de particions

Copiarem l'estructura de particions del disc bo al disc nou. Compara abans les taules de tots dos discos per assegurar-te que les variables apunten al disc correcte:

```bash
sgdisk --print "$HEALTHY"
sgdisk --print "$NEW"
```

La sintaxi de `sgdisk --replicate` és contraintuitiva: el **destí** és el valor de l'opció `--replicate` i l'**origen** és l'últim argument. Una equivocació aquí copiaria la taula del disc buit damunt del disc bo.

```bash
sgdisk --replicate="$NEW" "$HEALTHY"
sgdisk --randomize-guids "$NEW"
partprobe "$NEW"
lsblk "$HEALTHY" "$NEW"
```

L'opció `--randomize-guids` genera identificadors nous per al disc i les particions, perquè no n'hi hagi dos de repetits al sistema.

Verifica que `lsblk` mostra que el disc nou té tres particions de la mateixa mida que les del disc bo.

## Reincorporació del disc

Afegeix les noves particions a les matrius RAID 1 i espera que acabi la reconstrucció:

```bash
mdadm --manage /dev/md0 --add "${NEW}2"
mdadm --manage /dev/md1 --add "${NEW}3"
watch -n 1 'cat /proc/mdstat'
```

Prem `Ctrl+C` quan acabi la reconstrucció. Una alternativa a `watch` és `mdadm --wait /dev/md0 /dev/md1`, que no retorna fins que acaba la reconstrucció.

Verifica que `cat /proc/mdstat` torna a mostrar **`[UU]`** tant a `md0` com a `md1`.

> No cal modificar `/etc/mdadm/mdadm.conf` ni regenerar la imatge `initramfs`, car les matrius s'identifiquen pel seu UUID, que no ha canviat.

## Partició EFI al disc nou

La partició EFI del disc nou existeix, però està buida, i la línia de `/boot/efi2` de `/etc/fstab` encara apunta a la partició del disc avariat. Hi crearem un sistema de fitxers FAT32, actualitzarem `/etc/fstab` amb el seu identificador i deixarem que l'script de còpia que vàrem configurar a la [configuració post-instal·lació]({{< relref "/posts/sysadmin/raid/configuration/" >}}) hi copiï el contingut de `/boot/efi`:

```bash
mkfs.vfat -F 32 "${NEW}1"
UUID_NEW=$(blkid -s UUID -o value "${NEW}1")
echo "UUID_NEW=$UUID_NEW"
sed -i -E \
  "s|^UUID=[^[:space:]]+([[:space:]]+/boot/efi2[[:space:]])|UUID=${UUID_NEW}\1|" \
  /etc/fstab
systemctl daemon-reload
update-grub
```

> Opcionalment, usa el paràmetre `-i.bak` de `sed` per desar una còpia de l'original a `/etc/fstab.bak` i comprova les diferències amb `diff`.

Comprova que la còpia és completa, inclòs el carregador de la ruta de reserva (`\EFI\BOOT\BOOTX64.EFI`), que és el que farà servir el *firmware* si algun dia falla el disc de `/boot/efi`:

```bash
mount /boot/efi2
diff -r /boot/efi /boot/efi2 && echo "Identical copy"
ls /boot/efi2/EFI/BOOT
umount /boot/efi2
```

> No usam `dd` per copiar la partició EFI per dos motius: copiaríem un sistema de fitxers muntat i les dues particions tendrien el mateix UUID de sistema de fitxers.

Quan s'actualitzen els paquets de GRUB, només s'actualitza la partició EFI muntada a `/boot/efi`. Les actualitzacions del nucli no hi escriuen, perquè el nucli és a `/boot`, dins el RAID 1. En tots dos casos, però, s'executa `update-grub` i, amb ell, l'script de còpia, de manera que la partició del disc nou es mantendrà al dia tota sola.

## Verificació final

Comprova l'estat final del sistema:

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
mdadm --detail /dev/md1
lsblk -o NAME,HCTL,SERIAL,SIZE,TYPE,MOUNTPOINTS
findmnt -n -o SOURCE /boot/efi
efibootmgr
```

Finalment:

1. Reinicia la màquina virtual per comprovar que arrenca correctament.
2. Comprova que el disc nou ha quedat marcat com a *hot-pluggable*:
   ```bash
   VBoxManage showvminfo "$VM" --machinereadable | grep -E '^"SATA-(hot-pluggable-)?1-0"'
   ```
   En cas de no ser així, atura la VM i, a `Settings > Storage`, marca el disc nou del `SATA Port 1` com a `Hot-pluggable`.
