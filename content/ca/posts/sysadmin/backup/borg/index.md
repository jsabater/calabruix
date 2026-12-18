---
title: "Còpies deduplicades amb Borg"
date: 2026-12-08
lastmod: 2026-12-18
description: "Creació d'un repositori xifrat de BorgBackup, gestió de la contrasenya i de la clau, bolcats lògics de PostgreSQL, primeres còpies deduplicades i comprovació de per què un bolcat comprimit no es pot deduplicar"
summary: "Repositori xifrat de BorgBackup, bolcats de PostgreSQL i primeres còpies deduplicades"
categories: ["teaching"]
tags: ["sysadmin", "debian", "backup", "borg", "postgresql"]
series: ["Backups"]
series_order: 4
weight: 40
slug: copies-borg
---

En aquest article farem còpies de seguretat amb [BorgBackup](https://www.borgbackup.org/) (Borg), que trosseja les dades i desa cada tros una sola vegada, tal com vàrem veure a l'[article introductori d'aquesta sèrie]({{< relref "/posts/sysadmin/backup/introduction/" >}}). Crearem un repositori xifrat al RAID 1 de còpies, hi desarem el bolcat d'una base de dades de PostgreSQL, la configuració del sistema i els documents de `/srv`, i comprovarem quant ocupa cada còpia.

Borg fa servir una terminologia pròpia que convé tenir clara des del principi:

* **Repositori:** El directori on Borg desa totes les còpies, amb els trossos de dades deduplicats, comprimits i xifrats.
* **Arxiu:** Cada còpia de seguretat desada al repositori. Cada arxiu té un nom i és complet: es pot restaurar tot sol.

## Contrasenya, variables d'entorn i repositori

Borg xifrarà el repositori amb una clau protegida per una contrasenya. Com que més endavant les còpies s'han de fer de manera automàtica, sense ningú que escrigui la contrasenya, la guardarem en un fitxer que només pot llegir `root`, i li direm a Borg com obtenir-la amb la variable d'entorn `BORG_PASSCOMMAND`. Amb una segona variable[^1], `BORG_REPO`, li direm quin és el repositori.

[^1]: La documentació de Borg conté un llistat amb [totes les variables d'entorn](https://borgbackup.readthedocs.io/en/stable/usage/general.html#environment-variables) disponibles.

Com que les variables es perden en canviar de sessió, les escriurem en un fitxer `/root/.config/borg/env` i farem que `/root/.bashrc` el carregui cada vegada que s'obri una sessió de `root`. L'script de còpia de l'[article sobre automatització de còpies de seguretat]({{< relref "/posts/sysadmin/backup/automation/" >}}) també el llegirà, de manera que la configuració de Borg es trabarà en un sol lloc:

```bash
install -d -m 700 /root/.config/borg
head -c 32 /dev/urandom | base64 > /root/.config/borg/passphrase
chmod 600 /root/.config/borg/passphrase

cat > /root/.config/borg/env << 'EOF'
# Borg environment variables, loaded by /root/.bashrc
# and /usr/local/sbin/borg-backup
export BORG_PASSCOMMAND="cat /root/.config/borg/passphrase"
export BORG_REPO=/mnt/backups/borg
EOF
echo '[ -r /root/.config/borg/env ] && source /root/.config/borg/env' \
  >> /root/.bashrc
source /root/.config/borg/env

borg init --encryption=repokey-blake2
borg config :: additional_free_space 500M
```

Notes:

* La contrasenya són 32 bytes aleatoris codificats en Base64: és molt més segura que qualsevol que puguem inventar i no l'haurem d'escriure mai a mà.

* `source` executa el fitxer dins de l'intèrpret actual. Per això les variables que defineix hi queden definides. Si l'executàssim com un script, les variables desapareixerien en acabar.

* `/root/.bashrc` s'executa en obrir una sessió interactiva de `root`, per exemple amb `sudo su -`. Comprova-ho: obre una sessió nova i executa `echo $BORG_REPO`.

* `repokey-blake2`: la clau es guarda dins del repositori, xifrada amb la contrasenya. `blake2` indica l'algorisme amb què es calculen les empremtes dels trossos, més ràpid que SHA-256 en els processadors que no l'acceleren per maquinari.

* `additional_free_space`: Borg deixa sempre 500 MB lliures. Si el disc s'omplís del tot, ni tan sols es podrien esborrar còpies antigues per alliberar espai.

* Amb `BORG_REPO` definit, el repositori ja no s'ha d'escriure a cada ordre. `::nom` fa referència a l'arxiu `nom` d'aquest repositori, i `::` sol, al repositori.

## Exportar la clau

Si el fitxer `config` del repositori es fa malbé, o si perds la contrasenya, les còpies són irrecuperables. Exporta la clau i guarda-la juntament amb la contrasenya **fora de la màquina virtual**. Per a aquest exercici, guarda-la al gestor de contrasenyes del teu ordinador amfitrió:

```bash
# Clau de Borg
borg key export :: /root/borg-key-local.txt
cat /root/borg-key-local.txt

# Contrasenya que protegeix la clau
cat /root/.config/borg/passphrase
```

> Guardar la clau a `/root` no serveix de res si es perd el servidor: és només un pas intermedi per copiar-la a un lloc segur. Una vegada copiada, l'esborrararem de la màquina virtual.

## La base de dades

En aquesta ocasió protegirem les dades d'[Employees](https://github.com/h8/employees-database)[^2], una base de dades de mostra que modela el departament de recursos humans d'una empresa: empleats, departaments, càrrecs i l'historial de sous. Té sis taules, gairebé quatre milions de files i el seu bolcat fa uns 160 MB. És prou grossa per veure com funciona la deduplicació: Borg talla els fitxers en trossos d'uns 2 MiB de mitjana, i un canvi petit a la base de dades només n'ha d'afectar uns pocs.

Les dades són inventades, però són dades personals: noms, dates de naixement i sous. Una còpia d'aquesta base de dades s'ha de protegir igual que l'original.

[^2]: Prové d'un conjunt de dades generat per Fusheng Wang i Carlo Zaniolo, de Siemens Corporate Research. La [versió per a PostgreSQL que usarem](https://github.com/neondatabase/postgres-sample-dbs) la distribueix Neon Database sota llicència CCSA-3.0.

Descarrega-la i revisa'n el contingut:

```bash
curl -fsSL -o /tmp/employees.sql.gz \
  https://raw.githubusercontent.com/neondatabase/postgres-sample-dbs/main/employees.sql.gz
pg_restore --list /tmp/employees.sql.gz | head -n 30
```

Tot i l'extensió `.gz`, el fitxer no és un script SQL comprimit amb `gzip`, sinó un bolcat de `pg_dump` en format `custom`, el mateix format que farem servir per a les còpies. `pg_restore --list` en mostra l'índex sense executar res: l'esquema `employees`, les sis taules, les seves dades i els índexs. També mostra que el propietari original de tots els objectes és un usuari `daniel`, que no existeix al nostre servidor.

Crea la base de dades i restaura-hi el bolcat:

```bash
su --login postgres --command "createdb employees"
su --login postgres --command \
  "pg_restore --no-owner --no-privileges --dbname=employees" \
  < /tmp/employees.sql.gz

su --login postgres --command "psql -d employees -c '\dt employees.*'"
su --login postgres --command \
   "psql -d employees -c 'SELECT count(*) FROM employees.salary;'"

rm /tmp/employees.sql.gz
```

A destacar:

* Gràcies a `--no-owner --no-privileges`, `pg_restore` no intenta fer `daniel` propietari dels objectes ni en restaura els permisos. Els objectes seran de l'usuari que restaura, `postgres`.

* Les taules són dins l'esquema `employees`, i per això les consultes les anomenen amb aquest prefix: `employees.salary`.

* La taula `salary` ha de tenir 2.844.047 files.

**Suma de verificació**

Igual que vàrem fer amb `chinook` a la [recuperació del RAID 5]({{< relref "/posts/sysadmin/raid/raid5-recovery/" >}}), calcularem una suma de verificació de cada taula, que ens permetrà comprovar que una restauració deixa exactament les mateixes dades que hi havia en el moment de la còpia. Desa la consulta en un fitxer:

```bash
cat > /root/employees-checksum.sql << 'EOF'
   SELECT 'department', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.department t
UNION ALL
   SELECT 'department_employee', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.department_employee t
UNION ALL
   SELECT 'department_manager', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.department_manager t
UNION ALL
   SELECT 'employee', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.employee t
UNION ALL
   SELECT 'salary', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.salary t
UNION ALL
   SELECT 'title', count(*), sum(hashtextextended(t::text, 0))
     FROM employees.title t
ORDER BY 1;
EOF

su --login postgres \
   --command "psql -d employees --no-align --tuples-only" \
   < /root/employees-checksum.sql
```

Notes:

* Per a cada taula, la consulta compta les files i suma una empremta de cada fila. `t::text` converteix la fila sencera en text, i `hashtextextended` en calcula una empremta, un nombre de 64 bits. Si es perd, es duplica o canvia una sola fila, la suma canvia.

* Una suma no depèn de l'ordre dels sumands. Per això no cal ordenar les files, i PostgreSQL pot repartir cada taula entre diversos processos, cadascun dels quals en suma una part.

* `ORDER BY 1`: ordena el resultat pel nom de la taula. Sense aquesta clàusula, les taules podrien sortir en qualsevol ordre i, en comparar dues sumes amb `diff`, veuríem diferències encara que les dades fossin idèntiques.

`hashtextextended` és una funció interna de PostgreSQL, la que fa servir per repartir les files de les taules particionades per *hash*, i per això no apareix a les taules de funcions de la documentació. És molt més ràpida que `md5`, però no és criptogràfica: serveix per detectar diferències accidentals entre l'original i la còpia, no per garantir que ningú no hagi manipulat les dades. A partir de PostgreSQL 18 hi ha una alternativa documentada igual de ràpida, `crc32c`: bastaria substituir `hashtextextended(t::text, 0)` per `crc32c(t::text::bytea)`.

Com que tothom parteix de les mateixes dades, el resultat ha de ser exactament aquest. Les sumes poden ser negatives perquè cada empremta és un enter de 64 bits amb signe:

```text
department|9|-16177460785650793900
department_employee|331603|4380525884045147799504
department_manager|24|-28953258218582995617
employee|300024|-1061463768767293341727
salary|2844047|3988495267376974774083
title|443308|5060537593352689319047
```

## Bolcat de les dades

Com vàrem veure a l'[article introductori]({{< relref "/posts/sysadmin/backup/introduction/" >}}) d'aquesta sèrie, no copiarem el directori de dades de PostgreSQL, sinó un bolcat lògic coherent fet amb `pg_dump`. Juntament amb el bolcat desarem la suma de verificació del moment de la còpia, que ens servirà per comprovar les restauracions.

Farem el bolcat directament al disc de còpies, a `/mnt/backups/postgresql`. Així no ocupa espai al sistema arrel, on una base de dades gran el podria omplir, i sempre tendrem el darrer bolcat a mà per restaurar-lo amb `pg_restore`, sense passar per Borg. Borg en guardarà l'historial i la còpia remota.

```bash
mountpoint -q /mnt/backups || echo "ERROR: /mnt/backups is not mounted"
install -d -m 700 /mnt/backups/postgresql

su --login postgres --command \
   "pg_dump --format=custom --compress=0 employees" \
   > /mnt/backups/postgresql/employees.dump

su --login postgres --command \
   "psql -d employees --no-align --tuples-only" \
   < /root/employees-checksum.sql \
   > /mnt/backups/postgresql/employees.checksum

ls -lh /mnt/backups/postgresql
```

Si veus un missatge d'error, no continuïs: munta primer el disc de còpies amb `mount /mnt/backups`. Com que el muntatge té l'opció `nofail`, el servidor arrenca encara que el disc no hi sigui, i el bolcat s'escriuria al directori buit `/mnt/backups` del sistema arrel sense cap avís.

`ls -lh` hauria de mostrar uns 154 MiB per al bolcat.

El format `custom` permet restaurar amb `pg_restore`, i fins i tot restaurar-ne només una part. Per defecte, aquest format es comprimeix, però amb `--compress=0` el desam sense comprimir: Borg ja comprimeix i, sobretot, un bolcat comprimit no es pot deduplicar. Ho comprovarem al final de l'article.

> La redirecció `>` l'executa l'intèrpret de `root`, que és qui crea el fitxer. Per això l'usuari `postgres` no necessita permisos per escriure a `/mnt/backups/postgresql`, que només és accessible per a `root`. El bolcat no està xifrat, a diferència del repositori de Borg: per això el directori té permisos `700`.

## Primera còpia

Cream el primer arxiu amb el contingut de `/etc`, `/srv` i el bolcat. Del disc de còpies només copiam el directori dels bolcats, i no tot `/mnt/backups`, que també conté el repositori de Borg:

```bash
borg create --stats --compression zstd,3 \
     ::'{hostname}-{now:%Y-%m-%dT%H:%M:%S}' \
     /etc /srv /mnt/backups/postgresql
borg list
```

`{hostname}` i `{now}` es substitueixen pel nom de la màquina i la data i hora, de manera que cada arxiu té un nom únic i fàcil d'interpretar. La compressió `zstd,3` és ràpida i comprimeix bé.

Fixa't en la taula final de `--stats`:

```text
                  Original size      Compressed size    Deduplicated size
This archive:         162.92 MB             38.29 MB             38.29 MB
All archives:         162.92 MB             38.29 MB             38.35 MB
```

On:

* `Original size`: el que ocupen les dades al disc.
* `Compressed size`: el que ocuparien un cop comprimides.
* `Deduplicated size`: el que realment s'ha afegit al repositori. A la primera còpia és pràcticament igual a la mida comprimida, car només s'estalvien els trossos repetits dins de les mateixes dades.

> Hem copiat `/etc`, que conté `/etc/shadow` i altres secrets. Per això és tan important xifrar les còpies.

## Segona còpia

Fem canvis a les tres fonts de dades: apujam un 3% el sou de deu empleats, afegim i esborram un document i canviam el missatge de benvinguda del sistema.

A Employees, el sou vigent de cada empleat és el que té la data de fi `9999-01-01`. Per apujar-lo, el tancam amb la data d'avui i n'afegim un de nou, dins una mateixa transacció:

```bash
su --login postgres --command "psql -d employees" << 'EOF'
BEGIN;

UPDATE employees.salary
   SET to_date = current_date
 WHERE employee_id BETWEEN 10001 AND 10010
   AND to_date = '9999-01-01';

INSERT INTO employees.salary (employee_id, amount, from_date, to_date)
SELECT employee_id, round(amount * 1.03), current_date, '9999-01-01'
  FROM employees.salary
 WHERE employee_id BETWEEN 10001 AND 10010
   AND to_date = current_date;

COMMIT;
EOF

echo "Document 6" > /srv/project/doc6.txt
rm /srv/project/doc3.txt
echo "debian-raid server: backups with Borg" > /etc/motd
```

Un dels deu empleats ja no és a l'empresa, i per això `psql` mostra `UPDATE 9` i `INSERT 0 9`.

Torna a fer el bolcat i la còpia:

```bash
su --login postgres \
   --command "pg_dump --format=custom --compress=0 employees" \
   > /mnt/backups/postgresql/employees.dump

su --login postgres \
   --command "psql -d employees --no-align --tuples-only" \
   < /root/employees-checksum.sql \
   > /mnt/backups/postgresql/employees.checksum

borg create --stats --compression zstd,3 \
     ::'{hostname}-{now:%Y-%m-%dT%H:%M:%S}' \
     /etc /srv /mnt/backups/postgresql
```

Compara el valor de `Deduplicated size` amb el de la primera còpia. Tot i que el segon arxiu és complet, només ha afegit al repositori uns pocs MB:

```
                  Original size      Compressed size    Deduplicated size
This archive:         162.92 MB             38.29 MB              3.36 MB
All archives:         325.83 MB             76.59 MB             41.73 MB
```

Els 3,36 MB deduplicats inclouen:

* Els trossos d'`employees.dump` que contenen algun canvi. `pg_dump` copia les files de cada taula en l'ordre en què són al disc, i la transacció ha canviat dos punts de les dades de `salary`:

  * **El principi:** PostgreSQL no modifica les files al seu lloc. L'`UPDATE` escriu una versió nova de cada fila i marca l'antiga com a fila morta, que `pg_dump` ja no copia. Així, les nou files modificades, que són dels primers empleats, desapareixen del principi de les dades de `salary`.

  * **El final:** Una taula acabada de restaurar no té espai lliure entre les files, i per això PostgreSQL escriu al final de la taula les versions noves de l'`UPDATE`, i també les nou files de l'`INSERT`. Al bolcat, totes divuit apareixen al final de les dades de `salary`.

  A més, canvia el principi del fitxer, on `pg_dump` hi escriu la data del bolcat. En total, són només uns pocs trossos.

* `employees.checksum`, que és un fitxer petit.

* Els fitxers nous o modificats de `/etc` i `/srv`. Els que no han canviat, Borg ni tan sols els torna a llegir: la memòria cau de fitxers del client recorda la mida, l'inode i la data del darrer canvi (*ctime*) de cada fitxer copiat.

Fixa't que la resta del bolcat s'ha desplaçat uns quants bytes i, tot i així, Borg el reaprofita. Borg no talla els fitxers en posicions fixes, sinó segons el contingut: després d'un canvi, els talls tornen a caure als mateixos llocs i els trossos tornen a ser idèntics als de la primera còpia.

Mira què ha canviat entre els dos arxius:

```bash
FIRST=$(borg list --short --first 1)
LAST=$(borg list --short --last 1)
borg diff ::"$FIRST" "$LAST"
borg list ::"$LAST" srv/project
```

Els camins dins de l'arxiu no comencen per `/`, car Borg els desa en relatiu.

## Un bolcat comprimit no es pot deduplicar

Repetirem la prova amb un bolcat comprimit, que és el que fa `pg_dump --format=custom` per defecte. El desarem en un directori a part, dins `/var/tmp`, que és al disc. A Debian 13, `/tmp` és a la memòria RAM.

```bash
install -d -m 700 /var/tmp/experiment
su --login postgres \
   --command "pg_dump --format=custom employees" \
   > /var/tmp/experiment/employees.dump
borg create --stats --compression zstd,3 \
     ::experiment-1 /var/tmp/experiment

su --login postgres --command "psql -d employees" << 'EOF'
BEGIN;
UPDATE employees.salary
   SET to_date = current_date
 WHERE employee_id BETWEEN 10011 AND 10020
   AND to_date = '9999-01-01';
INSERT INTO employees.salary (employee_id, amount, from_date, to_date)
SELECT employee_id, round(amount * 1.03), current_date, '9999-01-01'
  FROM employees.salary
 WHERE employee_id BETWEEN 10011 AND 10020
   AND to_date = current_date;
COMMIT;
EOF

su --login postgres --command "pg_dump --format=custom employees" \
   > /var/tmp/experiment/employees.dump
borg create --stats --compression zstd,3 \
     ::experiment-2 /var/tmp/experiment
ls -lh /var/tmp/experiment /mnt/backups/postgresql
```

**Preguntes:**

* Compara la mida del bolcat comprimit amb la del bolcat sense comprimir. Quant ha pogut comprimir Borg el bolcat comprimit (`Original size` i `Compressed size` d'`experiment-1`)?
* Compara el valor de `Deduplicated size` d'`experiment-2` amb el del segon arxiu de l'apartat anterior. En tots dos casos hem apujat el sou de deu empleats. Per què ara s'ha desat gairebé tot el bolcat?
* Tot i així, una part del bolcat sí que s'ha reaprofitat. Quina? Pista: `pg_dump` comprimeix les dades de cada taula per separat, i l'ordre de les taules dins el bolcat el pots veure amb `pg_restore --list`.

Quan acabis, esborra els arxius de l'experiment i el directori temporal:

```bash
borg delete ::experiment-1
borg delete ::experiment-2
rm -rf /var/tmp/experiment
borg list
```

L'espai que ocupaven al repositori no s'alliberarà fins que executem `borg compact`, a l'[article següent]({{< relref "/posts/sysadmin/backup/restore/" >}}), on també simularem un desastre i restaurarem les dades.
