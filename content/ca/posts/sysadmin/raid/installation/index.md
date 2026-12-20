---
title: "Instal·lació de Debian 13 amb RAID 1"
date: 2026-12-04
lastmod: 2026-12-20
description: "Preparació d'una màquina virtual UEFI a VirtualBox i instal·lació de Debian 13 Trixie amb el sistema arrel i la memòria d'intercanvi protegits en RAID 1"
summary: "Instal·lació de Debian 13 Trixie en mode UEFI amb el sistema arrel i la memòria d'intercanvi en RAID 1"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "uefi", "virtualbox"]
series: ["RAID"]
series_order: 2
weight: 20
slug: installacio
---

En aquest article posarem en pràctica un [*](RAID) per programari, que a Linux gestiona el subsistema MD (*multiple devices*) del nucli i administram amb l'eina `mdadm`.

Instal·larem un servidor Debian 13 Trixie en mode [*](UEFI) amb el sistema arrel i la memòria d'intercanvi protegits amb RAID 1, l'ampliarem en calent (*hot-plug*) amb 4 discos en RAID 5 formatats amb [*](XFS) i muntats a `/mnt/data` per allotjar-hi PostgreSQL 17, i simularem fallades de disc i la seva recuperació a ambdues matrius.

Suposarem VirtualBox en anglès ja instal·lat. Usarem l'anglès com a idioma d'instal·lació i configurarem el rellotge del sistema i la zona horària amb [*](UTC).

Als exemples que mostren una comanda i la seva sortida, la comanda va precedida de `>` quan s'executa a l'amfitrió (el teu ordinador) i de `~#` quan s'executa a la màquina virtual. Els blocs que només contenen comandes no duen *prompt*, perquè les puguis copiar directament: el text que els precedeix indica on s'han d'executar.

## La màquina virtual

### Assistent de creació

Crea una nova màquina virtual a VirtualBox. A l'assistent inicial, aprofita per a definir els següents paràmetres:

1. A la secció **Virtual machine name and operating system**, estableix:
   * Posa-li nom, p. ex., `debian-raid`.
   * Associa la imatge ISO d'instal·lació Debian 13 [prèviament descarregada](https://www.debian.org/download), p. ex., `debian-13.8.0-amd64-netinst.iso`.
   * Desmarca la casella d'autoinstal·lació `Proceed with Unattended Installation`.

2. A la secció **Specify virtual hardware**, atorga-li `2048 MB` de RAM, 4 o més CPU i marca la casella `Use EFI`.

3. A la secció **Specify virtual hard disk**, selecciona l'opció `Create Virtual Machine Without a Virtual Hard Disk`.

### Paràmetres

Abans d'arrencar la instal·lació, configura aquests paràmetres a la màquina virtual:

1. **Rellotge del sistema:** Volem que tots els nostres servidors usin Coordinated Universal Time, començant pel rellotge de la placa base.
   * Ves a `Settings > System > Motherboard` i assegura't que la casella `Hardware clock in UTC` està marcada.

2. **Mode d'arrencada (UEFI):** Usarem Unified Extensible Firmware Interface, el substitut modern de la tradicional [*](BIOS).
   * Ves a `Settings > System > Motherboard` i comprova que la casella `UEFI` està marcada. Si a l'assistent de creació vas marcar l'opció `Use EFI`, ja ho estarà.

