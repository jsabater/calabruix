---
title: "Còpia fora de línia en un pendrive"
date: 2026-12-19
lastmod: 2026-12-20
description: "Una quarta còpia, fora de línia, en un pendrive connectat a una màquina virtual de VirtualBox: connexió del dispositiu USB, preparació del pendrive, un repositori de Borg independent, retenció setmanal, desconnexió segura i com es fa en un entorn de producció"
summary: "Una còpia fora de línia en un pendrive que només es connecta al servidor mentre es fa la còpia"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "usb", "virtualbox"]
series: ["Backups"]
series_order: 7
weight: 70
slug: offline
---

Una còpia enviada a un segon servidor en mode *append-only* és immutable, però continua connectada a la xarxa. Per tant, un atacant que aconseguís accés al servidor de còpies, o un error de configuració, la podria fer malbé. Per això, [la regla 3-2-1-1-0]({{< relref "/posts/sysadmin/backup/introduction/" >}}) recomana una còpia més, **fora de línia**, és a dir, a un dispositiu que només es connecta per fer la còpia i que, en acabar, es desconnecta i es guarda en un altre lloc.

En aquest article farem aquesta còpia en un pendrive, que connectarem a `debian-raid` només mentre es fa la còpia. Una vegada desconnectat i guardat dins un calaix, cap programa del servidor no hi pot arribar, ni tan sols un atacant que n'hagi pres el control.

> Si no tens cap pendrive, llegeix igualment l'article. A l'apartat final hi trobaràs com s'organitza aquesta còpia a una empresa.

Al llarg de l'article faràs feina a dos terminals: un a l'amfitrió i una sessió SSH a `debian-raid` com a `root`. El text que precedeix cada bloc de comandes indica on s'ha d'executar.

## Preparar l'amfitrió i la VM

En un amfitrió Linux, VirtualBox només mostra els dispositius USB als usuaris del grup `vboxusers`. A l'[inici de la sèrie]({{< relref "/posts/sysadmin/backup/" >}}) ho vàrem comprovar, però convé revisar de nou si el teu usuari pertany al grup:

```bash
id -nG | grep -qw vboxusers && echo "OK" || echo "KO"
```

Si el teu usuari no hi és, afegeix-l'hi amb `sudo usermod -aG vboxusers "$USER"` i torna a iniciar la sessió a l'amfitrió, perquè els grups nous només s'apliquen a les sessions noves.

La màquina virtual també ha de tenir el controlador USB 3.0 (xHCI), que vàrem seleccionar en [crear-la]({{< relref "/posts/sysadmin/raid/installation/#paràmetres" >}}). Comprova-ho, al terminal de l'amfitrió:

```bash
VBoxManage showvminfo debian-raid --machinereadable \
  | grep -E '^(usb|ehci|xhci)='
```

Ha de mostrar:

```
usb="off"
ehci="off"
xhci="on"
```

La majoria de pendrives actuals són USB 3.0 i, endollats a un port USB 3.0 de l'amfitrió, VirtualBox només els pot connectar a un controlador xHCI. Aquest controlador també accepta dispositius USB 2.0 i 1.1. Des de VirtualBox 7.0 forma part del paquet base i no cal l'*Extension Pack*.

Si en lloc d'això veus `usb="on"` i `ehci="on"`, la màquina virtual té el controlador USB 2.0 que VirtualBox activa per defecte. Atura-la i, a l'amfitrió, canvia el controlador:

```bash
VBoxManage modifyvm debian-raid --usb-ohci off --usb-ehci off \
  --usb-xhci on
```

També ho pots fer a `Settings > USB`, amb l'opció `USB 3.0 (xHCI) Controller`. Torna a comprovar-ho amb la comanda anterior i engega la màquina virtual.

## Connectar el pendrive

Endolla un pendrive que no contengui res que necessitis, d'1 GB o més, a l'amfitrió. Si l'escriptori el munta automàticament, desmunta'l des del gestor de fitxers, però no l'expulsis.

Al terminal de l'amfitrió, llista els dispositius USB:

```bash
VBoxManage list usbhost
```

Cerca el teu pendrive pels camps `Manufacturer` i `Product`, copia'n l'`UUID` i connecta'l a la màquina virtual, que ha d'estar en marxa:

```bash
PENDRIVE="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"    # UUID del pendrive
VBoxManage controlvm debian-raid usbattach "$PENDRIVE"
VBoxManage list usbhost | grep -A 12 "$PENDRIVE" | grep 'Current State'
```

L'estat ha de ser `Captured`. Ara el pendrive és de la màquina virtual i l'amfitrió ja no el veu. També el pots connectar des del menú `Devices > USB` de la finestra de la màquina virtual, on apareixen els mateixos dispositius.

