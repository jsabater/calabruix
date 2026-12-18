---
title: "Configuració post-instal·lació del servidor"
date: 2026-12-04
lastmod: 2026-12-18
description: "Configuració de Debian 13 Trixie després de la instal·lació: accés per SSH, xarxa, arrencada UEFI, estat del RAID 1, zona horària, repositoris, VirtualBox Guest Additions i còpia de la partició EFI"
summary: "Accés per SSH, verificació de l'arrencada UEFI i del RAID 1, eines d'administració i còpia de la partició EFI"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "uefi", "virtualbox", "apt"]
series: ["RAID"]
series_order: 3
weight: 30
slug: configuracio
---

En aquest article farem la configuració posterior a la instal·lació de Debian 13 Trixie amb RAID 1: accedirem al servidor per SSH, verificarem la xarxa, el mode d'arrencada i l'estat de les matrius, configurarem la zona horària, instal·larem eines d'administració i les *VirtualBox Guest Additions* i, sobretot, copiarem la partició EFI a l'altre disc perquè el servidor pugui arrencar encara que en falli un.

> Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió i de `~#` quan s'executa a la màquina virtual.

## Accés per SSH

Fer feina des del terminal que VirtualBox mostra és tediós i poc pràctic. Gràcies a la regla de redirecció de ports configurada al principi i al fet que hem seleccionat el servidor SSH al pas **Software selection**, podem accedir-hi directament amb l'usuari nominatiu definit durant la instal·lació:

```bash
ssh -p 2222 usuari@127.0.0.1
```

Canvia't a l'usuari `root` al terminal amb `sudo su -` i segueix els passos dels apartats següents.

> Si no et pots connectar, és possible que t'equivocassis en introduir les dades de xarxa a l'instal·lador. A l'apartat següent veuràs com corregir-les des de la finestra de la màquina virtual.

## Configuració de xarxa

Per defecte, l'adaptador NAT de VirtualBox crea una xarxa virtual privada amb el rang `10.0.2.0/24` per a cada adaptador NAT, assignant internament la porta d'enllaç a `10.0.2.2` i el servidor [*](DNS) intern de VirtualBox a `10.0.2.3`, i el servidor DHCP dona a la màquina l'adreça `10.0.2.15`.

Revisa la configuració que l'instal·lador ha escrit al fitxer `/etc/network/interfaces`:

```bash
cat /etc/network/interfaces
```

Ha de ser semblant a aquesta:

```bash
source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug enp0s3
iface enp0s3 inet static
    address 10.0.2.15/24
    gateway 10.0.2.2
    dns-nameservers 10.0.2.3
```

On:

* `source /etc/network/interfaces.d/*`: llegeix també els fitxers d'aquest directori, que de moment és buit.
* `auto lo` i `iface lo inet loopback`: la interfície de bucle local (*loopback*), amb l'adreça `127.0.0.1`.
* `allow-hotplug enp0s3`: activa la interfície quan el nucli detecta la targeta de xarxa. Amb `auto`, s'activaria en arrencar el sistema. Per a una targeta fixa com aquesta, el resultat és el mateix.
* `iface enp0s3 inet static`: la configuració estàtica de la interfície, amb l'adreça, la porta d'enllaç i el servidor de noms que vàrem introduir a l'instal·lador.

> Si et vares equivocar en introduir les dades de xarxa a l'instal·lador, és possible que no et puguis connectar per SSH o que la màquina no tengui connexió a Internet. Obre una sessió a la finestra de la màquina virtual, passa a `root` amb `sudo su -`, corregeix el fitxer amb `nano /etc/network/interfaces` i aplica els canvis amb `systemctl restart networking`. Comprova el resultat amb `ip -brief address show enp0s3` i `ip route`.

I el fitxer `/etc/resolv.conf` quedarà configurat de forma parescuda a aquesta:

```bash
nameserver 10.0.2.3
```

