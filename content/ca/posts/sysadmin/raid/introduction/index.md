---
title: "Introducció al RAID"
date: 2026-12-04
lastmod: 2026-12-07
description: "Què és un RAID i per a què serveix, els nivells més habituals (0, 1, 5, 6 i 10), els nivells combinats, la penalització d'escriptura, els discos de reserva i les implementacions per maquinari, per firmware i per programari"
summary: "Objectius del RAID, nivells més habituals i combinats, penalització d'escriptura, discos de reserva i RAID per maquinari i per programari"
categories: ["teaching"]
tags: ["sysadmin", "raid", "mdadm"]
series: ["RAID"]
series_order: 1
weight: 10
slug: introduccio
---

{{< katex >}}

Un [*](RAID) combina múltiples discos físics en una única unitat lògica per aconseguir tres objectius principals:

1. **Rendiment:** Distribuir les dades entre múltiples discos per augmentar la velocitat de lectura i escriptura.
2. **Redundància:** Sobreviure a la fallada d'un o més discos sense perdre dades.
3. **Capacitat:** Combinar discos petits en un volum gran.

Cada **nivell** de RAID combina aquests objectius d'una manera diferent, i triar-ne un sempre implica renunciar a una part d'algun dels altres.

> Un RAID **no és una còpia de seguretat**, car protegeix contra la fallada física d'un disc, però no contra l'esborrat accidental, el *ransomware*, la corrupció lògica de les dades o els desastres físics (incendis, inundacions, robatoris) que afecten tots els discos alhora. Si esborram un fitxer, el RAID l'esborra de tots els discos immediatament.

Un RAID tampoc no protegeix contra la fallada de la resta de components del servidor, com la font d'alimentació, la placa base o la memòria. Per a això cal un **clúster**: diversos servidors que es poden fer càrrec del servei quan un d'ells falla.

En aquest article veurem les tècniques en què es basen els RAID, els nivells més habituals i com es comparen, la penalització que pateixen les escriptures en els nivells amb paritat, els discos de reserva i les diferents maneres d'implementar un RAID. A la resta de la sèrie posarem en pràctica els nivells 1 i 5 amb Debian 13 Trixie i `mdadm`.

## Tècniques bàsiques

Tots els nivells de RAID es construeixen combinant tres tècniques:

* **Distribució en bandes (*striping*):** Les dades es divideixen en fragments de mida fixa (*chunks*) que s'escriuen per torns a cada disc. Un conjunt de *chunks*, un a cada disc, forma una banda (*stripe*). Com que cada disc només llegeix o escriu una part de les dades, tots fan feina en paral·lel i el rendiment es multiplica.

* **Mirall (*mirroring*):** Cada dada s'escriu sencera a dos o més discos. Si un disc falla, les dades continuen disponibles a l'altre.

* **Paritat (*parity*):** A cada banda s'hi afegeix un *chunk* de paritat calculat a partir dels *chunks* de dades. Si es perd un disc, el seu contingut es pot recalcular a partir dels altres.

La paritat es calcula amb l'operació lògica XOR (*o exclusiva*), representada amb el símbol \(\oplus\). La propietat que la fa útil és que, si perdem qualsevol dels *chunks*, el podem recalcular aplicant la mateixa operació a tots els altres:

$$
\begin{aligned}
P &= D_1 \oplus D_2 \oplus D_3 \\
D_2 &= D_1 \oplus D_3 \oplus P
\end{aligned}
$$

Per exemple, si \(D_1 = 1010\), \(D_2 = 0110\) i \(D_3 = 1100\), la paritat és \(P = 0000\). Si perdem \(D_2\), el recuperam calculant \(1010 \oplus 1100 \oplus 0000 = 0110\). La paritat ocupa l'espai d'un sol disc, molt menys que un mirall, a canvi d'haver de fer càlculs a cada escriptura.

## Nivells de RAID

Hi ha molts de nivells de RAID, alguns estàndards i d'altres propis de cada fabricant, però a la pràctica gairebé sempre trobarem els cinc que tractarem en aquest apartat.

La il·lustració següent en dona una visió de conjunt amb una analogia: el servidor és una font d'aigua i els discos són les garrafes que l'alimenten.