> Si l'estat queda en `Held` i el centre de notificacions de VirtualBox mostra l'error `VERR_PDM_NO_USB_PORTS`, VirtualBox ha pres el pendrive a l'amfitrió però no l'ha pogut connectar a la màquina virtual, perquè no té cap controlador adequat. Passa amb un pendrive USB 3.0 i el controlador USB 2.0. Atura la màquina virtual, que tornarà el pendrive a l'amfitrió, canvia el controlador com s'explica a l'apartat anterior i torna-ho a provar.

## Identificar el pendrive

Fins ara hem identificat els discos pel port SATA on els havíem connectat. Un pendrive no té port SATA, però `lsblk` ens diu per quin bus està connectat cada disc, a la columna `TRAN` (*transport*): `sata` per als discos de la màquina virtual i `usb` per al pendrive. A la sessió de `debian-raid`:

```bash
lsblk -d -o NAME,TRAN,SIZE,VENDOR,MODEL,SERIAL
EXTERNAL=$(lsblk -d -n -p -o NAME,TRAN | awk '$2 == "usb" {print $1}')
[ -b "$EXTERNAL" ] && echo "EXTERNAL=$EXTERNAL" \
  || echo "ERROR: there must be exactly one USB disk"

lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS "$EXTERNAL"
wipefs "$EXTERNAL"*
```

Si hi ha més d'un disc USB, o cap, la variable `EXTERNAL` no conté un sol dispositiu i veuràs el missatge d'error. No continuïs fins que `EXTERNAL` contengui un nom de la forma `/dev/sdX` i la mida i el model siguin els del teu pendrive.

`lsblk` mostra el pendrive i les seves particions, amb la mida, l'etiqueta i, si n'hi ha, on estan muntades. Ens serveix per comprovar que és el dispositiu correcte i que no està muntat.

`wipefs`, sense l'opció `--all`, només llista les signatures que esborrarem a l'apartat següent, amb la posició (`OFFSET`) de cadascuna. A diferència de `lsblk`, que mostra un sol sistema de fitxers per dispositiu, `wipefs` les mostra totes, incloses la de la taula de particions (`dos` o `gpt`) i les que hagin quedat d'usos anteriors.

A diferència dels discos nous del RAID 1 de còpies, ara `wipefs` sí que mostrarà signatures. Normalment, la de la taula de particions i la del sistema de fitxers de la partició, sovint `vfat` o `ntfs`. L'asterisc `*` del final fa que `wipefs` també miri les particions (`/dev/sdX1`...).

## Preparar el pendrive

A diferència dels discos de les matrius, un pendrive es connecta a altres equips i alguns sistemes operatius, com Windows, proposen inicialitzar els discos que no tenen taula de particions. Si s'acceptàs, la taula nova en sobreescriuria el principi. Per això, el pendrive tendrà una taula de particions amb una sola partició:

```bash
wipefs --all "$EXTERNAL"
sgdisk --new=1:0:0 --change-name=1:external "$EXTERNAL"
udevadm settle
wipefs --all "${EXTERNAL}1"
mkfs.ext4 -m 0 -L external "${EXTERNAL}1"
```

On:

* `wipefs --all "$EXTERNAL"`: ara sí, amb l'opció `--all`, esborra les signatures de la taula de particions de fàbrica.

* `sgdisk --new=1:0:0`: crea una taula de particions [*](GPT) nova, amb una sola partició que ocupa tot el pendrive.

* `udevadm settle`: espera que `udev` hagi creat el dispositiu de la partició nova, `/dev/sdX1`.

* `wipefs --all "${EXTERNAL}1"`: esborram les signatures de la partició per evitar que, si la nova partició nova comença al mateix lloc que l'antiga, la següent comanda demani confirmació abans de formatar en detectar el sistema de fitxers de fàbrica.

* `mkfs.ext4 -m 0 -L external`: un sistema de fitxers `ext4` sense espai reservat per a `root` i amb l'etiqueta `external`.

Crea el punt de muntatge i afegeix el pendrive a `/etc/fstab`:

```bash
mkdir -p /mnt/external
echo "LABEL=external  /mnt/external  ext4  noauto,noatime  0  0" \
  >> /etc/fstab
systemctl daemon-reload
mount /mnt/external
findmnt /mnt/external
```

On:

* `LABEL=external`: muntam el pendrive per l'etiqueta del sistema de fitxers, no per l'UUID, de forma que, si alternam diversos pendrives amb la mateixa etiqueta, qualsevol d'ells es muntarà al mateix lloc.

* `noauto`: el pendrive gairebé mai no hi és i, per això, no es munta en arrencar.

> El programa `sgdisk` forma part del paquet `gdisk`.

## Un repositori al pendrive

