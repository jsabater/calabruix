---
title: "Còpies de seguretat amb Debian"
date: 2026-12-08
lastmod: 2026-12-20
description: "Estratègia, tipus de còpia, restauració i automatització de còpies de seguretat amb tar i BorgBackup a Debian 13 Trixie"
summary: "Estratègia, tipus de còpia, restauració i automatització de còpies de seguretat amb tar i BorgBackup a Debian 13 Trixie"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "tar", "postgresql", "ssh", "systemd", "virtualbox"]
---

Aquesta secció inclou apunts de classe de l'assignatura Implantació de Sistemes Operatius del primer curs del [*](CFGS) en Administració de Sistemes Informàtics i Xarxes al [*](CIFP) [Francesc de Borja Moll](https://cifpfbmoll.eu/) de Palma.

Aquesta sèrie d'articles introdueix les còpies de seguretat (*backups*) a Linux des d'una perspectiva eminentment pràctica. Després d'una introducció teòrica als conceptes, als tipus de còpia i a l'estratègia 3-2-1, protegirem les dades d'un servidor Debian 13 Trixie: prepararem un RAID 1 dedicat a les còpies, farem còpies completes, incrementals i diferencials amb `tar`, còpies deduplicades i xifrades amb BorgBackup, simularem un desastre i restaurarem les dades, enviarem una còpia a un segon servidor per [*](SSH) en mode *append-only*, en farem una altra fora de línia en un pendrive i ho automatitzarem tot amb un *timer* de systemd.

La part pràctica continua on acaba la sèrie [RAID amb Debian]({{< relref "/posts/sysadmin/raid/" >}}): parteix de la mateixa màquina virtual de VirtualBox, amb el sistema en RAID 1, i PostgreSQL 17 damunt un RAID 5. Els articles pràctics s'han de seguir en ordre, car cadascun parteix de l'estat en què ha quedat el servidor a l'anterior.

Necessitaràs un pendrive el contingut del qual es pugui esborrar. A més, si l'amfitrió és Linux, el teu usuari ha de pertànyer al grup `vboxusers`. Ho pots comprovar al terminal de l'amfitrió amb `id -nG`. Si `vboxusers` no hi surt, afegeix-t'hi amb `sudo usermod -aG vboxusers "$USER"` i torna a iniciar la sessió.

La màquina virtual `debian-raid` també ha de tenir el controlador USB 3.0 (xHCI), com vàrem indicar a l'[article d'instal·lació]({{< relref "/posts/sysadmin/raid/installation" >}}).

## Continguts de la sèrie

1. [Introducció a les còpies de seguretat]({{< relref "/posts/sysadmin/backup/introduction/" >}}): Per què un RAID no és una còpia de seguretat, diferències entre còpia, sincronització, instantània i arxivat, [*](RPO) i [*](RTO), còpies completes, diferencials i incrementals, deduplicació, còpies de bases de dades, estratègia 3-2-1, retenció, seguretat i eines.
2. [Un RAID 1 per a les còpies]({{< relref "/posts/sysadmin/backup/storage/" >}}): Connexió de dos discos en calent, creació d'un RAID 1 dedicat a les còpies, un sistema de fitxers `ext4` adaptat a un repositori de Borg, muntatge i instal·lació de BorgBackup.
3. [Còpies completes, incrementals i diferencials amb tar]({{< relref "/posts/sysadmin/backup/tar/" >}}): Còpies incrementals amb `--listed-incremental`, una còpia diferencial, restauració de la cadena de còpies i conseqüències de perdre'n una.
4. [Còpies deduplicades amb Borg]({{< relref "/posts/sysadmin/backup/borg/" >}}): Repositori xifrat, gestió de la contrasenya i de la clau, bolcats de PostgreSQL, primeres còpies i comprovació de per què un bolcat comprimit no es pot deduplicar.
5. [Restauració, proves i retenció]({{< relref "/posts/sysadmin/backup/restore/" >}}): Restauració d'una base de dades esborrada i d'un fitxer antic, prova de restauració completa, mesura de l'RTO i política de retenció.
6. [Còpia remota en mode append-only]({{< relref "/posts/sysadmin/backup/remote/" >}}): Un segon servidor en una xarxa interna, una clau SSH restringida a `borg serve`, la tercera còpia, i la recuperació d'un arxiu esborrat per un atacant.
7. [Còpia fora de línia en un pendrive]({{< relref "/posts/sysadmin/backup/offline/" >}}): Connexió d'un pendrive a la màquina virtual, preparació del dispositiu, un repositori de Borg independent amb retenció setmanal, desconnexió segura i com s'organitza en un entorn de producció.
8. [Automatització amb un timer de systemd]({{< relref "/posts/sysadmin/backup/automation/" >}}): Un script de còpia, un servei `oneshot` i un *timer* diari, amb prioritat baixa i dependència del disc de còpies.