3. **Controlador d'emmagatzematge i ports:** Augmentarem el número de ports per poder connectar més de dos discos durs virtuals.
   * Ves a `Settings > Storage` i selecciona el controlador `SATA` (assegura't que el tipus sigui `AHCI`).
   * Canvia el valor de `Port Count` de `2` a **`10`** (usarem els ports `0` i `1` per al RAID 1 del sistema operatiu i els ports `2` al `5` per al RAID 5, i en sobraran quatre per a la sèrie de [còpies de seguretat]({{< relref "/posts/sysadmin/backup/" >}})).

4. **Discos inicials del sistema (RAID 1):** Afegirem dos discos al controlador existent, on muntarem un RAID 1 durant la instal·lació del sistema operatiu.
   * Crea dos discos virtuals (VDI) de **4 GB** (reservats dinàmicament), anomenats `debian-raid-0.vdi` i `debian-raid-1.vdi`, i connecta'ls als ports **SATA Port 0** i **SATA Port 1**, respectivament.
   * En seleccionar cadascun dels dos discos a l'arbre d'emmagatzematge, marca la casella `Hot-pluggable` al panell dret.
   * Deixa la unitat òptica amb la ISO de Debian 13 connectada al controlador IDE.

5. **Audio:** Desactiva l'àudio desmarcant la casella `Enable Audio` de la secció `Settings > Audio`, car no l'hem de menester per res.

6. **Controlador USB:** Usarem el controlador USB 3.0, que també accepta dispositius USB 2.0 i 1.1, perquè a la sèrie de [còpies de seguretat]({{< relref "/posts/sysadmin/backup/" >}}) hi connectarem un pendrive. VirtualBox activa per defecte el controlador USB 2.0, però no pot connectar-hi un pendrive USB 3.0 endollat a un port USB 3.0 de l'amfitrió.
   * Ves a `Settings > USB`, comprova que la casella `Enable USB Controller` està marcada i selecciona l'opció `USB 3.0 (xHCI) Controller`.

7. **Port forwarding:** Afegirem una regla de redirecció de ports per a poder connectar-nos a la màquina virtual des del nostre portàtil a través de SSH.
   * Ves a `Settings > Network > Adapter 1` i assegura't que `Attached to` tengui el valor `NAT` (Network Address Translation).
   * Prem el botó `Port forwarding` i, a la pantalla que s'obri, afegeix una nova regla amb els següents valors:
     * `Name`: SSH
     * `Protocol`: TCP
     * `Host IP`: `127.0.0.1`
     * `Host port`: 2222
     * `Guest IP`: *deixa-la buida*
     * `Guest port`: 22

Guarda els canvis prement el botó `OK`.

### Guest additions

Finalment, hem de verificar que, al nostre ordinador o portàtil (a l'amfitrió), tenim la imatge ISO de les *VirtualBox Guest Additions*, que instal·larem a l'[article següent]({{< relref "/posts/sysadmin/raid/configuration/" >}}). On es troba depèn de l'origen de la instal·lació de VirtualBox:

* **Paquets de la distribució:** la ISO es distribueix en un paquet a part, `virtualbox-guest-additions-iso`, que hem d'instal·lar:
  ```bash
  sudo apt install virtualbox-guest-additions-iso
  ```
  Pots veure l'arxiu a `/usr/share/virtualbox/VBoxGuestAdditions.iso`.

* **Paquets d'Oracle:** la ISO ja ve inclosa amb VirtualBox i no cal instal·lar res més.

Si no saps d'on prové la teva instal·lació de VirtualBox, consulta quin paquet ha instal·lat la comanda `VBoxManage`:

```bash
> dpkg -S "$(command -v VBoxManage)"
virtualbox: /usr/bin/VBoxManage
```

Si el paquet es diu `virtualbox`, prové de la distribució. Sinó, prové d'Oracle.

## Configuració inicial

Arrenca la màquina virtual, selecciona **Graphical install** al menú de [*](GRUB) i segueix aquests passos:

1. **Select a language:** Tria `English` i prem `Continue`.
2. **Select your location:** Selecciona `Other > Europe > Spain` i prem `Continue`.
3. **Configure locales:** Selecciona `United States - en_US.UTF-8` i prem `Continue`.
4. **Configure the keyboard:** Selecciona `Spanish` i prem `Continue`.
5. **Configure the network:** L'instal·lador intenta configurar la xarxa automàticament per [*](DHCP) i, com que la xarxa NAT de VirtualBox en té, ho aconsegueix sense demanar-nos res. Nosaltres, però, volem una adreça IP estàtica, com és habitual en un servidor. Quan l'instal·lador et demani el *Hostname*, prem `Go Back` i, al menú que apareix, selecciona `Configure network manually`. Aleshores, introdueix:
   * IP address: `10.0.2.15/24`.
   * Gateway: `10.0.2.2`.
   * Name server addresses: `10.0.2.3`.
   * Hostname: `debian-raid`.
   * Domain name: *deixa'l en blanc o posa el de l'aula*

   L'adreça `10.0.2.15` és la mateixa que el servidor DHCP de VirtualBox dona a la màquina. Així, la regla de redirecció de ports que hem creat abans, amb el camp `Guest IP` buit, continuarà funcionant. Si en posàssim una altra, l'hauríem d'indicar en aquell camp.
6. **Set up users and passwords:** No defineixis la contrasenya de `root` i crea el teu usuari estàndard, que serà afegit al grup `sudo` automàticament.
7. **Configure the clock:** Selecciona **Madrid**. L'ajustarem a UTC un pic iniciat el sistema.

## Esquema de particions

En mode **UEFI**, el firmware no pot arrencar des d'un volum RAID. Per tant, deixarem fora del RAID una petita partició **EFI System Partition** (`/boot/efi`) a cada disc, mentre que el **sistema arrel** `/`, que inclou `/boot`, i la memòria `swap` aniran protegits dins del RAID 1.

| Partició | Tamany  | Disc 1 (`/dev/sda`)        | Disc 2 (`/dev/sdb`)              | Dispositiu resultant i muntatge     |
| :------: | ------- | :------------------------- | :------------------------------- | :---------------------------------- |
| 1        | 512 MB  | `EFI System Partition`     | `EFI System Partition` (reserva) | `/boot/efi` (només una de les dues) |
| 2        | 3.0 GB  | `physical volume for RAID` | `physical volume for RAID`       | `/dev/md0` → `ext4` muntat a `/`    |
| 3        | ~750 MB | `physical volume for RAID` | `physical volume for RAID`       | `/dev/md1` → `swap area`            |

Només una de les dues particions EFI estarà muntada a `/boot/efi`. A l'[article següent]({{< relref "/posts/sysadmin/raid/configuration/" >}}) en copiarem el contingut a l'altra perquè el servidor pugui arrencar des de qualsevol dels dos discos.

> En cas d'arrencada BIOS (*legacy*), no cal crear la partició EFI de 512 MB, només les dues particions `physical volume for RAID` a cada disc i instal·lar GRUB a tots dos discos al final.

## Configuració del RAID

Una vegada arribat al pas **Partition disks** de l'instal·lador, segueix els passos següents:

1. **Particionament manual:** Selecciona `Manual` i prem `Continue`.

2. **Taules de particions ([*](GPT)):** Fes doble clic sobre **`sda`**, llegeix i accepta l'avís amb `Yes` i prem `Continue`. Repeteix amb **`sdb`**.

3. **Partició EFI (512 MB) a tots dos discos:**
   * Doble clic sobre `FREE SPACE` de **`sda`**, selecciona `Create a new partition`, introdueix `512 MB` i prem `Continue`. Selecciona `Beginning` i, després, prem sobre `Use as` i selecciona `EFI System Partition`. Finalment, prem `Done setting up the partition` per tornar al menú anterior.
   * Repeteix exactament el mateix al `FREE SPACE` de **`sdb`**.

4. **Partició per a `/` (3.0 GB) als dos discos:**
   * Doble clic sobre `FREE SPACE` de **`sda`**, selecciona `Create a new partition`, introdueix `3.0 GB` i prem `Continue`. Selecciona `Beginning` i, després, prem sobre `Use as` i selecciona `Physical volume for RAID`. Finalment, prem `Done setting up the partition` per tornar al menú anterior.
   * Repeteix exactament el mateix al `FREE SPACE` de **`sdb`**.

5. **Partició per a `swap` (~750 MB) als dos discos:**
   * Doble clic sobre el `FREE SPACE` restant de **`sda`**, selecciona `Create a new partition`, accepta tota la mida restant i prem `Continue`. Prem sobre `Use as` i selecciona `Physical volume for RAID`. Finalment, prem `Done setting up the partition` per tornar al menú anterior.
   * Repeteix exactament el mateix procés a **`sdb`**.

6. **Matrius (*arrays*) RAID 1:**
   * Doble clic a `Configure software RAID`, accepta l'avís amb `Yes` i prem `Continue`.
   * **Primer volum (`md0` per a `/`):** Prem sobre `Create MD device`, selecciona `RAID1`, introdueix `2` (actius), introdueix `0` (*spare*), marca **`/dev/sda2`** i **`/dev/sdb2`** i prem `Continue`.
   * **Segon volum (`md1` per a `swap`):** Prem sobre `Create MD device`, selecciona `RAID1`, introdueix `2` (actius), introdueix `0` (*spare*), marca **`/dev/sda3`** i **`/dev/sdb3`** i prem `Continue`.
   * Selecciona `Finish` i prem `Continue`.

7. **Format i assignació de punts de muntatge als dispositius RAID:**
   * Doble clic a `#1` sota **`RAID1 device #0`**: Prem sobre `Use as`, selecciona `Ext4 journaling file system`, estableix `Mount point` com a **`/ - the root file system`** i prem `Done setting up the partition` per tornar al menú anterior.
   * Doble clic a `#1` sota **`RAID1 device #1`**: Prem sobre `Use as`, selecciona `swap area` i prem `Done setting up the partition` per a tornar al menú anterior.

8. **Finalització de la instal·lació:**
   * Doble clic a `Finish partitioning and write changes to disk`, accepta l'avís amb `Yes` i prem `Continue`.
   * A **Software selection**, deixa marcats només `SSH server` i `Standard system utilities`.
   * Un cop acabada la instal·lació, usa l'opció de menú `Devices > Optical Drives > Remove disk from virtual drive` de la finestra de la VM per extreure la ISO de la unitat òptica i reinicia.
