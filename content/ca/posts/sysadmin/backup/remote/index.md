---
title: "Còpia remota en mode append-only"
date: 2026-12-08
lastmod: 2026-12-19
description: "Un segon servidor de còpies en una xarxa interna de VirtualBox, una clau SSH restringida a borg serve en mode append-only, la tercera còpia de l'estratègia 3-2-1 i i la recuperació d'un arxiu esborrat des d'un client compromès"
summary: "Còpia de dades en un segon servidor per SSH, amb una clau restringida en mode append-only"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "ssh", "virtualbox"]
series: ["Backups"]
series_order: 6
weight: 60
slug: remot
---

En aquest punt de la sèrie, totes les còpies són dins el mateix servidor que les dades. Per tant, un incendi, un robatori o un atacant que en prengui el control les faria desaparèixer juntament amb els originals. Per completar l'estratègia 3-2-1 vista a [la introducció]({{< relref "/posts/sysadmin/backup/introduction/" >}}), en aquest article enviarem una còpia a un segon servidor, `debian-backup`, per [*](SSH).

L'accés de `debian-raid` al servidor de còpies estarà restringit a una sola ordre i a un sol repositori, en mode ***append-only***: el client hi podrà afegir còpies, però no n'esborrarà mai res, ni tan sols si un atacant n'ha pres el control. Ho comprovarem simulant un atac i recuperant l'arxiu esborrat.

En un entorn real, el servidor de còpies es trobaria en un altre edifici o en un altre centre de dades. Aquí el simularem amb una segona màquina virtual al mateix amfitrió, connectada a `debian-raid` per una xarxa interna de VirtualBox.

Al llarg de l'article faràs feina a tres terminals: un a l'amfitrió, una sessió SSH a `debian-raid` i una altra sessió SSH a `debian-backup`, totes dues com a `root`. El text que precedeix cada bloc de comandes indica on s'ha d'executar.

## Clau SSH del client

A `debian-raid`, crea una clau SSH sense contrasenya, perquè les còpies automàtiques no l'hagin de demanar. Com que qualsevol que obtengui la clau privada la podria usar, restringint al servidor `debian-backup` el que s'hi pot fer:

```bash
install -d -m 700 /root/.ssh
ssh-keygen -t ed25519 -N '' -C 'borg@debian-raid' -f /root/.ssh/id_borg
cat /root/.ssh/id_borg.pub
```

Paràmetres usats amb `ssh-keygen`:

* `-t ed25519`: un algorisme de corba el·líptica, ràpid i amb claus curtes.

* `-N ''`: sense contrasenya.

* `-C`: un comentari per identificar la clau al servidor.

* `-f`: un nom propi per a la clau, perquè no es confongui amb la clau personal de `root` ni s'usi per a cap altra connexió.

## Servidor per a les còpies

El servidor de còpies serà una màquina virtual nova, `debian-backup`, amb Debian 13 Trixie. Hi guardarem l'única còpia que hi ha fora de `debian-raid`, i per això també tendrà el sistema protegit amb RAID 1 (si falla un disc, no perdrem la còpia remota). La instal·lació, però, serà més senzilla: arrencarà en mode BIOS, sense particions EFI, i no tendrà cap RAID 5.

Tendrà dos adaptadors de xarxa:

* **Adaptador 1 (NAT):** Li dona accés a Internet, per instal·lar paquets, i ens permet connectar-nos-hi per SSH des de l'amfitrió, amb una regla de redirecció de ports.

* **Adaptador 2 (xarxa interna):** El connecta a una xarxa interna de VirtualBox, `backups`, per on viatjaran les còpies. Una xarxa interna només connecta les màquines virtuals entre elles: ni l'amfitrió ni Internet hi tenen accés. Més endavant hi connectarem també `debian-raid`.

### Creació de la VM

