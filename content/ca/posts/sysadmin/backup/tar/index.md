---
title: "Còpies completes, incrementals i diferencials amb tar"
date: 2026-12-08
lastmod: 2026-12-08
description: "Còpies completes, incrementals i diferencials amb GNU tar, restauració d'una cadena de còpies i conseqüències de perdre'n una"
summary: "Còpies completes, incrementals i diferencials amb GNU tar i restauració d'una cadena de còpies"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "tar"]
series: ["Còpies de seguretat"]
series_order: 3
weight: 30
slug: copies-tar
---

Abans de passar a una eina moderna com Borg, en aquest article farem còpies completes, incrementals i diferencials amb `tar`, l'arxivador present a qualsevol sistema Unix. Així veurem com funciona una cadena de còpies, que vàrem descriure a l'[article introductori d'aquesta sèrie]({{< relref "/posts/sysadmin/backup/introduction/" >}}), i què passa quan se'n perd una.

GNU `tar` pot fer còpies incrementals amb l'opció `--listed-incremental`, que manté un **fitxer d'estat** `.snar` (*snapshot archive*) amb la llista de fitxers i directoris i les dates de la darrera còpia. Si el fitxer d'estat no existeix, la còpia és completa (nivell 0). Si existeix, `tar` només copia el que ha canviat des de la còpia que el va escriure, i l'actualitza.

## Dades de prova

Generarem unes quantes dades de prova dins `/srv/project`: tres documents de text i un fitxer binari de 2 MB amb contingut aleatori. Cream també el directori de destí de les còpies:

```bash
mkdir -p /srv/project /mnt/backups/tar
for i in 1 2 3
do
  echo "Document $i" > /srv/project/doc$i.txt
done
head -c 2M /dev/urandom > /srv/project/image.bin
ls -l /srv/project
```

## Còpie completa i còpies incrementals

El fitxer d'estat forma part de les còpies de seguretat i, per tant, el guardam amb elles, dins `/mnt/backups/tar/`. La variable `T`, que usarem fins al final de l'article, conté el directori de destí. Si obris un terminal nou, torna-la a definir.

Ens situam dins `/srv`, perquè els camins dins de l'arxiu siguin relatius (`project/...`), i feim la còpia completa. Tot seguit, desam una còpia del fitxer d'estat tal com ha quedat després del nivell 0, que necessitarem per fer la diferencial:

```bash
T=/mnt/backups/tar
cd /srv

tar --create --gzip --listed-incremental=$T/project.snar \
    --file=$T/project-level0.tar.gz project
cp $T/project.snar $T/project-level0.snar
```

Modificam un document, n'afegim un altre i n'esborram un tercer, i feim la primera incremental:

```bash
echo "Document 4" > project/doc4.txt
echo "A new line" >> project/doc1.txt
rm project/doc2.txt
tar --create --gzip --listed-incremental=$T/project.snar \
    --file=$T/project-inc1.tar.gz project
```

Ara afegim un altre document i feim la segona:

```bash
echo "Document 5" > project/doc5.txt
tar --create --gzip --listed-incremental=$T/project.snar \
    --file=$T/project-inc2.tar.gz project
```

Comprova la mida de cada fitxer i què conté cada còpia:

```bash
ls -lh $T
for f in level0 inc1 inc2
do
  echo "== $f"
  tar --list --gzip --file=$T/project-$f.tar.gz
done
```

La còpia de nivell 0 conté tots els fitxers, inclòs `image.bin`, i és la més grossa. La primera incremental només conté `doc1.txt` i `doc4.txt`, i la segona, només `doc5.txt`. Les incrementals també contenen el directori `project/`, perquè `tar` hi desa la llista de fitxers que hi havia en el moment de la còpia. Gràcies a aquesta llista, en restaurar sabrà que `doc2.txt` s'havia esborrat.

## Una còpia diferencial

Una diferencial conté tot el que ha canviat des de la darrera còpia completa. Per fer-la, partim sempre d'una còpia de l'estat del nivell 0, que no modificam mai:

```bash
cp $T/project-level0.snar $T/differential.snar
tar --create --gzip --listed-incremental=$T/differential.snar \
    --file=$T/project-diff.tar.gz project
tar --list --gzip --file=$T/project-diff.tar.gz
```

La diferencial conté `doc1.txt`, `doc4.txt` i `doc5.txt`: tots els canvis de les dues incrementals junts. Si féssim una altra diferencial demà, tornaríem a partir de `project-level0.snar` i contendria aquests tres fitxers i els canvis de demà.

## Restauració

Per restaurar una cadena incremental, s'extreuen totes les còpies **en ordre**, començant per la completa. Amb `--listed-incremental=/dev/null`, `tar` interpreta la llista de fitxers desada a cada incremental i elimina els fitxers que s'havien esborrat entre una còpia i l'altra, com `doc2.txt`. Restaurarem en un directori temporal i compararem el resultat amb l'original:

```bash
mkdir -p /tmp/tar-restore
cd /tmp/tar-restore
for f in level0 inc1 inc2
do
  tar --extract --gzip --listed-incremental=/dev/null \
      --file=$T/project-$f.tar.gz
done
diff -r /srv/project /tmp/tar-restore/project \
  && echo "Identical incremental restore"
```

Per restaurar a partir de la diferencial, només calen dues còpies: la completa i la darrera diferencial:

```bash
rm -rf /tmp/tar-restore/project
for f in level0 diff
do
  tar --extract --gzip --listed-incremental=/dev/null \
      --file=$T/project-$f.tar.gz
done
diff -r /srv/project /tmp/tar-restore/project \
  && echo "Identical differential restore"
```

En tots dos casos, `diff` no ha de mostrar cap diferència.

## I si es perd una incremental?

Ara simularem que s'ha perdut la primera incremental. Esborra la restauració anterior, restaura només `level0` i `inc2` i compara el resultat amb l'original:

```bash
rm -rf /tmp/tar-restore/project
for f in level0 inc2
do
  tar --extract --gzip --listed-incremental=/dev/null \
      --file=$T/project-$f.tar.gz
done
diff -r /srv/project /tmp/tar-restore/project
```

**Preguntes:**

* Quins fitxers falten o tenen un contingut antic? Per què?
* Quin fitxer s'ha eliminat correctament, tot i no tenir la incremental que reflectia l'esborrat?
* Què hauríem perdut si, en lloc d'una incremental, s'hagués perdut la diferencial?

Quan acabis, esborra el directori temporal:

```bash
cd /
rm -rf /tmp/tar-restore
```

`tar` és senzill i universal, però cada còpia completa torna a desar totes les dades, i la cadena d'incrementals és tan forta com la seva baula més feble. A l'[article següent]({{< relref "/posts/sysadmin/backup/borg/" >}}) veurem com la deduplicació de Borg resol tots dos problemes.
