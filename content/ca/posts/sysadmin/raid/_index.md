---
title: "RAID amb Debian"
date: 2026-12-04
lastmod: 2026-12-04
description: "Desplegament, gestió i recuperació de RAID 1 i RAID 5 per programari amb mdadm a Debian 13 Trixie"
summary: "Desplegament, gestió i recuperació de RAID 1 i RAID 5 per programari amb mdadm a Debian 13 Trixie"
categories: ["teaching"]
tags: ["sysadmin", "debian", "raid", "mdadm", "uefi", "xfs", "postgresql", "virtualbox"]
---

Aquesta secció inclou apunts de classe de l'assignatura Implantació de Sistemes Operatius del primer curs del [*](CFGS) en Administració de Sistemes Informàtics i Xarxes al [*](CIFP) [Francesc de Borja Moll](https://cifpfbmoll.eu/) de Palma.

Aquesta sèrie d'articles introdueix el [*](RAID) per programari a Linux amb `mdadm` des d'una perspectiva eminentment pràctica. Després d'una introducció teòrica als nivells de RAID i a les seves implementacions, instal·larem un servidor Debian 13 Trixie en mode [*](UEFI) amb el sistema arrel i la memòria d'intercanvi protegits en RAID 1, l'ampliarem en calent (*hot-plug*) amb 4 discos en RAID 5 formatats amb [*](XFS) per allotjar-hi PostgreSQL 17, i simularem fallades de disc i la seva recuperació a ambdues matrius, comprovant que el servei no s'atura i que no es perd cap dada.

La part pràctica es fa amb una màquina virtual de VirtualBox, la qual cosa permet afegir, retirar i substituir discos amb la màquina en marxa, tal com es faria en un servidor físic amb badies extraïbles. Els articles pràctics s'han de seguir en ordre, car cadascun parteix de l'estat en què ha quedat el servidor a l'anterior.

## Continguts de la sèrie

1. [Introducció al RAID]({{< relref "/posts/sysadmin/raid/introduction/" >}}): Objectius del RAID, tècniques bàsiques (bandes, mirall i paritat), nivells 0, 1, 5, 6 i 10, nivells combinats i JBOD, penalització d'escriptura, discos de reserva i RAID per maquinari, per firmware i per programari.
2. [Instal·lació de Debian 13 amb RAID 1]({{< relref "/posts/sysadmin/raid/installation/" >}}): Preparació de la màquina virtual a VirtualBox, configuració de l'instal·lador, esquema de particions per a UEFI i creació del RAID 1 per al sistema arrel i la memòria d'intercanvi.
3. [Configuració post-instal·lació del servidor]({{< relref "/posts/sysadmin/raid/configuration/" >}}): Accés per SSH, verificació de la xarxa, de l'arrencada UEFI i de l'estat de les matrius, zona horària, repositoris, *VirtualBox Guest Additions* i còpia de la partició EFI a l'altre disc.
4. [RAID 5 amb XFS per a PostgreSQL]({{< relref "/posts/sysadmin/raid/raid5/" >}}): Connexió de discos en calent, creació del RAID 5, formateig amb XFS i blocs de 8 KB, muntatge persistent i trasllat de les dades de PostgreSQL. Fonament teòric de l'alineació entre capes d'emmagatzematge.
5. [Fallada i recuperació del RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}): Identificació persistent dels discos, protecció de la partició EFI, retirada i substitució en calent d'un disc del sistema, clonació de la taula [*](GPT) i reconstrucció de les matrius.
6. [Fallada i recuperació del RAID 5]({{< relref "/posts/sysadmin/raid/raid5-recovery/" >}}): Càrrega de dades de prova, verificació de la integritat en mode degradat, substitució del disc avariat, reconstrucció i verificació de la paritat.