Descarrega, si no la tens, la [imatge ISO d'instal·lació de Debian 13](https://www.debian.org/download) (`netinst`), crea una nova màquina virtual a VirtualBox i, a l'assistent inicial, defineix els paràmetres següents:

1. A la secció **Virtual machine name and operating system**:
   * Posa-li nom: `debian-backup`.
   * Associa-hi la imatge ISO de Debian 13, p. ex., `debian-13.8.0-amd64-netinst.iso`.
   * Desmarca la casella d'autoinstal·lació `Proceed with Unattended Installation`.

2. A la secció **Specify virtual hardware**, atorga-li `1024 MB` de RAM i 2 CPU. **No** marquis la casella `Use EFI`: la màquina virtual arrencarà en mode BIOS.

3. A la secció **Specify virtual hard disk**, selecciona l'opció `Create Virtual Machine Without a Virtual Hard Disk`. Crearem els discos al pas següent.

### Paràmetres de la VM

Abans d'arrencar la instal·lació, configura aquests paràmetres a `Settings`:

1. **Rellotge del sistema:** Ves a `System > Motherboard` i assegura't que la casella `Hardware clock in UTC` està marcada.

2. **Discos del sistema (RAID 1):** Ves a `Storage` i selecciona el controlador `SATA` (assegura't que el tipus sigui `AHCI`). Els 2 ports que té per defecte ja són suficients.
   * Crea dos discos virtuals (VDI) de **8 GB** (reservats dinàmicament), anomenats `debian-backup-0.vdi` i `debian-backup-1.vdi`, i connecta'ls als ports **SATA Port 0** i **SATA Port 1**, respectivament.
   * En seleccionar cadascun dels dos discos a l'arbre d'emmagatzematge, marca la casella `Hot-pluggable` al panell dret.
   * Deixa la unitat òptica amb la ISO de Debian 13 connectada al controlador IDE.

3. **Adaptador 1 i redirecció de ports:** Ves a `Network > Adapter 1` i comprova que `Attached to` té el valor `NAT`. Prem el botó `Port forwarding` i afegeix-hi una regla com la de `debian-raid`, però amb el port 2223 de l'amfitrió, perquè el 2222 ja és ocupat:
   * `Name`: SSH
   * `Protocol`: TCP
   * `Host IP`: `127.0.0.1`
   * `Host port`: 2223
   * `Guest IP`: *deixa-la buida*
   * `Guest port`: 22

4. **Adaptador 2:** Ves a `Network > Adapter 2`, marca la casella `Enable Network Adapter`, selecciona `Internal Network` a `Attached to` i escriu `backups` a `Name`.

Guarda els canvis prement el botó `OK`.

### Instal·lació de Debian

Arrenca la màquina virtual, selecciona **Graphical install** al menú de l'instal·lador i segueix aquests passos:

1. **Select a language:** Tria `English` i prem `Continue`.
2. **Select your location:** Selecciona `Other > Europe > Spain` i prem `Continue`.
3. **Configure locales:** Selecciona `United States - en_US.UTF-8` i prem `Continue`.
4. **Configure the keyboard:** Selecciona `Spanish` i prem `Continue`.
5. **Configure the network:** Com que la màquina té dos adaptadors, l'instal·lador demana quina és la interfície principal. Tria `enp0s3`, la de l'adaptador NAT (la de la xarxa interna la configurarem després de la instal·lació). L'instal·lador configura la xarxa automàticament per [*](DHCP), però volem una adreça IP estàtica, com és habitual en un servidor. Quan et demani el *Hostname*, prem `Go Back` i, al menú que apareix, selecciona `Configure network manually`. Introdueix aleshores:

   * IP address: `10.0.2.15/24`.
   * Gateway: `10.0.2.2`.
   * Name server addresses: `10.0.2.3`.
   * Hostname: `debian-backup`.
   * Domain name: *deixa'l en blanc o posa el de l'aula*

   L'adreça és la mateixa que la de `debian-raid`, però no hi ha cap conflicte. En mode NAT, VirtualBox crea una xarxa privada `10.0.2.0/24` per a cada màquina virtual, aïllada de les altres. En cadascuna, `10.0.2.2` és la porta d'enllaç, `10.0.2.3` és el servidor DNS i el servidor DHCP dona a la màquina l'adreça `10.0.2.15`. Per això totes les màquines en mode NAT reben la mateixa adreça. Aquest aïllament té dues conseqüències:

   * Les màquines virtuals no es poden comunicar entre elles per l'adaptador NAT. Per això connectarem `debian-raid` i `debian-backup` per una xarxa interna.
   * Des de l'amfitrió, només s'hi pot arribar amb una redirecció de ports. Hem deixat buit el camp `Guest IP` de la regla perquè VirtualBox ja sap que la màquina és a `10.0.2.15`. Si li donàssim una altra adreça estàtica, l'hauríem d'indicar en aquest camp.

6. **Set up users and passwords:** No defineixis la contrasenya de `root` i crea el teu usuari estàndard, que serà afegit al grup `sudo` automàticament.
7. **Configure the clock:** Selecciona **Madrid**. L'ajustarem a [*](UTC) un pic iniciat el sistema.

### Particionat i RAID 1

En mode BIOS, el firmware llegeix el carregador d'arrencada del sector d'arrencada (*MBR*) del disc i GRUB s'instal·la directament a cada disc, fora de les particions. Per això no cal cap partició EFI i el **sistema arrel** `/`, que inclou `/boot`, i la memòria `swap` poden anar sencers dins del RAID 1:

| Partició | Disc 1 (`/dev/sda`) | Disc 2 (`/dev/sdb`) | Dispositiu resultant i muntatge |
| --- | --- | --- | --- |
| **1 (7,8 GB)** | `physical volume for RAID` | `physical volume for RAID` | `/dev/md0` → `ext4` muntat a **`/`** *(inclou `/boot`)* |
| **2 (~800 MB)** | `physical volume for RAID` | `physical volume for RAID` | `/dev/md1` → **`swap area`** |

Els repositoris de Borg es desaran a `/srv/borg`, dins del sistema arrel.

En aquest cas, no ajustarem el format d'`ext4` com vàrem fer amb el [disc de còpies]({{< relref "/posts/sysadmin/backup/storage/" >}}) de `debian-raid`, car els repositoris comparteixen el sistema de fitxers amb el sistema operatiu, que té desenes de milers de fitxers petits. A més, ens interessa mantenir la reserva del 5% de l'espai, per si un cas els repositoris de Borg omplen el disc.

> En un servidor de còpies real, els repositoris anirien a uns discos a part, amb un sistema de fitxers ajustat com el de `debian-raid`.

Una vegada arribat al pas **Partition disks** de l'instal·lador, segueix els passos següents:

1. **Particionament manual:** Selecciona `Manual` i prem `Continue`.

2. **Taules de particions:** Fes doble clic sobre **`sda`**, llegeix i accepta l'avís amb `Yes` i prem `Continue`. Repeteix amb **`sdb`**. En mode BIOS, l'instal·lador crea una taula de particions `msdos`, i no [*](GPT) com a `debian-raid`.

3. **Partició per a `/` (7,8 GB) als dos discos:**
   * Doble clic sobre `FREE SPACE` de **`sda`**, selecciona `Create a new partition`, introdueix `7.8 GB` i prem `Continue`. Selecciona `Primary`, després `Beginning` i, finalment, prem sobre `Use as` i selecciona `Physical volume for RAID`. Prem `Done setting up the partition` per tornar al menú anterior.
   * Repeteix exactament el mateix al `FREE SPACE` de **`sdb`**.

4. **Partició per a `swap` (~800 MB) als dos discos:**
   * Doble clic sobre el `FREE SPACE` restant de **`sda`**, selecciona `Create a new partition`, accepta tota la mida restant i prem `Continue`. Selecciona `Primary`, prem sobre `Use as` i selecciona `Physical volume for RAID`. Prem `Done setting up the partition` per tornar al menú anterior.
   * Repeteix exactament el mateix procés a **`sdb`**.

5. **Matrius (*arrays*) RAID 1:**
   * Doble clic a `Configure software RAID`, accepta l'avís amb `Yes` i prem `Continue`.
   * **Primer volum (`md0` per a `/`):** Prem sobre `Create MD device`, selecciona `RAID1`, introdueix `2` (actius), introdueix `0` (*spare*), marca **`/dev/sda1`** i **`/dev/sdb1`** i prem `Continue`.
   * **Segon volum (`md1` per a `swap`):** Prem sobre `Create MD device`, selecciona `RAID1`, introdueix `2` (actius), introdueix `0` (*spare*), marca **`/dev/sda2`** i **`/dev/sdb2`** i prem `Continue`.
   * Selecciona `Finish` i prem `Continue`.

6. **Format i assignació de punts de muntatge als dispositius RAID:**
   * Doble clic a `#1` sota **`RAID1 device #0`**: Prem sobre `Use as`, selecciona `Ext4 journaling file system`, estableix `Mount point` com a **`/ - the root file system`** i prem `Done setting up the partition` per tornar al menú anterior.
   * Doble clic a `#1` sota **`RAID1 device #1`**: Prem sobre `Use as`, selecciona `swap area` i prem `Done setting up the partition` per tornar al menú anterior.

7. **Finalització de la instal·lació:**
   * Doble clic a `Finish partitioning and write changes to disk`, accepta l'avís amb `Yes` i prem `Continue`.
   * A **Software selection**, deixa marcats només `SSH server` i `Standard system utilities`.
   * A **Install the GRUB boot loader**, respon `Yes` i selecciona el primer disc (`/dev/sda`). Després de la instal·lació l'instal·larem també al segon disc.
   * Un cop acabada la instal·lació, usa l'opció de menú `Devices > Optical Drives > Remove disk from virtual drive` de la finestra de la màquina virtual per extreure la ISO de la unitat òptica i reinicia.

### Configuració posterior

Des de l'amfitrió, obre una sessió SSH a `debian-backup` amb el teu usuari i passa a `root`:

```bash
ssh -p 2223 usuari@127.0.0.1
sudo su -
```

Comprova que les dues matrius estan en bon estat, amb els dos discos actius (`[UU]`):

```bash
cat /proc/mdstat
```

Ara cal instal·lar GRUB també al segon disc. Si no ho féssim i fallàs el primer, el sistema seria intacte al RAID 1, però la BIOS no trobaria cap carregador d'arrencada al disc que queda. El paquet `grub-pc` guarda la llista de discos on s'ha d'instal·lar GRUB i la fa servir cada vegada que s'actualitza. La modificarem amb `dpkg-reconfigure`:

```bash
dpkg-reconfigure grub-pc
```

Accepta els paràmetres del nucli que et proposa sense modificar-los i, a la llista `GRUB install devices`, marca els dos discos (`/dev/sda` i `/dev/sdb`, que hi apareixen amb el seu identificador `ata-VBOX_HARDDISK_...`), però no `/dev/md0`. En acceptar, GRUB s'instal·larà a tots dos discos. Comprova que la configuració ha quedat desada:

```bash
debconf-show grub-pc | grep 'install_devices:'
```

Com a `debian-raid`, el servidor de còpies ha de tenir la zona horària UTC, de manera que les hores de les còpies i dels registres de tots dos servidors siguin comparables. Comprova també que el servei `systemd-timesyncd` manté l'hora sincronitzada i actualitza el sistema:

```bash
timedatectl set-timezone UTC
timedatectl status
apt update
apt upgrade
```

Revisa la configuració de xarxa que ha escrit l'instal·lador:

```bash
cat /etc/network/interfaces
```

Ha de ser semblant a la de `debian-raid`, amb la interfície `enp0s3` de l'adaptador NAT:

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

Si et vares equivocar en introduir les dades de xarxa a l'instal·lador, corregeix el fitxer des de la finestra de la màquina virtual i aplica els canvis amb `systemctl restart networking`, com vàrem veure a l'[article de configuració del RAID]({{< relref "/posts/sysadmin/raid/configuration/" >}}).

Configura ara la interfície de la xarxa interna amb una adreça estàtica. Comprova'n el nom abans amb `ip -brief link` (normalment és `enp0s8`):

```bash
cat >> /etc/network/interfaces << 'EOF'

# Internal network for backups
allow-hotplug enp0s8
iface enp0s8 inet static
    address 192.168.100.20/24
EOF

ifup enp0s8
ip -brief address show enp0s8
```

No hi posam cap porta d'enllaç (`gateway`) perquè la sortida a Internet continua essent la de l'adaptador NAT. Amb `ifup enp0s8` activam només la interfície nova, sense tocar `enp0s3`, que és per on va la sessió SSH. Comprova que el fitxer ha quedat bé:

```bash
cat /etc/network/interfaces
```

### Connectar `debian-raid` a la xarxa interna

Falta afegir a `debian-raid` un segon adaptador de xarxa connectat a la mateixa xarxa interna. Com que ja és instal·lada, ho farem amb `VBoxManage`, que només pot modificar una màquina virtual aturada:

1. **Atura `debian-raid`** amb `poweroff` des de la seva sessió SSH.

2. **Afegeix el segon adaptador:** A l'amfitrió, connecta l'adaptador 2 de `debian-raid` a la xarxa interna `backups` i comprova el resultat:
   ```bash
   VBoxManage modifyvm debian-raid --nic2 intnet --intnet2 backups
   VBoxManage showvminfo debian-raid --machinereadable \
     | grep -E '^(nic|intnet)2='
   ```

3. **Arrenca `debian-raid`**, obre-hi una sessió SSH i passa a `root`:
   ```bash
   ssh -p 2222 usuari@127.0.0.1
   sudo su -
   ```

4. **Comprova el reinici:** És el primer reinici des que vàrem crear el RAID 1 de còpies. Comprova que el disc de còpies està muntat, que `md3` està en bon estat i que les variables de Borg s'han carregat soles:
   ```bash
   findmnt /mnt/backups
   cat /proc/mdstat
   echo "$BORG_REPO"
   ```

5. **Configura la interfície nova** amb l'adreça `192.168.100.10/24`, igual que has fet a `debian-backup` (comprova'n el nom abans amb `ip -brief link`):
   ```bash
   cat >> /etc/network/interfaces << 'EOF'

   # Internal network for backups
   allow-hotplug enp0s8
   iface enp0s8 inet static
       address 192.168.100.10/24
   EOF

   ifup enp0s8
   ip -brief address show enp0s8
   ```

   Aquest és un bon moment per revisar l'estat actual del fitxer de configuració de les dues interfícies de xarxa:
   ```bash
   cat /etc/network/interfaces
   ```

6. **Comprova la connectivitat:** Afegeix el nom del servidor de còpies a `/etc/hosts` i fes-li un `ping`:
   ```bash
   echo "192.168.100.20 debian-backup" >> /etc/hosts
   ping -c 3 debian-backup
   ```

## Configuració del servidor

A `debian-backup`, instal·la Borg i crea un usuari de sistema `borg`, que serà el propietari dels repositoris:

```bash
apt install borgbackup
adduser --system --group --home /srv/borg --shell /bin/bash borg
install -d -o borg -g borg -m 700 /srv/borg/repos /srv/borg/.ssh
borg --version
```

Totes dues màquines virtuals tenen Debian 13 i, per tant, la mateixa versió de Borg. L'usuari `borg` necessita un intèrpret vàlid (`/bin/bash`), perquè `sshd` executa l'ordre forçada a través d'ell. Tot i això, com veurem, no podrà obrir cap sessió interactiva.

Ara cal copiar la clau pública del client (`debian-raid`) al servidor (`debian-backup`). La clau pública (`id_borg.pub`) no és secreta, la privada (`id_borg`) sí que ho és i no ha de sortir mai de `debian-raid`:

* A la sessió de `debian-raid`, mostra la clau pública amb `cat /root/.ssh/id_borg.pub` i copia-la.
* A la sessió de `debian-backup`, enganxa-la a la variable `KEY` i afegeix-la a `authorized_keys` amb les restriccions.
* La clau dins d'`authorized_keys`, amb les restriccions a la sessió, formen una única línia dins del fitxer.

```bash
KEY='ssh-ed25519 AAAA... borg@debian-raid'    # El contingut d'id_borg.pub
echo "command=\"borg serve --restrict-to-repository /srv/borg/repos/debian-raid --append-only\",restrict $KEY" \
  >> /srv/borg/.ssh/authorized_keys

chown borg:borg /srv/borg/.ssh/authorized_keys
chmod 600 /srv/borg/.ssh/authorized_keys

cat /srv/borg/.ssh/authorized_keys
```

On:

* `command="borg serve ..."`: amb aquesta clau, l'únic que es pot executar és `borg serve`, sigui quina sigui l'ordre que demani el client.

* `--restrict-to-repository`: només dona accés a aquest repositori.

* `--append-only`: el client pot afegir arxius, però el servidor no esborrarà mai les dades que ja hi ha.

* `restrict`: desactiva la redirecció de ports, el reenviament de l'agent i de les X11, i l'assignació de terminal.

## Configuració del client

A `debian-raid`, indica a SSH quin usuari i quina clau ha d'usar per connectar-se al servidor de còpies:

```bash
cat >> /root/.ssh/config << 'EOF'
Host debian-backup
    User borg
    IdentityFile /root/.ssh/id_borg
    IdentitiesOnly yes
EOF

chmod 600 /root/.ssh/config
```

`IdentitiesOnly yes` fa que SSH només provi la clau indicada, i no les altres que pugui tenir `root`.

Afegeix l'URL del repositori remot al fitxer de variables de Borg, perquè també es carregui a cada sessió i el pugui usar l'script de còpia de l'[article sobre automatització]({{< relref "/posts/sysadmin/backup/automation/" >}}). Torna a carregar el fitxer i comprova que les tres variables hi són:

```bash
echo 'export REMOTE_REPO=ssh://debian-backup/srv/borg/repos/debian-raid' \
  >> /root/.config/borg/env
source /root/.config/borg/env

env | grep -E '^(BORG_|REMOTE_REPO)'
```

{{< alert icon="lightbulb" >}}
Per revisar que el bolcat existent sigui una versió sense compressió, podem usar la següent comanda `pg_restore --list /mnt/backups/postgresql/employees.dump | awk '/Compression/ {print $2, $3}'`.
{{< /alert >}}

Ja podem inicialitzar el repositori, exportar-ne la clau i fer la primera còpia:

```bash
borg init --encryption=repokey-blake2 "$REMOTE_REPO"
borg key export "$REMOTE_REPO" /root/borg-key-remote.txt

borg create --stats --compression zstd,3 \
     "$REMOTE_REPO::{hostname}-{now:%Y-%m-%dT%H:%M:%S}" \
     /etc /srv /mnt/backups/postgresql

borg list "$REMOTE_REPO"
```

> La primera connexió et demanarà que acceptis la clau del servidor apartir de la seva emprempta.

Guarda també la clau `borg-key-remote.txt` fora de la màquina virtual, com vàrem fer amb la del [repositori local]({{< relref "/posts/sysadmin/backup/borg/" >}}). Per simplificar, aquest repositori usa la mateixa contrasenya que el local (`BORG_PASSCOMMAND`).

Fixa't que hem copiat el bolcat de PostgreSQL de la darrera còpia local. En un entorn real, primer es tornaria a fer el bolcat, com farà l'script de l'[article sobre automatització]({{< relref "/posts/sysadmin/backup/automation/" >}}).

Comprova, finalment, que la clau SSH no permeti obrir una sessió al servidor:

```bash
ssh debian-backup
```

SSH avisa que no s'ha pogut assignar un terminal (`PTY allocation request failed`) i, en lloc d'un intèrpret, s'executa `borg serve`, que espera ordres de Borg. Surt amb `Ctrl+C`.

## Comprovar el mode append-only

Imagina que un atacant ha pres el control de `debian-raid` i vol esborrar les còpies remotes. A `debian-raid`, anota primer l'identificador del repositori, que necessitarem més endavant, i després esborra l'arxiu més antic, simulant aquest actor maliciós:

```bash
ID=$(borg info "$REMOTE_REPO" | awk '/Repository ID/ {print $3}')
echo "$ID"

FIRST=$(borg list --short --first 1 "$REMOTE_REPO")
echo "$FIRST"

borg delete "$REMOTE_REPO::$FIRST"
borg list "$REMOTE_REPO"
```

Des del client, sembla que l'arxiu s'ha esborrat. Però el servidor no ha esborrat res: s'ha limitat a afegir una transacció nova que marca l'arxiu com a eliminat.

A `debian-backup`, mira el registre de transaccions del repositori i els segments de dades:

```bash
cd /srv/borg/repos/debian-raid
cat transactions
ls -v data/0
```

Cada línia del fitxer `transactions` correspon a una operació que ha modificat el repositori. El número de cada transacció és el del darrer segment que va escriure. Si has seguit l'article, n'hi haurà dues, la de la primera còpia i la del `delete`, semblants a aquestes (els números i les hores poden ser diferents):

```text
transaction 5, UTC time 2026-12-18T17:52:59.061116
transaction 9, UTC time 2026-12-18T17:53:00.695899
```

Per desfer el `delete`, tornarem a l'estat de la transacció anterior, la de la còpia, que és la penúltima línia del fitxer (la `5` de l'exemple).

