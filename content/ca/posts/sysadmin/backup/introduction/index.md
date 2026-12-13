---
title: "Introducció a les còpies de seguretat"
date: 2026-12-08
lastmod: 2026-12-08
description: "Per què un RAID no és una còpia de seguretat, còpia, sincronització, instantània i arxivat, RPO i RTO, còpies completes, diferencials i incrementals, deduplicació, còpies de bases de dades, estratègia 3-2-1, retenció, seguretat i eines"
summary: "Conceptes, tipus de còpia, deduplicació, estratègia 3-2-1, retenció, seguretat i eines de còpia de seguretat"
categories: ["teaching"]
tags: ["sysadmin", "backup", "borg", "tar", "postgresql"]
series: ["Còpies de seguretat"]
series_order: 1
weight: 10
slug: introduccio
---

En aquest article veurem per què un [*](RAID) no és una còpia de seguretat (*backup*), en què es diferencia una còpia d'altres maneres de protegir les dades, com es mesura què necessita el negoci, quins tipus de còpia hi ha, com s'organitzen les còpies amb l'estratègia 3-2-1 i com es conserven, es protegeixen i es verifiquen.

A la resta de la sèrie ho posarem en pràctica, usant `tar` i BorgBackup, al mateix servidor Debian 13 Trixie que vàrem configurar a la sèrie [RAID amb Debian]({{< relref "/posts/sysadmin/raid/" >}}), on vàrem muntar matrius RAID 1 i RAID 5.

## RAID vs. backup

Un RAID escriu cada canvi a tots els discos de la matriu a l'instant. Això és just el que volem quan falla un disc, però també vol dir que qualsevol error es replica immediatament:

* **Error humà:** Un `rm -rf` al directori equivocat, un `DROP TABLE` a la base de dades o un fitxer sobreescrit amb una versió antiga.
* **Errors de programari:** Una actualització que falla a mitges o una aplicació que corromp les seves pròpies dades.
* **Atacs:** Un programari de segrest (*ransomware*) que xifra els fitxers o un atacant que esborra les dades i, si les troba, també les còpies.
* **Maquinari:** Més discos avariats dels que la matriu pot tolerar, una controladora defectuosa o corrupció silenciosa de les dades.
* **Desastres físics i robatoris:** Un incendi, una inundació, una sobretensió o el robatori del servidor afecten tots els discos alhora.

El RAID proporciona **disponibilitat**, és a dir, el servei continua funcionant malgrat la fallada d'un disc, mentre que les còpies de seguretat proporcionen **recuperabilitat**, és a dir, permeten tornar a un estat anterior de les dades. Són mesures complementàries.

## Eines de protecció

Hi ha diverses eines per protegir dades, que resolen problemes diferents. Una bona estratègia passa per combinar-les:

| Eina | Què fa | Punts forts | Limitacions |
| --- | --- | --- | --- |
| **Còpia de seguretat** | Guarda versions independents de les dades en un altre suport. | Permet tornar a qualsevol de les versions guardades. És independent de l'original. | Necessita espai, temps i una gestió (retenció, proves). |
| **Sincronització** (`rsync`, pCloud, Dropbox, Nextcloud) | Manté dues ubicacions idèntiques. | És ràpida, perquè només transfereix les diferències. Les dades estan sempre al dia i disponibles a diversos llocs. És ideal per a migracions. | Replica també els esborrats i els errors. Sense versions, no permet tornar enrere. |
| **Instantània** (LVM, Btrfs, ZFS, VirtualBox) | Congela l'estat d'un volum en un instant, gràcies a la còpia en escriptura ([*](CoW)). | Es fa en segons i sense aturar el servei. És perfecta abans d'una actualització i per fer una còpia coherent d'un sistema en marxa. | Viu al mateix suport que les dades: si es perd el disc o el servidor, també es perd. Si se n'acumulen moltes, el rendiment pot baixar. |
| **Arxivat** | Mou dades que ja no s'usen a un emmagatzematge més barat per conservar-les molt de temps. | Allibera espai i permet complir obligacions legals de conservació. | No protegeix les dades que es fan servir cada dia. |