> La directiva `dns-nameservers` de `/etc/network/interfaces` només té efecte si hi ha instal·lat el paquet `resolvconf`. Sense aquest paquet, el sistema usa directament els servidors de noms de `/etc/resolv.conf`, que és on els ha escrit l'instal·lador.

Podem comprovar la connectivitat cap a fora amb la següent comanda:

```bash
getent hosts deb.debian.org
```

> En mode NAT, és possible que el `ping` cap a fora no funcioni, segons la configuració de l'amfitrió. Per això comprovam la connectivitat amb una resolució de noms.

## Mode i disc d'arrencada

Podem verificar que hem arrencat usant UEFI amb la següent comanda:

```bash
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"
```

Podem veure el llistat d'entrades d'arrencada configurades al UEFI amb la següent comanda:

```bash
efibootmgr
```

L'opció `-v` mostra també el detall de cada entrada. La línia `BootCurrent` indica amb quina entrada ha arrencat el sistema. Si és l'entrada de Debian, inclou el GUID de la partició EFI usada (`HD(1,GPT,<GUID>,...)`), que podem comparar amb la columna `PARTUUID` de `lsblk`:

```bash
efibootmgr -v
lsblk -o NAME,PARTUUID
```

També podem veure quina partició EFI està muntada a `/boot/efi`, que no ha de ser necessàriament la mateixa des de la qual ha arrencat el firmware:

```bash
findmnt -n -o SOURCE /boot/efi
```

> Cada pic que s'afegeixen nous discos a la VM o que s'executa la comanda `grub-install` ens convé tornar a verificar aquestes dades, car poden canviar.

## Estat de les matrius RAID

La ruta `/proc/mdstat` ens mostra estadístiques de les matrius (*arrays*) configurades:

```bash
cat /proc/mdstat
```

`md0` i `md1` haurien de mostrar `[UU]`. És possible que `md1` (la *swap*) aparegui com a `active (auto-read-only)` amb `resync=PENDING`. Això és perquè el nucli deixa la matriu en mode de només lectura fins que s'hi escriu per primer pic, i la sincronització inicial queda pendent. En aquest cas, passa-la a mode de lectura i escriptura i espera que acabi la sincronització:

```bash
mdadm --readwrite /dev/md1
mdadm --wait /dev/md1
cat /proc/mdstat
```

## Zona horària

Per a poder comparar la informació dels logs i altres fonts de dades fàcilment, ens interessa que tots els nostres servidors, es trobin on es trobin, tenguin la zona horària [*](UTC). Les aplicacions que s'hi executin ja adaptaran les dades temporals a la zona horària de cada client.

```bash
timedatectl set-timezone UTC
```

Comprova, amb `timedatectl status`, que la zona horària és `UTC`, que l'hora sigui la correcta i que el servei NTP estigui actiu. L'encarregat de la sincronització horària usant el Network Time Protocol és el servei `systemd-timesyncd`:

```bash
systemctl status systemd-timesyncd.service
```

Els servidors NTP es configuren al fitxer `/etc/systemd/timesyncd.conf`.

## Eines d'administració

Instal·lam `gdisk` i `parted` per a la recuperació de taules [*](GPT), `dosfstools` per crear sistemes de fitxers FAT32 com el de la partició EFI i `xfsprogs` per formatar el RAID 5 que instal·larem més endavant. Per a simular un entorn de producció, també instal·lam algunes de les utilitats més habituals:

```bash
apt update
apt install ca-certificates dosfstools gdisk parted xfsprogs
apt install ccze curl bind9-dnsutils htop jq nmap rsync tcpdump tree
```

Adapta la llista segons les teves preferències.

## Repositoris

El següent subcomandament d'`apt` escaneja els fitxers `.list` (format antic `sources.list`), els converteix al format *DEB822* (`.sources`), crea els fitxers corresponents a `/etc/apt/sources.list.d/` i fa una còpia de seguretat dels originals amb l'extensió `.bak`.

