---
title: "Gestió de contenidors"
date: 2026-03-29
lastmod: 2026-03-29
description: "Execució, configuració, inspecció, logs, interacció i cicle de vida dels contenidors Docker"
summary: "Execució, configuració, inspecció, logs, interacció i cicle de vida dels contenidors Docker"
categories: ["teaching"]
tags: ["docker", "engine", "containers", "mariadb", "adminer", "postgresql"]
series: ["Docker Engine"]
series_order: 3
weight: 30
slug: contenidors
---

A l'article anterior vàrem veure com descarregar imatges i executar contenidors de manera bàsica. En aquest article aprofundirem en la gestió del cicle de vida dels contenidors: com configurar-los, inspeccionar-los, interactuar-hi i gestionar-ne l'execució.

Per il·lustrar els conceptes, farem feina amb dos serveis: [MariaDB](https://hub.docker.com/_/mariadb), la base de dades relacional, i [Adminer](https://hub.docker.com/_/adminer), la interfície web per gestionar bases de dades.

## Execució amb configuració

La comanda `docker run` accepta moltes opcions per configurar el comportament del contenidor. Vegem les més habituals creant un contenidor de MariaDB:

```bash
docker run --name mariadb-demo \
  --env MARIADB_ROOT_PASSWORD=secret \
  --env MARIADB_DATABASE=demo \
  --env MARIADB_USER=demouser \
  --env MARIADB_PASSWORD=demopass \
  --publish 3306:3306 \
  --detach \
  mariadb:12.3
```

Analitzem les opcions utilitzades:

| Opció                  | Descripció                                                     |
|------------------------|----------------------------------------------------------------|
| `--name mariadb-demo`  | Assigna un nom descriptiu al contenidor                        |
| `--env VARIABLE=valor` | Defineix variables d'entorn dins el contenidor                 |
| `--publish 3306:3306`  | Assigna el port 3306 de l'amfitrió al port 3306 del contenidor |
| `--detach`             | Executa el contenidor en segon pla                             |
| `mariadb:12.3`         | La imatge i l'etiqueta que utilitzam                           |

Les **variables d'entorn** són el mecanisme estàndard per configurar contenidors. Cada imatge defineix les seves pròpies variables; en el cas de MariaDB:

- `MARIADB_ROOT_PASSWORD`: Contrasenya de l'usuari root (obligatòria).
- `MARIADB_DATABASE`: Nom d'una base de dades que es crearà automàticament.
- `MARIADB_USER` i `MARIADB_PASSWORD`: Usuari i contrasenya amb accés a la base de dades creada.

{{< alert >}}
Les contrasenyes en text pla a la línia de comandes queden registrades a l'historial del shell. En entorns de producció, usarem fitxers de secrets o variables d'entorn del sistema.
{{< /alert >}}

## Llistar i inspeccionar contenidors

Per veure els contenidors en execució:

```bash
docker ps
```

La sortida mostra informació bàsica de cada contenidor:

```
CONTAINER ID   IMAGE         COMMAND                  CREATED          STATUS          PORTS                    NAMES
968c157c2e0f   mariadb:12.3  "docker-entrypoint.s…"   30 seconds ago   Up 29 seconds   0.0.0.0:3306->3306/tcp   mariadb-demo
```

Per veure tots els contenidors, inclosos els aturats, afegim l'opció `--all`:

```bash
docker ps --all
```

La comanda `docker ps --all`, o `docker ps -a`, és molt útil per diagnosticar problemes: si un contenidor s'atura immediatament després d'iniciar-se, apareixerà aquí amb l'estat `Exited`.

Per obtenir informació detallada d'un contenidor, usam `docker inspect`:

```bash
docker inspect mariadb-demo
```

Aquesta comanda retorna un document JSON amb tota la configuració del contenidor: xarxes, volums, variables d'entorn, punts de muntatge, etc. Podem filtrar la sortida amb l'opció `--format`, per exemple per obtenir només l'adreça IP del contenidor:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  mariadb-demo
```

## Logs

La comanda `docker logs` és l'eina principal per consultar la sortida d'un contenidor:

```bash
docker logs mariadb-demo
```

Opcions més útils:

| Opció             | Descripció                                                    |
|-------------------|---------------------------------------------------------------|
| `--tail N`        | Mostra només les últimes N línies                             |
| `--follow` o `-f` | Segueix els logs en temps real (com `tail -f`)                |
| `--timestamps`    | Afegeix marca temporal a cada línia                           |
| `--since TEMPS`   | Mostra logs des d'un moment específic (p. ex., `--since 10m`) |

Per exemple, per seguir els logs en temps real mostrant només les últimes 20 línies:

```bash
docker logs --follow --tail 20 mariadb-demo
```

Per sortir del mode `--follow`, premem `Ctrl+C`.

Els logs també ens permeten saber quan un servei està preparat. En el cas de MariaDB, la primera vegada que arrenca veurem dues vegades el missatge `ready for connections`. El primer correspon al servidor temporal que usa la imatge per inicialitzar la base de dades (`port: 0`). El bo és el segon, que indica `port: 3306`.

## Ús de recursos

La comanda `docker stats` mostra l'ús de recursos en temps real:

```bash
docker stats mariadb-demo
```

La sortida mostra:

```
CONTAINER ID   NAME           CPU %     MEM USAGE / LIMIT     MEM %     NET I/O         BLOCK I/O        PIDS
968c157c2e0f   mariadb-demo   0.15%     89.4MiB / 15.6GiB     0.56%     1.2kB / 0B      12.3MB / 41kB    8
```

Per obtenir una captura instantània sense actualització contínua, usam `--no-stream`:

```bash
docker stats --no-stream mariadb-demo
```

Si el contenidor està aturat, totes les estadístiques mostraran zero.

## Cicle de vida

Un contenidor pot estar en diferents estats: creat, en execució, pausat, aturat o eliminat. Les comandes principals per gestionar el cicle de vida són:

| Comanda                       | Descripció                                |
|-------------------------------|-------------------------------------------|
| `docker stop mariadb-demo`    | Atura el contenidor                       |
| `docker start mariadb-demo`   | Inicia un contenidor aturat               |
| `docker restart mariadb-demo` | Atura i inicia el contenidor              |
| `docker pause mariadb-demo`   | Congela tots els processos del contenidor |
| `docker unpause mariadb-demo` | Descongela els processos del contenidor   |

La comanda `docker stop` envia primer un senyal `SIGTERM` al procés principal del contenidor, donant-li l'oportunitat de tancar-se correctament. Si el procés no s'atura en 10 segons (configurable amb `--time`), Docker envia `SIGKILL` per forçar l'aturada.

Per eliminar un contenidor aturat:

```bash
docker rm mariadb-demo
```

Per eliminar un contenidor en execució, hem d'aturar-lo primer o usar l'opció `--force`:

```bash
docker rm --force mariadb-demo
```

## Interacció

Sovint necessitam executar comandes dins un contenidor en execució, ja sigui per depurar problemes, consultar dades o realitzar tasques administratives.

Primer, tornem a crear el contenidor de MariaDB:

```bash
docker run --name mariadb-demo \
  --env MARIADB_ROOT_PASSWORD=secret \
  --env MARIADB_DATABASE=demo \
  --env MARIADB_USER=demouser \
  --env MARIADB_PASSWORD=demopass \
  --publish 3306:3306 \
  --detach \
  mariadb:12.3
```

La comanda `docker exec` permet executar comandes dins un contenidor en execució. Per exemple, podem executar una comanda simple:

```bash
docker exec mariadb-demo ls -la /var/lib/mysql
```

Però també podem executar comandes interactives, per exemple, obrir un shell:

```bash
docker exec --interactive --tty mariadb-demo /bin/bash
```

Les opcions `--interactive` (`-i`) i `--tty` (`-t`) són necessàries per a sessions interactives:

- `--interactive`: Manté l'entrada estàndard (stdin) oberta.
- `--tty`: Assigna un pseudoterminal (necessari per a shells i editors).

Normalment s'usen combinades com `-it`:

```bash
docker exec -it mariadb-demo /bin/bash
```

> Algunes imatges minimalistes (com les basades en Alpine o les *distroless*) no inclouen Bash. En aquests casos, usarem `/bin/sh`.

Un pic dins el contenidor, podem executar comandes com si estiguéssim en un sistema Linux normal. Les eines disponibles depenen del que estigui instal·lat a la imatge. Per sortir del shell, escrivim `exit` o premem `Ctrl+D`.

### Connexió a MariaDB

Podem connectar-nos al client de MariaDB directament:

```bash
docker exec -it mariadb-demo mariadb \
  --user=demouser --password=demopass demo
```

Un pic dins el client MariaDB, podem executar consultes SQL:

```sql
-- Mostrar les bases de dades disponibles
SHOW DATABASES;

-- Crear una taula
CREATE TABLE productes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  preu DECIMAL(10,2)
);