Crea un repositori de Borg al pendrive i desa'n la ubicació al fitxer de variables de Borg:

```bash
echo 'export EXTERNAL_REPO=/mnt/external/borg' >> /root/.config/borg/env
source /root/.config/borg/env
borg init --encryption=repokey-blake2 "$EXTERNAL_REPO"
borg key export "$EXTERNAL_REPO" /root/borg-key-external.txt
```

És un repositori independent, no una còpia del local. Si el repositori local es fa malbé, l'error no passa al pendrive. Guarda la clau `borg-key-external.txt` fora de la màquina virtual, com les altres dues.

El xifratge encara és més important que als altres repositoris, car un pendrive es perd o el roben amb facilitat. Sense la contrasenya, qui el trobi no podrà llegir-ne res.

## Fer la còpia

Fes la còpia i aplica-hi la retenció. Aquest repositori no és *append-only*, perquè el pendrive és nostre i només està connectat mentre hi som, i per això sí que hi podem fer `prune` i `compact`. Com que el connectarem un pic per setmana, hi conservam les còpies setmanals i les mensuals:

```bash
borg create --stats --compression zstd,3 \
  "$EXTERNAL_REPO::{hostname}-{now:%Y-%m-%dT%H:%M:%S}" \
  /etc /srv /mnt/backups/postgresql
borg prune --list --keep-weekly 4 --keep-monthly 12 "$EXTERNAL_REPO"
borg compact "$EXTERNAL_REPO"
borg list "$EXTERNAL_REPO"
```

Igual que a la còpia remota, hem copiat el bolcat de la darrera còpia local. A la pràctica, connectaríem el pendrive després de la còpia de la nit.

## Desconnectar el pendrive

Abans de desconnectar el pendrive, desmunta'l. `umount` escriu al pendrive les dades que encara eren a la memòria i deixa el sistema de fitxers en un estat coherent. Un pendrive no s'ha de desconnectar mai mentre està muntat. A la sessió de `debian-raid`:

```bash
umount /mnt/external
findmnt /mnt/external || echo "OK: /mnt/external is not mounted"
```

Al terminal de l'amfitrió, torna el pendrive a l'amfitrió, o desmarca'l al menú `Devices > USB` de la finestra de la màquina virtual:

```bash
VBoxManage controlvm debian-raid usbdetach "$PENDRIVE"
```

Ara és l'amfitrió qui veu el pendrive. Si l'escriptori el munta automàticament, expulsa'l des del gestor de fitxers, desendolla'l i guarda'l en un lloc separat del servidor.

## Les còpies següents

Cada setmana, endollaríem el pendrive a l'amfitrió i el connectariem a la màquina virtual. Tornaríem a cercar l'UUID amb `VBoxManage list usbhost`, car pot canviar en tornar-lo a endollar. A la màquina virtual, el muntaríem amb `mount /mnt/external`, repetint l'apartat on fem la còpia i, finalment, el tornaríem a desconnectar.

Aquesta còpia no l'automatitzarem a l'[article següent]({{< relref "/posts/sysadmin/backup/automation/" >}}), car depèn que algú connecti el pendrive i el seu valor és, precisament, que la resta del temps no està connectat.

## En un entorn de producció

A una empresa, la còpia fora de línia segueix la mateixa idea, però s'organitza perquè no depengui d'un sol dispositiu ni d'una sola persona:

* **Suports:** en comptes de pendrives, que són poc fiables per guardar dades durant anys, s'usen discos durs o SSD externs, que són més grans i més duradors. Les organitzacions amb molts de dades usen cintes [LTO](https://en.wikipedia.org/wiki/Linear_Tape-Open), que es guarden fora de línia per naturalesa.

* **Rotació:** s'alternen dos o més discos amb la mateixa etiqueta. Mentre un és connectat al servidor, l'altre és en un altre edifici. Així, sempre hi ha una còpia fora de les instal·lacions, encara que es perdi el disc que s'està fent servir.

* **Xifratge:** és imprescindible, car els discos viatgen i es poden perdre.

* **Procediment i registre:** queda per escrit qui connecta el disc, quan i on el guarda, i cada còpia s'anota en un registre, com el de les [proves de restauració]({{< relref "/posts/sysadmin/backup/restore/" >}}).

* **Proves de restauració:** també es prova periòdicament de restaurar des del disc fora de línia, no només des dels repositoris en línia.

Amb aquesta còpia, `debian-raid` ja segueix la regla 3-2-1-1-0 completa: les dades originals, la còpia local al RAID 1 de còpies, la còpia remota a `debian-backup`, fora del servidor i immutable, i la còpia fora de línia al pendrive. El zero, cap error en restaurar, el garanteixen les proves de restauració periòdiques.