Les garrafes del RAID 1 contenen exactament el mateix, d'aquí el signe d'igualtat. Les del RAID 0, el RAID 5, el RAID 6 i el RAID 10 es divideixen en quatre bandes. Al RAID 0 les bandes numerades s'alternen entre les dues garrafes, de manera que cap no conté les dades completes. Al RAID 10 cada parell de garrafes conté les mateixes bandes i els dos parells s'alternen. Al RAID 5 i al RAID 6 la paritat (en groc) canvia de garrafa a cada banda.

Inclou també quatre configuracions que no són nivells de RAID: el servidor únic, sense cap redundància; el clúster, que duplica el servidor sencer; la substitució en calent, que permet canviar una garrafa sense aturar la font; i el JBOD, que simplement suma l'espai de diverses garrafes.

![Analogia dels nivells de RAID amb fonts d'aigua i garrafes](analogia-nivells-raid.svg)

**RAID 0 (*striping*)**

* **Discos mínims:** 2.
* **Redundància:** Cap.
* **Capacitat útil:** 100% de tots els discos.
* **Rendiment:** Excel·lent, tant de lectura com d'escriptura, que es fan en paral·lel a tots els discos.
* **Ús:** Dades temporals o que es poden tornar a generar, com ara memòries cau o els discos de feina (*scratch disks*) de l'edició de vídeo, on la velocitat importa més que la seguretat.
* **Avís:** Si un disc falla, **es perden totes les dades** de la matriu. A més, com més discos té, més probable és que en falli algun.

**RAID 1 (*mirroring*)**

* **Discos mínims:** 2.
* **Redundància:** Tots els discos manco un. El cas habitual és un mirall de dos discos, que tolera la fallada d'un d'ells.
* **Capacitat útil:** La d'un sol disc, és a dir, el 50% amb dos discos.
* **Rendiment:** Bones lectures, que es poden repartir entre els discos. Les escriptures són com les d'un sol disc, perquè cada dada s'ha d'escriure a tots.
* **Ús:** Unitats de sistema (arrencada), bases de dades crítiques de poc volum, registres.
* **Avantatge:** La reconstrucció (*rebuild*) és simple i ràpida, ja que només s'ha de copiar el disc supervivent al nou.

**RAID 5 (*striping* amb paritat)**

* **Discos mínims:** 3.
* **Redundància:** 1 disc.
* **Capacitat útil:** La de tots els discos manco un.
* **Rendiment:** Bones lectures. Les escriptures són més lentes, perquè s'ha d'actualitzar la paritat.
* **Ús:** Servidors de fitxers, NAS i, en general, quan es cerca un equilibri entre capacitat, rendiment i redundància.
* **Avís:** La reconstrucció és lenta, perquè s'han de llegir tots els discos restants per recalcular el contingut del disc perdut, i els sotmet a molt d'esforç. Si en falla un segon abans d'acabar, es perd tota la matriu.

La paritat no es guarda en un disc dedicat, sinó que es reparteix entre tots: a cada banda, el *chunk* de paritat és a un disc diferent. És la diferència amb el RAID 4, que guarda tota la paritat en un sol disc: com que cada escriptura l'ha d'actualitzar, aquest disc es converteix en un coll de botella, i per això el RAID 4 avui pràcticament no s'usa.

**RAID 6 (*striping* amb paritat doble)**

* **Discos mínims:** 4.
* **Redundància:** 2 discos.
* **Capacitat útil:** La de tots els discos manco dos.
* **Rendiment:** Bones lectures. Les escriptures són encara més lentes que al RAID 5, perquè s'han de calcular i escriure dues paritats.
* **Ús:** Matrius grans, alta disponibilitat i emmagatzematge corporatiu, on la probabilitat d'una segona fallada durant la reconstrucció és rellevant.

**RAID 10 (*mirroring* i *striping*)**

* **Discos mínims:** 4 en la forma clàssica, que agrupa els discos en parelles de miralls (RAID 1) i distribueix les dades en bandes entre les parelles (RAID 0). El nivell RAID 10 de `mdadm` és una implementació pròpia que funciona a partir de 2 discos, fins i tot amb un nombre senar.
* **Redundància:** Com a mínim 1 disc. Pot arribar a la meitat dels discos, sempre que no fallin els dos discos d'una mateixa parella.
* **Capacitat útil:** 50%.
* **Rendiment:** Excel·lent de lectura i bo d'escriptura: cada dada s'escriu dues vegades, però no s'ha de calcular cap paritat.
* **Ús:** Bases de dades i entorns crítics que necessiten el màxim rendiment i redundància alhora.

El RAID 10 és preferible a la combinació inversa, el RAID 01 (un mirall de dos RAID 0), per la seva [millor tolerància a fallades](https://www.manageengine.com/network-monitoring/tech-topics/raid-configurations.html): al RAID 01, la fallada d'un sol disc inutilitza tota una meitat del mirall, i qualsevol fallada a l'altra meitat fa perdre totes les dades. Al RAID 10, en canvi, només una segona fallada al mateix parell de discos és fatal.

### Nivells combinats

El RAID 10 és un nivell **combinat**: es construeix posant un nivell de RAID damunt d'un altre. Seguint la mateixa idea, les controladores RAID per maquinari solen oferir també els nivells RAID 50 i RAID 60, que distribueixen les dades en bandes (RAID 0) entre diversos grups de RAID 5 o de RAID 6:

| Nivell        | Composició                | Discos mín. | Fallades tolerades | Capacitat útil           |
| ------------- | ------------------------- |:-----------:| ------------------ | ------------------------ |
| RAID 10 (1+0) | RAID 0 de parelles RAID 1 | 4           | 1 per parella      | \(n\) / 2 × \(C\)        |
| RAID 50 (5+0) | RAID 0 de grups RAID 5    | 6           | 1 per grup         | (\(n\) − \(g\)) × \(C\)  |
| RAID 60 (6+0) | RAID 0 de grups RAID 6    | 8           | 2 per grup         | (\(n\) − 2\(g\)) × \(C\) |

En aquesta taula, \(n\) és el nombre total de discos, \(g\) el nombre de grups i \(C\) la capacitat de cada disc. Respecte d'un únic RAID 5 o RAID 6 amb els mateixos discos, aquests nivells perden una mica de capacitat, però toleren més fallades (sempre que siguin a grups diferents) i, sobretot, una reconstrucció només afecta el grup del disc avariat, de manera que és més curta i posa en risc manco discos.

`mdadm` no té cap nivell RAID 50 ni RAID 60, però els podem construir creant una matriu RAID 0 damunt de dues o més matrius RAID 5 o RAID 6.

### JBOD

JBOD (*Just a Bunch of Disks*) no és cap nivell de RAID: els discos simplement s'encadenen un darrere l'altre per formar un volum que suma la capacitat de tots. No millora el rendiment ni ofereix cap redundància. Si un disc falla, se'n perden les dades però, a diferència del RAID 0, les dels altres discos es poden recuperar, almanco en part, perquè no estan repartides en bandes. A Linux, un volum lògic d'LVM que ocupa diversos discos funciona de la mateixa manera.

> Algunes controladores RAID també anomenen JBOD el mode que presenta cada disc per separat al sistema operatiu, sense agrupar-los.

### Taula resum

| Nivell  | Tècnica                              | Discos mín. | Redundància             | Lectura    | Escriptura | Capacitat útil      | Ús recomanat                            |
| ------- | ------------------------------------ |:-----------:| ----------------------- | ---------- | ---------- | ------------------- | --------------------------------------- |
| RAID 0  | Bandes, sense mirall ni paritat      | 2           | Cap                     | Excel·lent | Excel·lent | 100%                | Rendiment, dades no crítiques           |
| RAID 1  | Mirall, sense bandes ni paritat      | 2           | \(n\) − 1 discos        | Bona       | Moderada   | 1 / \(n\)           | Arrencada, dades crítiques petites      |
| RAID 5  | Bandes amb paritat distribuïda       | 3           | 1 disc                  | Bona       | Moderada   | (\(n\) − 1) / \(n\) | Servidors de fitxers, NAS               |
| RAID 6  | Bandes amb doble paritat distribuïda | 4           | 2 discos                | Bona       | Lenta      | (\(n\) − 2) / \(n\) | Matrius grans, alta disponibilitat      |
| RAID 10 | Bandes de miralls                    | 4           | Fins a \(n\) / 2 discos | Excel·lent | Bona       | 50%                 | Bases de dades, rendiment i redundància |

La capacitat útil d'una matriu de \(n\) discos de capacitat \(C\) és, per a cada nivell:

$$
\begin{aligned}
C_{\text{RAID 0}} &= n \times C \\
C_{\text{RAID 1}} &= C \\
C_{\text{RAID 5}} &= (n - 1) \times C \\
C_{\text{RAID 6}} &= (n - 2) \times C \\
C_{\text{RAID 10}} &= \frac{n}{2} \times C
\end{aligned}
$$

> Si els discos són de mides diferents, totes les fórmules usen la capacitat del disc més petit: la resta d'espai dels discos més grans queda sense aprofitar.

Quin nivell triar depèn sobretot del tipus de càrrega de feina: moltes lectures o moltes escriptures, accés seqüencial o aleatori, i quant temps es pot permetre estar en mode degradat.

La figura següent situa cada nivell segons la importància de les dades que protegeix i el cabal que necessiten les aplicacions, és a dir, la quantitat de dades per segon que han de llegir i escriure:

![Nivells de RAID segons la importància de les dades i el cabal que necessiten les aplicacions](nivell-raid-casos-dus.svg)

## Penalització d'escriptura

Als nivells amb paritat, modificar un sol *chunk* d'una banda obliga a actualitzar també la paritat de tota la banda. Al RAID 5, la manera més habitual de fer-ho és un cicle de lectura, modificació i escriptura ([*](RMW)):

1. Llegir el *chunk* de dades antic.
2. Llegir el *chunk* de paritat antic.
3. Calcular la paritat nova: \(P_{\text{nova}} = P_{\text{antiga}} \oplus D_{\text{antic}} \oplus D_{\text{nou}}\).
4. Escriure el *chunk* de dades nou.
5. Escriure el *chunk* de paritat nou.

Una sola escriptura lògica es converteix, per tant, en quatre operacions d'entrada/sortida als discos: dues lectures i dues escriptures. És el que s'anomena **penalització d'escriptura** (*write penalty*) de cada nivell:

| Nivell  | Operacions per escriptura | Motiu                                         |
| ------- | ------------------------- | --------------------------------------------- |
| RAID 0  | 1                         | Una escriptura a un disc                      |
| RAID 1  | 2                         | Una escriptura a cada disc del mirall         |
| RAID 10 | 2                         | Una escriptura a cada disc de la parella      |
| RAID 5  | 4                         | Dues lectures i dues escriptures              |
| RAID 6  | 6                         | Tres lectures i tres escriptures (dues paritats) |

> El nucli de Linux no sempre fa servir el cicle RMW: si li surt més a compte, llegeix la resta de *chunks* de dades de la banda i calcula la paritat a partir d'ells (*reconstruct-write*). En qualsevol cas, hi ha lectures addicionals.

La penalització ens permet estimar quantes operacions d'escriptura per segon (IOPS) aleatòries pot fer una matriu:

$$
\text{IOPS d'escriptura} = \frac{n \times \text{IOPS per disc}}{\text{penalització}}
$$

Per exemple, amb 4 discos mecànics de 150 IOPS cadascun, un RAID 10 assoleix \(4 \times 150 / 2 = 300\) IOPS d'escriptura, mentre que un RAID 5 amb els mateixos discos només n'assoleix \(4 \times 150 / 4 = 150\), el mateix que un sol disc. Això explica per què el RAID 10 és el nivell preferit per a les bases de dades amb moltes escriptures.

La penalització desapareix quan s'escriu una banda sencera d'un sol cop, perquè la paritat es pot calcular directament a partir de les dades noves, sense llegir res. Per això és important que el sistema de fitxers estigui alineat amb la geometria de la matriu, com veurem a l'apartat sobre fonaments teòrics de l'alineació de sectors i mida de pàgina de [l'article del RAID 5]({{< relref "/posts/sysadmin/raid/raid5/" >}}).

## Discos de reserva

Un **disc de reserva** (*hot spare*) és un disc connectat al servidor i assignat a una matriu, però que no en forma part activa: no conté dades i no aporta capacitat. Quan un disc de la matriu falla, el sistema comença immediatament la reconstrucció damunt el disc de reserva, sense esperar que un administrador substitueixi el disc avariat. Així es redueix el temps en què la matriu està en mode degradat i, per tant, el risc de perdre-la per una segona fallada.

No s'ha de confondre amb la **substitució en calent** (*hot swap*), que és la capacitat de retirar un disc i connectar-ne un altre sense aturar el servidor. La necessitam per canviar el disc avariat, n'hi hagi un de reserva o no, i és el que farem als articles de recuperació del [RAID 1]({{< relref "/posts/sysadmin/raid/raid1-recovery/" >}}) i del [RAID 5]({{< relref "/posts/sysadmin/raid/raid5-recovery/" >}}).

Amb `mdadm`, un disc de reserva es pot definir en crear la matriu, amb l'opció `--spare-devices`, o afegint un disc a una matriu que ja té tots els discos actius, amb `mdadm --add`. És el valor que l'instal·lador de Debian ens demana com a *spare* en crear les matrius, i que deixarem a `0`. Amb l'opció `spare-group` del fitxer `/etc/mdadm/mdadm.conf`, el servei `mdmonitor` pot compartir un mateix disc de reserva entre diverses matrius.

> Amb el mateix nombre de discos, un RAID 6 sol ser preferible a un RAID 5 amb un disc de reserva: tots dos toleren la fallada de dos discos, però al RAID 6 el segon disc ja té les dades i no cal esperar cap reconstrucció.

## Implementació

Un RAID es pot implementar a tres nivells diferents: en una targeta controladora dedicada, al firmware de la placa base o al sistema operatiu.

### RAID per maquinari

Una targeta controladora RAID dedicada té el seu propi processador, que s'encarrega de tots els càlculs, i una memòria cau protegida per una bateria (*Battery Backup Unit*, BBU) o per memòria flaix. Gràcies a aquesta protecció, la controladora pot confirmar les escriptures en arribar a la memòria cau, sense esperar els discos, i no les perd si hi ha un tall de corrent. Per al sistema operatiu, la matriu és un únic disc.

Els seus avantatges són el rendiment i la transparència: el sistema operatiu no ha de fer res i pot arrencar directament de la matriu. Els inconvenients són el cost i, sobretot, la **dependència del fabricant**: el format amb què la controladora organitza els discos és propietari, de manera que, si la controladora s'espatlla, en necessitarem una de compatible (sovint del mateix fabricant i família) per poder llegir les dades. A més, per supervisar l'estat dels discos necessitarem les eines del fabricant.

### RAID per firmware

Moltes plaques base permeten configurar un RAID des de la BIOS o la UEFI (Intel RST o VROC, AMD RAIDXpert). Tot i les aparences, no és un RAID per maquinari: els càlculs els fa la CPU a través d'un controlador del sistema operatiu, motiu pel qual se'l coneix com a ***fake RAID***. Combina els inconvenients de les altres dues opcions, perquè depèn del xipset de la placa base i dels controladors del sistema operatiu. A Linux, `mdadm` pot gestionar algunes d'aquestes matrius, com les d'Intel, però en general és preferible usar directament RAID per programari.

### RAID per programari

El RAID per programari està integrat al sistema operatiu: `mdadm` a Linux, *Storage Spaces* a Windows i la *Utilitat de discos* a macOS. És gratuït i molt flexible, i el consum de CPU, que abans era el seu principal inconvenient, és avui pràcticament negligible, llevat del càlcul de paritat amb molta càrrega d'escriptura.

El seu gran avantatge és la **portabilitat**: el format de les metadades de `mdadm` és obert i estàndard, de manera que podem connectar els discos a qualsevol altre ordinador amb Linux i tornar a muntar la matriu amb `mdadm --assemble --scan`. Com a contrapartida, el firmware no entén aquestes matrius i no pot arrencar directament des d'elles. Per això, a l'[esquema de particions]({{< relref "/posts/sysadmin/raid/installation/#esquema-de-particions-del-sistema" >}}) de la nostra instal·lació deixarem la partició EFI fora del RAID.

Aquest és el tipus de RAID que farem servir a la resta de la sèrie.