-- Inserir dades
INSERT INTO productes (nom, preu) VALUES 
  ('Teclat mecànic', 89.99),
  ('Ratolí ergonòmic', 45.50),
  ('Monitor 27"', 299.00);

-- Consultar les dades
SELECT * FROM productes;

-- Sortir del client MariaDB
EXIT;
```

### Des de l'amfitrió

Com que hem publicat el port 3306, també podem connectar-nos des de l'amfitrió si tenim el client MariaDB instal·lat. En cas de no ser així, ho podem fer amb la comanda següent:

```bash
sudo apt-get install mariadb-client
```

Una vegada tenim el client MariaDB instal·lat, ja podem connectar-nos:

```bash
mariadb --host=127.0.0.1 --port=3306 --user=demouser \
  --password=demopass demo
```

## Còpia de fitxers

La comanda `docker cp` permet copiar fitxers entre l'amfitrió i un contenidor (en qualsevol direcció). Per exemple, per copiar un fitxer de l'amfitrió al contenidor:

```bash
docker cp fitxer.sql mariadb-demo:/tmp/fitxer.sql
```

I per copiar un fitxer del contenidor a l'amfitrió:

```bash
docker cp mariadb-demo:/var/log/mysql/error.log ./error.log
```

Per exemple, suposem que tenim un fitxer `init.sql` amb dades inicials:

```sql
-- init.sql
CREATE TABLE IF NOT EXISTS clients (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  email VARCHAR(100)
);