```bash
apt modernize-sources --assume-yes
```

Una vegada modernitzat el format, eliminar els índexos de paquets fonts i afegir l'àrea `non-free` als repositoris configurats a la distribució ens permetrà, d'una banda, accelerar les comandes `apt` i, d'altra, instal·lar alguns paquets que, per incompatibilitat de llicències, no estan disponibles als repositoris estàndard.

Edita el fitxer `/etc/apt/sources.list.d/debian.sources` amb `nano` o `vi` i fes les següents modificacions:

* Elimina `deb-src` a les claus `Types`.
* Afegeix `non-free` a les claus `Components`.

Actualitza l'índex de paquets amb `apt update`.

## Guest Additions

Les *VirtualBox Guest Additions* són un conjunt de controladors i aplicacions que s'instal·len dins de la màquina virtual per millorar-ne el rendiment i la integració amb l'amfitrió (*host*). Tot i que en una instal·lació de Debian 13 Trixie sense entorn gràfic el seu valor es redueix notablement, milloren la detecció de dispositius, la gestió d'energia i el rendiment del sistema d'arxius.

* Al menú superior de la finestra del terminal de la VM a VirtualBox, usa l'opció `Devices > Insert Guest Additions CD Image`. Pots verificar-ho amb la comanda `lsblk`:
  ```bash
  # Abans
  ~# lsblk /dev/sr0
  NAME MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
  sr0   11:0    1 1024M  1 rom

  # Després
  ~# lsblk /dev/sr0
  NAME MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
  sr0   11:0    1 50.9M  1 rom
  ```
* Actualitza els paquets instal·lats al sistema. Si aquesta actualització inclou un nou nucli (*kernel*), reinicia la VM per passar a usar el nucli més recent abans de continuar:
  ```bash
  apt update
  apt full-upgrade
  ```
* Instal·lam les dependències necessàries per a compilar les extensions com a mòdul del nucli i instal·lar-lo:
  ```bash
  apt install build-essential dkms linux-headers-amd64
  ```
* Muntam el dispositiu, executam l'instal·lador i desmuntam el dispositiu:
  ```bash
  mount -o ro /dev/sr0 /media/cdrom
  /media/cdrom/VBoxLinuxAdditions.run
  umount /media/cdrom
  ```
* Reiniciam la màquina virtual:
  ```bash
  reboot
  ```
  > VirtualBox hauria d'haver retirat les *Guest Additions* de la unitat òptica automàticament.
* Verificam que el mòdul del nucli s'ha pogut carregar:
  ```bash
  ~# lsmod | grep -e Module -e vbox
  Module                  Size  Used by
  vboxguest             516096  2
  ```
  El nucli de Debian ja inclou un mòdul `vboxguest` propi. Per tant, que aparegui a `lsmod` no demostra que s'hagi carregat el de les *Guest Additions*. Per comprovar-ho, consulta'n la versió i el fitxer:
  ```bash
  modinfo vboxguest | grep -e ^version -e ^filename
  ```
  La versió hauria de coincidir amb la de VirtualBox i el fitxer hauria de ser `/lib/modules/.../vboxguest.ko`. Si no és així, executa `/sbin/rcvboxadd setup` i reinicia.
* Verificam que els serveis estan actius i funcionant:
  ```bash
  systemctl status vboxadd.service
  systemctl status vboxadd-service.service
  ```

## Partició EFI

L'instal·lador munta `/boot/efi` en una de les particions EFI (`sda1` o `sdb1`, sovint l'última configurada o assignada durant la instal·lació), mentre que la partició EFI de l'altre disc queda sense muntar. Els *arrays* de dades (`md0` per a `/` i `md1` per a *swap*) sí que estan replicats per `mdadm`, però la UEFI llegeix directament la partició FAT32 EFI sense muntar el RAID. Debian no permet posar la partició EFI en un RAID per programari, i les actualitzacions de [*](GRUB) només escriuen a la partició muntada a `/boot/efi`.