Abans, però, fem una còpia del repositori, com recomana la documentació de Borg. Amb `-l`, `cp` no copia el contingut dels fitxers, sinó que crea enllaços durs: dos noms per a les mateixes dades. Així, la còpia no ocupa espai i, quan esborrem un segment de l'original, la còpia el conserva. Si t'equivoques de número, podràs tornar a començar.

```bash
cp -al /srv/borg/repos/debian-raid /srv/borg/repos/debian-raid.bak
```

Esborram els segments posteriors a la transacció `N` i els fitxers d'índex, que Borg reconstruirà.

```bash
# N conté la penúltima línia de la llista de transaccions,
# és a dir, la còpia de seguretat, no l'esborrat.
N=5
for s in data/0/*
do
  [ "$(basename "$s")" -gt "$N" ] && rm -v "$s"
done
rm -v index.* hints.* integrity.*
```

Al client, la memòria cau de Borg recorda un estat del repositori més nou que el real. Borg ho detecta i no ens deixa fer-hi feina, perquè podria ser un atac que intenta fer passar un repositori antic pel bo. A `debian-raid`, esborra la memòria cau i la informació de seguretat d'aquest repositori i torna a llistar-ne els arxius:

```bash
rm -rf /root/.cache/borg/"$ID" /root/.config/borg/security/"$ID"
borg list "$REMOTE_REPO"
```