INSERT INTO clients (nom, email) VALUES
  ('Anna García', 'anna@example.com'),
  ('Pere Martí', 'pere@example.com'),
  ('Marta Vidal', 'marta@example.com');
```

Podem copiar-lo al contenidor i executar-lo amb les sentències següents. Primer, el copiam al contenidor:

```bash
docker cp init.sql mariadb-demo:/tmp/init.sql
```

Ara ja podem executar el fitxer SQL dins el contenidor:

```bash
docker exec mariadb-demo mariadb --user=demouser \
  --password=demopass demo -e "SOURCE /tmp/init.sql"
```

I, per acabar, podem verificar que s'han creat les dades:

```bash
docker exec mariadb-demo mariadb --user=demouser \
  --password=demopass demo -e "SELECT * FROM clients"
```

## Adminer

Adminer és una eina lleugera per gestionar bases de dades des del navegador. Executam un contenidor d'Adminer:

```bash
docker run --name adminer \
  --publish 8080:8080 \
  --detach \
  adminer:6
```

Ara podem accedir a `http://localhost:8080` des del navegador. Com que no hem indicat cap xarxa, els dos contenidors estan connectats a la xarxa `bridge` per defecte, on no es poden trobar pel nom. Per tant, per connectar-nos a MariaDB des d'Adminer, necessitam saber l'adreça IP del seu contenidor:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  mariadb-demo
```

A la interfície d'Adminer, introduïm:

- **Sistema**: MySQL / MariaDB
- **Servidor**: L'adreça IP obtinguda (p. ex., `172.17.0.2`)
- **Usuari**: `demouser`
- **Contrasenya**: `demopass`
- **Base de dades**: `demo`

> A l'article sobre xarxes veurem com crear una xarxa Docker personalitzada on els contenidors es poden comunicar usant els seus noms en lloc d'adreces IP.

## Neteja

Per netejar els recursos creats durant aquest article:

```bash
docker rm --force mariadb-demo adminer
docker rmi mariadb:12.3 adminer:6
```

## Exercicis pràctics

Es proposen tres exercicis pràctics per facilitar l'aprenentatge progressiu.

### Exercici 1

**Exploració de PostgreSQL**

1. Descarrega la imatge `postgres:18-alpine`.
2. Consulta la [documentació a Docker Hub](https://hub.docker.com/_/postgres) i la [documentació oficial](https://www.postgresql.org/docs/current/libpq-envars.html) per identificar les variables d'entorn necessàries.
3. Executa un contenidor anomenat `pg-test` amb una base de dades `biblioteca`, usuari `biblio` i contrasenya `dFeWm5y2dZCP9wKKWYAe`.
4. Connecta't al contenidor amb `docker exec` i obre el client `psql`.
5. Crea una taula `llibre` amb columnes `id`, `titol` i `autor`, i insereix un conjunt de registres.
6. Consulta les dades per verificar que s'han inserit correctament.
7. Consulta els logs del contenidor per veure els missatges d'inicialització.
8. Atura i neteja el contenidor.

> Pista: Usa `psql --help` per esbrinar com connectar-te a la base de dades a través de les variables d'entorn i executar comandes SQL.

{{< details summary="Respostes" >}}

Creació del contenidor:

```bash
docker run --name pg-test \
  --env POSTGRES_PASSWORD='dFeWm5y2dZCP9wKKWYAe' \
  --env POSTGRES_USER=biblio \
  --env POSTGRES_DB=biblioteca \
  --publish 5432:5432 \
  --detach postgres:18-alpine