Per això, de cara a la simulació d'avaria d'un disc, mantendrem una còpia de la partició EFI a l'altre disc. Seguirem la solució que proposa la [wiki de Debian](https://wiki.debian.org/UEFI#RAID_for_the_EFI_System_Partition): la partició de l'altre disc tendrà el seu punt de muntatge, `/boot/efi2`, i un script de GRUB hi copiarà el contingut de `/boot/efi` cada vegada que s'actualitzi la configuració de GRUB.

### Ruta de reserva

Quan el firmware UEFI no troba l'entrada d'arrencada de Debian a la NVRAM, o l'entrada apunta a un disc que ja no hi és, carca a cada disc un carregador a una ruta genèrica, la de reserva o de mitjans extraïbles: `\EFI\BOOT\BOOTX64.EFI`. És la ruta que farà servir per arrencar des de la còpia si falla el disc de la partició EFI principal.

El paquet `grub-efi-amd64` pot instal·lar-hi GRUB a cada actualització, a més de la ruta pròpia de Debian (`\EFI\debian`). Ho controla la pregunta de *debconf* `grub2/force_efi_extra_removable`. A partir de Debian 13, l'instal·lador ja l'activa si no hi ha cap carregador a la ruta de reserva. Comprova-ho:

```bash
debconf-show grub-efi-amd64 | grep force_efi_extra_removable
ls /boot/efi/EFI/BOOT
```

Si el valor és `true` i el directori conté `BOOTX64.EFI`, no cal fer res més. Si és `false`, activa'l amb:

```bash
dpkg-reconfigure grub-efi-amd64
```

Accepta els valors que et proposa a la resta de preguntes i respon `Yes` a `Force extra installation to the EFI removable media path?`. En acabar, el paquet torna a executar `grub-install`, que crea `\EFI\BOOT\BOOTX64.EFI` a la partició muntada a `/boot/efi`. Torna a fer les dues comprovacions anteriors.

### Punt de muntatge

* Detecta el disc actiu de `/boot/efi`, p. ex., `/dev/sdb1`:
  ```bash
  findmnt -n -o SOURCE /boot/efi
  ```
  L'altre disc serà el secundari, p. ex., `/dev/sda1`. Desa'l en una variable:
  ```bash
  EFI2=/dev/sda1
  blkid "$EFI2"
  ```
  `blkid` ha de mostrar `TYPE="vfat"` i un `UUID` de la forma `XXXX-XXXX`: l'instal·lador ja va crear el sistema de fitxers a les dues particions EFI.
* Crea el punt de muntatge i afegeix la partició a `/etc/fstab`:
  ```bash
  mkdir -p /boot/efi2
  UUID_EFI2=$(blkid -s UUID -o value "$EFI2")
  echo "UUID=$UUID_EFI2  /boot/efi2  vfat  umask=0077,noauto,nofail  0  0" >> /etc/fstab
  systemctl daemon-reload
  ```
  * `noauto`: la partició no es munta en arrencar, sinó només quan l'script de còpia la necessita. Una partició FAT desmuntada no es pot fer malbé si el sistema s'atura de cop.
  * `nofail`: si el disc no hi és, l'arrencada continua en comptes d'entrar en mode d'emergència.

### Script de còpia

`update-grub` genera el fitxer `/boot/grub/grub.cfg` executant, per ordre, els scripts del directori `/etc/grub.d/`. Hi afegirem un script, `90_copy_to_boot_efi2`, que munta la segona partició EFI, hi copia el contingut de `/boot/efi` i la torna a desmuntar. `update-grub` s'executa automàticament cada vegada que s'instal·la un nucli i cada vegada que s'actualitzen els paquets de GRUB, just després que aquests escriguin a `/boot/efi`. Així, la còpia sempre estarà al dia.

Crea el fitxer `/etc/grub.d/90_copy_to_boot_efi2`:

```bash
#!/bin/sh
# Copy the EFI partition mounted at /boot/efi to the EFI partition
# on the other disk (/boot/efi2).
# See: https://wiki.debian.org/UEFI#RAID_for_the_EFI_System_Partition
#
# update-grub adds everything this script writes to stdout into
# grub.cfg. Hence, all messages are sent to stderr.

if ! mountpoint --quiet /boot/efi; then
  echo "90_copy_to_boot_efi2: /boot/efi not mounted" >&2
  exit 0
fi

if ! mount /boot/efi2 >&2; then
  echo "90_copy_to_boot_efi2: could not mount /boot/efi2" >&2
  exit 0
fi

rsync --recursive --times --modify-window=1 --delete \
  /boot/efi/ /boot/efi2/ >&2 \
  || echo "90_copy_to_boot_efi2: the copy failed" >&2
umount /boot/efi2 >&2
exit 0
```

Fes-lo executable, perquè `update-grub` només executa els scripts que ho són, i prova'l:

```bash
chmod 755 /etc/grub.d/90_copy_to_boot_efi2
update-grub
```

* L'script acaba sempre amb èxit (`exit 0`), encara que no pugui fer la còpia: una fallada aquí no ha d'impedir que s'actualitzi GRUB o que s'instal·li un nucli nou. Els avisos apareixen a la sortida d'`update-grub`.
* Si no pot muntar `/boot/efi2`, per exemple perquè el disc s'ha avariat, no copia res. Així evitam copiar la partició EFI dins del directori buit `/boot/efi2` del sistema arrel.
* Les opcions de `rsync` estan adaptades a FAT, que no guarda propietaris ni permisos: `--recursive --times` copia els fitxers i les dates de modificació en lloc de tots els atributs (`-a`), i `--modify-window=1` tolera la resolució de 2 segons de les dates de FAT. `--delete` esborra de la còpia els fitxers que ja no són a l'original.

Comprova que les dues particions EFI tenen el mateix contingut, inclòs el carregador de la ruta de reserva:

```bash
mount /boot/efi2
diff -r /boot/efi /boot/efi2 && echo "Identical copy"
ls /boot/efi2/EFI/BOOT
umount /boot/efi2
```

> Les dues particions EFI contenen exactament els mateixos fitxers. Això és possible perquè el carregador de Debian no depèn del disc on és: el petit `grub.cfg` de `\EFI\debian` cerca el sistema de fitxers de `/boot` pel seu UUID, que és el mateix als dos discos perquè és dins del RAID 1 `md0`.

## Nucli més modern

Sovint ens trobam davant de la necessitat d'instal·lar un nucli més modern per un o més d'un dels següents motius:

* Maquinari modern que el nucli no suporta.
* Correccions d'errades que ens són necessàries.
* Noves funcionalitats, o funcionalitats millorades, que ens beneficien.

Debian 13 (Trixie) inclou per defecte el nucli `6.12 LTS`, el primer que permet usar a [*](XFS) mides de bloc superiors a la mida de pàgina de memòria, de 4 KB (*Large Block Sizes*, LBS). En aquesta versió, però, la funcionalitat encara és experimental, i en muntar el sistema de fitxers el nucli mostra un avís `EXPERIMENTAL`. Les versions posteriors del nucli l'han declarada estable. Ho explicam amb detall [a l'article següent]({{< relref "/posts/sysadmin/raid/raid5/" >}}).

Si vols disposar de suport plenament estable per a blocs de 8 KB o més, habilita el repositori `trixie-backports` i instal·la el nucli més recent:

```bash
cat << 'EOF' >> /etc/apt/sources.list.d/debian.sources

Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie-backports
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF

apt update
apt install -t trixie-backports linux-image-amd64 linux-headers-amd64
reboot
```

Després del reinici, executa `uname -r` per comprovar que el sistema ha arrencat amb el nou nucli de *backports*.