L'arxiu esborrat torna a ser-hi. Ja podem esborrar la còpia del repositori a `debian-backup`:

```bash
rm -rf /srv/borg/repos/debian-raid.bak
```

Aquest és el valor del mode *append-only*: encara que el client estigui compromès, l'historial de còpies es pot recuperar. La contrapartida és que `prune` i `compact` no alliberen espai en aquest repositori. Aquest manteniment s'ha de fer des d'una màquina de confiança, amb una clau sense `--append-only`.

> Una alternativa a una segona màquina virtual és usar un servei d'allotjament de repositoris de Borg, com [BorgBase](https://www.borgbase.com/), que ofereix 10 GB gratuïts. Cada clau SSH s'assigna a un repositori amb accés complet (*full access*) o només per afegir dades (*append-only access*). Per a fer l'exercici usant aquest servei, inicialitza el repositori amb accés complet i, tot seguit, restringeix la clau al mode *append-only*.
>
> En aquest cas, `REMOTE_REPO` és l'URL que et dona BorgBase, de la forma `ssh://xxxxxxxx@xxxxxxxx.repo.borgbase.com/./repo`, i a `/root/.ssh/config` hi has d'afegir una entrada `Host *.repo.borgbase.com` amb la mateixa clau.

Amb aquesta còpia, `debian-raid` ja segueix l'estratègia 3-2-1: les dades originals al RAID 5, la còpia local al RAID 1 de còpies, en un suport diferent, i la còpia remota a `debian-backup`, fora del servidor i immutable. A l'[article següent]({{< relref "/posts/sysadmin/backup/offline/" >}}) hi afegirem una còpia fora de línia, en un pendrive.