```

Connexió al contenidor:

```bash
docker exec -it pg-test /bin/bash
```

Execució del client de terminal `psql` per connectar-nos a la base de dades:

```bash
psql --user=$POSTGRES_USER --dbname=$POSTGRES_DB
```

Creació de la taula:

```sql
CREATE TABLE IF NOT EXISTS llibre
(id SERIAL PRIMARY KEY, titol VARCHAR(50), autor VARCHAR(50));
```

Inserció de registres a la taula:

```sql
INSERT INTO llibre (id, titol, autor)
     VALUES (1, 'Red Sparrow', 'Jason Matthews'),
            (2, 'A Feast for Crows', 'George R. R. Martin'),
            (3, 'Foundation', 'Isaac Asimov'),
            (4, '1984', 'George Orwell'),
            (5, 'The Lord of the Rings', 'J. R. R. Tolkien'),
            (6, 'Woken Furies', 'Richard Morgan')
ON CONFLICT (id) DO NOTHING;
```

Consulta de registres existents:

```sql
SELECT * FROM llibre ORDER BY id ASC;
```

Consulta dels logs generats pel contenidor:

```bash
docker logs pg-test
```

Aturada i neteja del contenidor:

```bash
docker rm --force pg-test
```
{{< /details >}} 

### Exercici 2

**Diagnòstic i monitoratge**

Per a aquest exercici farem servir uns fitxers SQL ja preparats, que pots descarregar:

- {{< icon "download" >}} [city.sql](/downloads/docker/engine/management/city.sql): Crea la taula `city` amb dades de ciutats i coordenades geogràfiques (requereix PostGIS).
- {{< icon "download" >}} [student.sql](/downloads/docker/engine/management/student.sql): Crea la taula `student` amb dades d'estudiants.
- {{< icon "download" >}} [queries.sql](/downloads/docker/engine/management/queries.sql): Consultes SQL per generar activitat al servidor.

1. Descarrega els tres fitxers SQL.
2. Executa un contenidor PostgreSQL usant la imatge `postgis/postgis:18-3.7-alpine` anomenat `pg-monitor` amb una base de dades `escola`, usuari `escola` i contrasenya `mMG5fZFtXm0N6TgW1F6P`.
3. Obre un nou terminal i executa `docker logs --follow pg-monitor` per veure els logs en temps real.
4. Obre un altre terminal i executa `docker stats pg-monitor` per monitorar l'ús de recursos.
5. Usant `docker cp`, copia els fitxers `city.sql` i `student.sql` al contenidor i executa'ls per crear les taules i inserir les dades.
6. Copia el fitxer `queries.sql` al contenidor i executa'l diverses vegades per generar activitat.
7. Observa com canvien les estadístiques de CPU i memòria.
8. Atura el monitoratge amb `Ctrl+C` i neteja el contenidor.

> Les consultes espacials amb PostGIS generen més càrrega de CPU que les consultes simples, cosa que facilita observar els canvis a `docker stats`.

{{< details summary="Respostes" >}}

Creació del contenidor:

```bash
docker pull postgis/postgis:18-3.7-alpine
docker run --name pg-monitor \
  --env POSTGRES_PASSWORD='mMG5fZFtXm0N6TgW1F6P' \
  --env POSTGRES_USER=escola \
  --env POSTGRES_DB=escola \
  --publish 5432:5432 \
  --detach postgis/postgis:18-3.7-alpine
```

Còpia dels fitxers SQL al contenidor:

```bash
docker cp city.sql pg-monitor:/city.sql
docker cp student.sql pg-monitor:/student.sql
docker cp queries.sql pg-monitor:/queries.sql
```

Execució de les consultes SQL:

```bash
docker exec pg-monitor psql --user=escola \
  --dbname=escola -f /city.sql
docker exec pg-monitor psql --user=escola \
  --dbname=escola -f /student.sql
docker exec pg-monitor psql --user=escola \
  --dbname=escola -f /queries.sql
```

Aturada i neteja del contenidor:

```bash
docker rm --force pg-monitor
```

{{< /details >}} 