Algunes eines combinen aquestes idees. Per exemple, Dropbox, pCloud  i Nextcloud guarden un historial de versions durant un temps, i `rsnapshot` converteix `rsync` en un sistema de còpies amb versions. Un patró molt habitual és fer una instantània, copiar-ne el contingut amb una eina de còpies i eliminar-la: així es combina la coherència de la instantània amb la independència de la còpia.

## RPO i RTO

Abans de triar eines, cal saber què necessita el negoci. Hi ha dos objectius que ho resumeixen:

* **[*](RPO) (*Recovery Point Objective*):** Quantes dades podem permetre'ns perdre, mesurat en temps. Si l'RPO és d'un dia, n'hi ha prou amb una còpia diària. Si és de cinc minuts, calen còpies molt freqüents o replicació contínua.

* **[*](RTO) (*Recovery Time Objective*):** Quant de temps pot estar aturat el servei fins que tornem a funcionar. Inclou detectar el problema, decidir què es fa, restaurar i comprovar que tot és correcte.

La figura següent situa tots dos objectius en una línia de temps: l'RPO va de la darrera còpia a l'incident, i l'RTO, de l'incident fins que el servei torna a funcionar.

![RPO i RTO en una línia de temps](rpo-rto.svg)

Una botiga en línia pot tenir un RPO de pocs minuts i un RTO d'una hora. Una carpeta de documents d'un departament pot acceptar un RPO d'un dia i un RTO de mig matí. Com més petits són tots dos, més cara és la solució.

## Tipus de còpia

Segons què copien, distingim tres tipus de còpia:

* **Còpia completa** (*full*): Copia totes les dades seleccionades. És la més senzilla de restaurar, però la més lenta i la que ocupa més espai.

* **Còpia diferencial:** Copia tot el que ha canviat des de la **darrera còpia completa**. Cada dia ocupa una mica més que l'anterior.

* **Còpia incremental:** Copia només el que ha canviat des de la **darrera còpia de qualsevol tipus**. És la més ràpida i petita, però per restaurar cal tota la cadena.

| | Completa | Diferencial | Incremental |
| --- | --- | --- | --- |
| Què copia | Tot | Canvis des de la darrera completa | Canvis des de la darrera còpia |
| Temps i espai de cada còpia | Molt | Creix cada dia | Poc |
| Què cal per restaurar | Una còpia | La completa i la darrera diferencial | La completa i totes les incrementals, en ordre |
| Punt feble | Cost | L'espai creix fins a la completa següent | Si se'n perd una, les posteriors no serveixen |

La figura següent compara les tres maneres d'organitzar les còpies d'una setmana que comença en diumenge, i quantes còpies cal recuperar en cada cas per tornar a l'estat de dijous:

![Còpia completa diària, completa més diferencials i completa més incrementals al llarg d'una setmana](tipus-copies-setmana.svg)

Per saber què ha canviat, les eines comparen dates de modificació, guarden una llista de l'estat anterior o, a Windows, usen l'atribut d'arxiu (*archive bit*) dels fitxers.

> El nombre de còpies diferencials o incrementals entre dues completes no és fix: depèn de la natura del negoci i de les dades. Hi influeixen el volum que canvia cada dia, l'RPO i l'RTO acordats, la finestra de temps disponible per fer la còpia i l'espai disponible. Una empresa pot fer una completa cada nit i incrementals cada hora; una altra, una completa cada mes i diferencials cada dia.

## Deduplicació

Les eines modernes com Borg, Restic o Kopia trossegen les dades en fragments (*chunks*) i en calculen una empremta (*hash*). Si un tros ja és al repositori, no es torna a desar. El tall dels trossos depèn del contingut (*content-defined chunking*): si s'insereixen dades al mig d'un fitxer, només canvien els trossos del voltant.

A Borg, els trossos fan uns 2 MiB de mitjana i com a mínim 512 KiB: un fitxer més petit és un sol tros i, si hi canvia qualsevol cosa, es torna a desar sencer. Per això, la deduplicació és especialment útil amb fitxers grans que canvien poc.

A la figura següent, un fitxer gran es copia dilluns i, després de modificar-lo i ampliar-lo, dimarts. Cada arxiu és complet, però el repositori només desa una vegada cada tros:

![Deduplicació: dos arxius que comparteixen la majoria dels trossos](deduplicacio.svg)

* Els dos arxius són **complets**: qualsevol dels dos es pot restaurar tot sol.
* Dimarts ocupa com una còpia incremental: només els trossos `C'` i `E` són nous.
* Esborrar l'arxiu de dilluns no trenca el de dimarts: només s'alliberen els trossos que ja no usa ningú (`C`).

El resultat combina el millor dels dos mons. Cada còpia (amb Borg, cada **arxiu**) és completa i es pot restaurar tota sola, però ocupa com una incremental. A més, esborrar una còpia antiga no esberla les posteriors. Aquestes eines també comprimeixen i xifren les dades.

La deduplicació funciona malament amb dades que ja venen comprimides o xifrades. Un canvi petit altera tot el fitxer, i cap tros coincideix amb els de la còpia anterior. Ho comprovarem amb els bolcats de PostgreSQL a l'article sobre [còpies deduplicades amb Borg]({{< relref "/posts/sysadmin/backup/borg/" >}}).

## Còpies de bases de dades

Copiar el directori de dades d'una base de dades en marxa no és fiable. Els fitxers canvien mentre es copien, i una part dels canvis encara és a la memòria. El resultat pot ser una còpia que no arrenca. Les maneres correctes més habituals són tres:

* **Còpia lògica:** El gestor exporta les dades en un format propi o en SQL. Exemples: `pg_dump` i `pg_dumpall` a PostgreSQL, o `mariadb-dump` a MariaDB. És portable entre versions i permet restaurar una sola base de dades, però és lenta amb volums grans.

* **Còpia física en calent:** Es copien els fitxers del clúster de manera coordinada amb el gestor. A PostgreSQL es fa amb `pg_basebackup`. Des de la versió 17, `pg_basebackup --incremental` fa còpies incrementals i `pg_combinebackup` les combina per restaurar. Per fer-les, cal activar el paràmetre `summarize_wal`. Si, a més, s'arxiven els fitxers [*](WAL), es pot restaurar fins a un instant concret (*point-in-time recovery*, [*](PITR)).

* **Eines especialitzades:** pgBackRest i Barman per a PostgreSQL, o `mariadb-backup` per a MariaDB. Gestionen còpies completes, diferencials i incrementals, retenció, compressió i còpies remotes.

També es pot aturar el servei durant la còpia o fer una instantània del volum, sempre que el gestor ho permeti.

## L'estratègia 3-2-1

És la regla més coneguda per organitzar les còpies:

* **3** còpies de les dades: l'original i dues còpies de seguretat.
* **2** suports o dispositius diferents, perquè una mateixa fallada no les afecti totes.
* **1** còpia fora de les instal·lacions, per sobreviure a un incendi, una inundació o un robatori.

La figura següent mostra com aplicarem la regla al servidor de la sèrie: les dades originals als RAID del servidor (PostgreSQL al RAID 5, i `/etc` i `/srv` al RAID 1 del sistema), una còpia local en un RAID 1 dedicat i una còpia remota en un segon servidor.

![La regla 3-2-1 aplicada al servidor debian-raid](estrategia-3-2-1.svg)

La còpia local permet restaurar ràpidament (RTO petit) i la remota protegeix davant un desastre. El *ransomware* actual cerca i destrueix les còpies que troba, i per això la regla s'ha ampliat a **3-2-1-1-0**:

* **1** còpia fora de línia o immutable: un disc desconnectat, una cinta guardada a part o un repositori en mode *append-only*, on el client pot afegir dades però no esborrar-les.
* **0** errors en la verificació de les còpies.

## Retenció i rotació

No cal guardar totes les còpies per sempre. L'esquema més habitual és el **padrí-pare-fill** (*Grandfather-Father-Son*, GFS):

* **Fills:** Còpies diàries. Se'n guarden, per exemple, les dels darrers 7 dies.
* **Pares:** Una còpia setmanal. Se'n guarden, per exemple, 4.
* **Padrins:** Una còpia mensual. Se'n guarden, per exemple, 6.

Amb 17 còpies es pot tornar a qualsevol dia de la setmana passada, a qualsevol setmana del mes passat i a qualsevol mes del darrer mig any. A Borg, aquesta política s'expressa amb `borg prune --keep-daily 7 --keep-weekly 4 --keep-monthly 6`.

La retenció també té una vessant legal. Hi ha dades que s'han de conservar un temps mínim i dades personals que, segons el [*](RGPD), no s'haurien de guardar més temps del necessari.

## Seguretat i verificació

Una còpia de seguretat només és útil si, el dia que la necessitam, és sencera, la podem desxifrar i sabem restaurar-la:

* **Xifratge:** Les còpies contenen les mateixes dades sensibles que l'original. Convé xifrar-les al client, abans que surtin del servidor, sobretot si van a un proveïdor extern.

* **Custòdia de la clau:** Sense la clau i la contrasenya, una còpia xifrada no es pot recuperar. S'han de guardar en un lloc segur i separat de les còpies: un gestor de contrasenyes, un sobre en una caixa forta, etc.

* **Còpies immutables o *append-only*:** Si el servidor és compromès, l'atacant no ha de poder esborrar l'historial de còpies. El manteniment, com eliminar còpies antigues, es fa des d'una màquina de confiança.

* **Verificació:** Cal comprovar periòdicament la integritat de les còpies (per exemple, amb `borg check`) i que el procés de còpia no s'ha aturat. Un procés de còpia que fa tres setmanes que falla és com no tenir-ne.

* **Proves de restauració:** Una còpia que no s'ha provat de restaurar no sabem si ens resoldrà el problema. Cal fer **periòdicament** (per exemple, cada setmana) una restauració completa en un entorn de proves i comprovar que les dades són correctes i que el servei arrenca. A més, la prova permet mesurar l'RTO real i assegura que el procediment està documentat i que algú sap aplicar-lo.

## Eines per fer còpies

La següent taula mostra un seguit d'eines per fer còpies de seguretat per a Linux que són de codi obert i lliure distribució:

| Eina | Tipus | Comentari |
| --- | --- | --- |
| `tar` | Arxivador | Còpies completes i incrementals amb `--listed-incremental`. Present a qualsevol sistema. |
| `rsync` | Sincronització | Només transfereix les diferències. És la base de moltes altres eines. |
| rsnapshot | Còpies amb `rsync` i enllaços durs | Cada còpia sembla completa, però els fitxers que no canvien no ocupen més espai. |
| BorgBackup | Deduplicació, compressió i xifratge | Repositoris locals o per [*](SSH). Borgmatic l'automatitza i Vorta i Pika Backup en són interfícies gràfiques. |
| Restic | Deduplicació i xifratge | Fa feina amb SFTP, [*](S3) i molts altres serveis. Backrest n'és una interfície web. |
| Kopia | Deduplicació i xifratge | Inclou una interfície gràfica (KopiaUI) i també funciona a Windows. |
| Duplicity i Déjà Dup | Còpies incrementals xifrades | Déjà Dup és l'eina gràfica de còpies de Gnome. |
| Timeshift i Snapper | Instantànies del sistema | Permeten tornar enrere després d'una actualització. Usen `rsync`, Btrfs o LVM. |
| Clonezilla i ReaR | Imatges de disc | Recuperació completa d'un sistema en un maquinari nou (*bare metal*). |
| Bacula, Bareos i Amanda | Client-servidor | Còpies centralitzades de moltes màquines, també a cinta. |
| UrBackup | Client-servidor | Clients Linux i Windows, fitxers i imatges. |
| Proxmox Backup Server | Còpies de màquines virtuals i contenidors | Integrat amb Proxmox VE, amb deduplicació. |
| `pg_dump`, `pg_basebackup`, pgBackRest i Barman | PostgreSQL | Còpies lògiques, físiques i incrementals. |
| `mariadb-dump` i `mariadb-backup` | MariaDB | Còpia lògica i còpia física en calent. |

D'entre totes aquestes eines, a la resta de la sèrie usarem `tar`, per veure com funciona una cadena de còpies incrementals, i BorgBackup, per a les còpies deduplicades, xifrades i remotes del servidor.
