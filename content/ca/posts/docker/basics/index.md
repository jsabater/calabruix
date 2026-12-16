---
title: "Ús bàsic de Docker i Docker Compose"
date: 2026-12-16
lastmod: 2026-12-16
description: "Introducció pràctica a Docker i Docker Compose: imatges, contenidors, ports, volums, variables d'entorn i el fitxer compose.yaml, amb el mínim imprescindible per desplegar aplicacions web"
summary: "Introducció pràctica a Docker i Docker Compose amb els mínims per desplegar aplicacions web"
categories: ["teaching"]
tags: ["docker", "engine", "compose", "nginx", "mariadb"]
weight: 5
slug: basic
---

Aquest article és la introducció a Docker i Docker Compose del mòdul d'Aplicacions Web del segon curs del [*](CFGM) en Sistemes Microinformàtics i Xarxes ([*](SMX)). Al llarg del curs desplegarem gestors de continguts, plataformes d'aprenentatge i serveis al nigul com WordPress, Moodle o Nextcloud, utilitzant contenidors.

Aquí veurem només el que ens farà falta per desplegar aquestes aplicacions i entendre què estam fent. Qui vulgui aprofundir pot fer ús de les sèries completes de [Docker Engine]({{<relref "/posts/docker/engine/" >}}) i [Docker Compose]({{<relref "/posts/docker/compose/" >}}).

> El contenidor és d'usar i tirar, les dades van als volums i la configuració va al `compose.yaml` i al `.env`.

## Abans de començar

Necessitam Docker Engine i el *plugin* de Docker Compose. Per instal·lar-los, seguirem les [instruccions oficials](https://docs.docker.com/engine/install/) per a la nostra distribució de Linux. Si tenim Windows o macOS, instal·larem [Docker Desktop per a Windows](https://docs.docker.com/desktop/setup/install/windows-install/), que fa servir el subsistema WSL 2, o [Docker Desktop per a Mac](https://docs.docker.com/desktop/setup/install/mac-install/).

Aquest article se centra en l'ús de Docker a Linux, amb el nostre usuari afegit al grup `docker`.

Comprovam que tot funciona i que podem usar Docker sense `sudo`:

```bash
docker --version
docker compose version
docker ps
```

Si l'última ordre respon amb un error de permisos, afegim el nostre usuari al grup `docker` i tornam a iniciar la sessió:

```bash
sudo usermod --append --groups docker $USER
```

{{< alert >}}
Formar part del grup `docker` equival a tenir accés de `root` a la màquina. És correcte al nostre portàtil, però no ho farem amb qualsevol usuari d'un servidor.
{{< /alert >}}

## Per què contenidors

Una aplicació web com WordPress no és un sol programa: necessita un servidor web, suport per al llenguatge PHP amb unes extensions concretes i una base de dades. Instal·lar-ho tot a mà, en les versions correctes, a cada màquina on la vulguem fer funcionar, és lent i és fàcil equivocar-se. Un **contenidor** empaqueta l'aplicació amb tot el que necessita i l'executa aïllada de la resta del sistema.

Això ens aporta:

- **Ús eficient dels recursos.** Un contenidor no duu un sistema operatiu sencer, sinó que comparteix el nucli de l'amfitrió. Ocupa megabytes en comptes de gigabytes i arrenca en pocs segons.
- **Portabilitat.** La mateixa imatge funciona igual al nostre portàtil, al servidor del centre o al nigul.
- **Aïllament.** Cada servei duu les seves versions: podem tenir WordPress amb PHP 8.5 i Moodle amb PHP 8.4 al mateix portàtil, sense conflictes.
- **Actualitzacions netes.** Actualitzar és canviar la versió de la imatge i tornar a crear el contenidor. Les dades no es toquen, perquè són fora.
- **Escalabilitat.** D'una imatge en podem crear tants contenidors com necessitem, en segons.

Si hem fet servir VirtualBox, la comparació amb una màquina virtual ens ajudarà:

|                   | Màquina virtual            | Contenidor                                 |
|-------------------|----------------------------|--------------------------------------------|
| Què duu a dins    | Un sistema operatiu sencer | Només l'aplicació i les seves dependències |
| Nucli             | El seu                     | El de l'amfitrió, compartit                |
| Mida habitual     | Gigabytes                  | Megabytes                                  |
| Temps d'arrencada | Aprox. 1 minut             | Aprox. 1-2 segons                          |
| Aïllament         | Molt fort                  | Fort, però comparteix el nucli             |

> Un contenidor **no** és una màquina virtual lleugera, sinó un procés de l'amfitrió al qual el nucli posa límits perquè no vegi ni toqui la resta del sistema.

## L'ensaïmada i el forn

Per entendre les peces de Docker podem pensar en un forn:

| Docker             | Al forn                        | Per què                                                                                                   |
|--------------------|--------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Imatge**         | L'ensaïmada congelada          | Ja ho duu tot i només cal enfornar-la. En podem fer tantes com vulguem, totes iguales.                    |
| **Contenidor**     | L'ensaïmada acabada d'enfornar | Si la tiram, n'enfornam una altra d'igual, però es perd el que hi havíem afegit a mà                      |
| **Volum**          | La llibreta de comandes        | S'hi escriu cada dia, però es guarda a part. Encara que canviem d'ensaïmada, continua on l'havíem deixat. |
| **Docker Hub**     | El distribuïdor de congelats   | D'allà descarregam les imatges oficials                                                                   |
| **`compose.yaml`** | El full de producció del dia   | Diu què s'enforna, com i on va cada cosa                                                                  |

Una ensaïmada no guarda dades, però una aplicació sí. Les desarem a part, en un volum, que veurem més endavant.

## Imatges i etiquetes

Les imatges es descarreguen de [Docker Hub](https://hub.docker.com/), el registre públic per defecte. Cada imatge té **etiquetes** (*tags*) que n'identifiquen la versió: `nginx:1.30-alpine` és la versió 1.30 d'NGINX construïda sobre Alpine Linux, una distribució molt petita.

Si no posam etiqueta, Docker usa `latest`, que vol dir «la que toqui avui»: el mes que ve pot ser una altra versió i el servei del client pot deixar de funcionar sense que haguem canviat res. Per això **sempre fixam la versió**. A la pàgina de cada imatge a Docker Hub hi ha les etiquetes disponibles i la documentació per configurar-la. És un recurs que usarem sovint.

## El primer contenidor

Executam un servidor web NGINX en segon pla (`--detach`, o `-d`), amb un nom (`--name`) i publicant el port 80 del contenidor al port 8080 del portàtil (`--publish`, o `-p`):

```bash
docker run -d --name web -p 8080:80 nginx:1.30-alpine
```

Si la imatge no és al portàtil, Docker la descarrega primer. En obrir `http://localhost:8080/` al navegador, veurem la pàgina de benvinguda d'NGINX.

Llistam els contenidors en marxa i seguim el registre (*log*) del contenidor `web` mentre recarregam la pàgina:

```bash
docker ps
docker logs -f web
```

Cada recàrrega afegeix una línia amb la petició. Sortim amb `Ctrl+C`, deixant el contenidor en marxa.

Ara entram dins el contenidor, canviam la pàgina d'inici i en sortim:

```bash
docker exec -it web sh
echo '<h1>Hola des de dins!</h1>' > /usr/share/nginx/html/index.html
exit
```

Si recarregam el navegador, hi veurem el canvi. Esborram el contenidor i en cream un altre a partir de la mateixa imatge:

```bash
docker rm -f web
docker run -d --name web -p 8080:80 nginx:1.30-alpine
```

Podem veure com el canvi ha desaparegut si recarregam de nou el navegador. **El contenidor és d'usar i tirar**: tot el que escrivim a dins es perd quan l'esborram. La imatge, en canvi, continua intacta (`docker images`).

D'una mateixa imatge podem crear tants contenidors com vulguem, sempre que cadascun tengui un nom i un port propis:

```bash
docker run -d --name web2 -p 8081:80 nginx:1.30-alpine
```

Si intentam usar un port que ja està ocupat, Docker respon amb un error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

{{< alert >}}
Quan `docker run` falla per un port ocupat, el contenidor queda creat però aturat (estat `Created`, visible amb `docker ps -a`). Abans de tornar-ho a provar amb el mateix nom, l'hem d'esborrar amb `docker rm`.
{{< /alert >}}

## Ports

El contenidor té la seva pròpia xarxa interna. Perquè el navegador hi arribi, **publicam** un port amb la sintaxi `amfitrió:contenidor`:

{{< mermaid >}}
flowchart LR
    N[Navegador] -->|localhost:8080| P[Portàtil<br/>port 8080]
    P -->|8080:80| C[Contenidor NGINX<br/>port 80]
{{< /mermaid >}}

El número de l'esquerra és el que escrivim al navegador i el de la dreta, el que escolta l'aplicació dins el contenidor, que ve donat per la imatge.

## On posam les dades

Si el contenidor és d'usar i tirar, les dades han d'anar a fora. Tenim dues opcions:

|           | *Bind mount*                                                | Volum amb nom                           |
|-----------|-------------------------------------------------------------|-----------------------------------------|
| Què és    | Una carpeta nostra, al portàtil, muntada dins el contenidor | Un espai que crea i gestiona Docker     |
| Exemple   | `-v ./web:/usr/share/nginx/html:ro`                         | `-v forn-dades:/var/lib/mysql`          |
| Per a què | Fitxers que editam nosaltres: una web, una configuració     | Dades de l'aplicació: una base de dades |
| On són    | On nosaltres diguem                                         | A `/var/lib/docker/volumes/`            |

A l'exemple del *bind mount*, `./web` és una carpeta local, al directori de feina actual del nostre ordinador. En canvi, a l'exemple del volum amb nom, `forn-dades` és el nom del volum. En ambdós casos, el que hi ha després dels primers dos punts (`:`) és una ruta interna del contenidor, no del nostre ordinador.

El sufix `:ro` (*read-only*) munta la carpeta en mode de només lectura: el contenidor la pot llegir, però no la pot modificar. És una mesura de seguretat que aplicarem sempre que puguem.

Aturar un contenidor (`docker stop`) no esborra res, i el podem tornar a arrencar amb `docker start`. Esborrar-lo (`docker rm`) elimina el contenidor, però no els volums ni les carpetes muntades.

**Una web servida des d'una carpeta**

Cream una carpeta `web` amb una pàgina (o hi copiam una web que ja tenguem) i la servim amb NGINX:

```bash
mkdir -p ~/Projects/web
cd ~/Projects

echo '<h1>La meva web</h1>' > web/index.html

docker rm --force web web2
docker run -d --name web -p 8080:80 \
  -v ./web:/usr/share/nginx/html:ro nginx:1.30-alpine
```

Si editam `web/index.html` amb `nano` i recarregam el navegador, veurem el canvi a l'instant. Si esborram el contenidor, la web continua a la carpeta.

## Variables d'entorn

Moltes imatges es configuren amb **variables d'entorn**. La de MariaDB, per exemple, necessita com a mínim la contrasenya de l'usuari `root` de la base de dades, i pot crear una base de dades en arrencar. Les variables que admet cada imatge les trobam a la seva pàgina de Docker Hub.

Executam MariaDB amb un volum amb nom per a les dades, substituint `<contrasenya>` per la que vulguem:

```bash
docker run -d --name db \
  -e MARIADB_ROOT_PASSWORD=<contrasenya> \
  -e MARIADB_DATABASE=forn_can_joan \
  -v forn-dades:/var/lib/mysql \
  mariadb:12.3
```

La primera arrencada tarda uns segons. La seguim amb `docker logs -f db` i en sortim amb `Ctrl+C`. Entre molts altres missatges, hi veurem aquests:

```text
[Entrypoint]: Initializing database files
[Entrypoint]: Starting temporary server
mariadbd: ready for connections.
Version: '12.3.4-MariaDB-ubu2404' ... port: 0
[Entrypoint]: Creating database forn_can_joan
[Entrypoint]: Stopping temporary server
[Entrypoint]: MariaDB init process done. Ready for start up.
mariadbd: ready for connections.
Version: '12.3.4-MariaDB-ubu2404' ... port: 3306
```

El missatge `ready for connections` surt dues vegades. La primera és d'un servidor temporal, sense port de xarxa (`port: 0`), que crea la base de dades i configura la contrasenya. La segona, amb `port: 3306`, és la definitiva: ja ens hi podem connectar.

Els avisos (*warnings*) sobre `io_uring` i `memory.pressure` apareixen perquè MariaDB no pot usar aquestes funcions del sistema i continua sense elles, però no són errors.

Entram al client de MariaDB, que ens demanarà la contrasenya, i cream una taula amb alguns productes:

```bash
docker exec -it db mariadb -uroot -p forn_can_joan
```

```sql
CREATE TABLE productes (nom VARCHAR(50), preu DECIMAL(5,2));
 INSERT INTO productes
      VALUES ('Ensaïmada', 2.50), ('Coca de trempó', 3.20);

SELECT * FROM productes;
EXIT;
```

Ara esborram el contenidor i el tornam a crear amb la mateixa ordre `docker run`. Si repetim el `SELECT`, els productes hi són: les dades eren al volum `forn-dades`, no dins el contenidor. Podem veure els volums amb `docker volume ls`.

Aquesta vegada, al registre només hi ha un `ready for connections`: el volum ja té dades i MariaDB no les torna a inicialitzar. Per això, si ara canviam `MARIADB_ROOT_PASSWORD`, la contrasenya continua essent la primera.

Funciona, però té dos problemes. El primer és que l'ordre és llarga i l'hem d'escriure exactament igual cada vegada. El segon és que la contrasenya ha quedat a l'historial de la terminal. I si l'aplicació tengués més peces, com WordPress, MariaDB i dos volums, hauríem de repetir-ho tot per a cada peça. Per això existeix Docker Compose.

## Docker Compose

Docker Compose descriu tots els serveis d'una aplicació en un fitxer, `compose.yaml`, i els gestiona amb una sola ordre. Cada opció de `docker run` té la seva clau equivalent:

| `docker run`                        | `compose.yaml`                                     |
|-------------------------------------|----------------------------------------------------|
| `--name db`                         | `services:` → `db:`                                |
| `mariadb:12.3`                      | `image: mariadb:12.3`                              |
| `-p 8090:8080`                      | `ports:` → `- "8090:8080"`                         |
| `-v forn-dades:/var/lib/mysql`      | `volumes:` → `- db_data:/var/lib/mysql`            |
| `-e MARIADB_DATABASE=forn_can_joan` | `environment:` → `MARIADB_DATABASE: forn_can_joan` |
| `--restart unless-stopped`          | `restart: unless-stopped`                          |

### Un projecte amb dos serveis

Cream una carpeta `proves` amb aquest `compose.yaml`, que aixeca MariaDB i [Adminer](https://www.adminer.org/), una eina web per gestionar bases de dades:

```yaml
name: proves

services:
  db:
    image: mariadb:12.3
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: forn_can_joan
    volumes:
      - db_data:/var/lib/mysql

  adminer:
    image: adminer:6
    restart: unless-stopped
    ports:
      - "8090:8080"
    depends_on:
      - db

volumes:
  db_data:
```

I, al costat, un fitxer `.env` amb la contrasenya:

```ini
DB_ROOT_PASSWORD=<contrasenya>
```

Analitzem el fitxer:

- `name` és el nom del projecte. Compose l'usa com a prefix: el volum es dirà `proves_db_data` i la xarxa, `proves_default`.
- `services` conté un apartat per a cada contenidor. El nom de cada servei (`db`, `adminer`) és important, com veurem tot d'una.
- `restart: unless-stopped` fa que el contenidor es torni a engegar tot sol (per exemple, en reiniciar el portàtil), llevat que l'haguem aturat nosaltres.
- `${DB_ROOT_PASSWORD}` es substitueix pel valor del fitxer `.env`. Així la contrasenya no queda escrita al `compose.yaml`.
- `volumes`, al final del fitxer, declara els volums amb nom que fan servir els serveis.
- `depends_on` fa que `adminer` arrenqui després de `db`.

{{< alert >}}
El `.env` conté secrets i, per tant, no es comparteix, no es puja a cap repositori ni s'entrega.
{{< /alert >}}

En YAML, la indentació forma part de la sintaxi i s'escriu amb espais, mai amb tabuladors. Abans d'arrencar, podem comprovar que el fitxer és correcte amb:

```bash
docker compose config
```

Arrencam el projecte des de la carpeta on hi ha el `compose.yaml`:

```bash
docker compose up -d
docker compose ps
```

Obrim `http://localhost:8090/` i iniciam sessió a Adminer amb el sistema *MySQL / MariaDB*, el servidor `db`, l'usuari `root`, la contrasenya del fitxer `.env` i la base de dades `forn_can_joan`.

### Els serveis es troben pel nom

Com sap Adminer qui és `db`? Compose crea una xarxa per al projecte, anomenada `proves_default`, i hi connecta tots els serveis. En aquesta xarxa, Docker ofereix un **servidor DNS intern** que tradueix el nom de cada servei a l'adreça IP del seu contenidor, igual que el DNS d'Internet ho fa amb els noms de domini. Per això, cada servei pot trobar els altres **pel nom del servei**. És el mateix que farem quan diguem a WordPress que la seva base de dades és a `db`.

{{< alert >}}
Dins un contenidor, `localhost` és el mateix contenidor, no el portàtil ni els altres serveis. Si una aplicació no pot connectar amb la base de dades, cal comprovar que hi apunta pel nom del servei (`db`) i no per `localhost`.
{{< /alert >}}

### El cicle de vida

| Ordre                       | Què fa i què es conserva                                                  |
|-----------------------------|---------------------------------------------------------------------------|
| `docker compose up -d`      | Crea i arrenca els serveis en segon pla                                   |
| `docker compose ps`         | Mostra l'estat dels serveis                                               |
| `docker compose logs -f db` | Segueix el registre d'un servei                                           |
| `docker compose exec db sh` | Obre una terminal dins un servei                                          |
| `docker compose stop`       | Atura els contenidors. Es conserva tot.                                   |
| `docker compose start`      | Torna a arrencar els contenidors aturats. Es conserva tot.                |
| `docker compose down`       | Atura i esborra contenidors i xarxa. Es conserven els volums i les dades. |
| `docker compose down -v`    | Atura i esborra contenidors, xarxa i volums. Es perden les dades.         |

Ho podem comprovar creant una taula des d'Adminer. Si feim `down` i després `up -d`, la taula continua allà. Si feim `down -v` i després `up -d`, ja no hi és.

{{< alert >}}
`docker compose down -v` esborra les dades del client sense demanar confirmació. Abans d'executar-lo, cal estar segurs que és el que volem i que en tenim còpia de seguretat, si escau.
{{< /alert >}}

## Exercici

Publica amb Docker Compose una web estàtica que ja tenguis feta:

1. Crea una carpeta de projecte amb un `compose.yaml` i una subcarpeta `web` amb la teva web.
2. El projecte s'ha de dir `incorporacio` i ha de tenir un únic servei, `web`.
3. Usa la imatge d'NGINX amb la versió fixada.
4. La web ha de ser accessible a `http://localhost:8088/`.
5. Munta `./web` a `/usr/share/nginx/html` en mode de només lectura.
6. El servei s'ha de tornar a engegar tot sol.
7. Arrenca'l, edita una pàgina i comprova que el canvi es veu en recarregar el navegador.
8. Fes `docker compose down` i `docker compose up -d`, i comprova que la web continua funcionant. Per què no s'ha perdut res?

> El `compose.yaml` d'aquest exercici és més curt que el del projecte `proves`. No necessita variables d'entorn ni volums amb nom.

## Errors freqüents

| Missatge o símptoma | Causa probable | Solució |
|---|---|---|
| `permission denied ... docker.sock` | L'usuari no és al grup `docker` | `sudo usermod -aG docker $USER` i tornar a iniciar la sessió |
| `port is already allocated` o `address already in use` | Un altre contenidor o programa usa el port | Aturar-lo o canviar el port de l'esquerra |
| `The container name "/web" is already in use` | Ja hi ha un contenidor amb aquest nom, potser aturat | Esborrar el contenidor |
| El navegador mostra «Welcome to nginx!» | La carpeta no s'ha muntat on toca | Revisar la ruta de destinació a la línia de `volumes` |
| El navegador mostra «403 Forbidden» | La carpeta muntada no té cap `index.html` | Revisar la ruta de la carpeta i que hi hagi un `index.html` |
| `Read-only file system` | Intentam escriure en una carpeta muntada amb `:ro` | És el comportament esperat: el fitxer s'edita al portàtil |
| Un servei no arrenca | Error de configuració | `docker compose logs` del servei |
| `yaml: line N: ...` | Indentació incorrecta o tabuladors | `docker compose config` i revisar els espais |
| L'aplicació no connecta amb la base de dades | Usa `localhost` en comptes del nom del servei | Usar el nom del servei `db` |

## Neteja

Per eliminar el que hem creat en aquest article:

```bash
docker rm -f web db
docker volume rm forn-dades
docker compose down -v      # des de la carpeta proves
docker compose down         # des de la carpeta de l'exercici
```

Les imatges es queden al portàtil i les tornarem a fer servir. Si mai les volem esborrar, ho podem fer amb `docker rmi`.

## Per saber-ne més

Les sèries completes aprofundeixen en tot el que hem vist i en molt més:

- [Introducció a Docker]({{< relref "/posts/docker/engine/introduction/" >}}): història, arquitectura i comparativa amb altres tecnologies.
- [Gestió de contenidors]({{< relref "/posts/docker/engine/management/" >}}): inspecció, recursos, còpia de fitxers i cicle de vida.
- [Volums i persistència]({{< relref "/posts/docker/engine/volumes/" >}}): tipus de muntatge i còpies de seguretat de volums.
- [Xarxes Docker]({{< relref "/posts/docker/engine/networks/" >}}): tipus de xarxes i resolució de noms.
- [Fonaments de Docker Compose]({{< relref "/posts/docker/compose/introduction/" >}}): estructura del fitxer i totes les ordres.
- [Variables d'entorn i configuració]({{< relref "/posts/docker/compose/environment/" >}}): fitxers `.env` i `env_file`.
- [Healthchecks i dependències]({{< relref "/posts/docker/compose/healthchecks/" >}}): com fer que un servei esperi que un altre estigui preparat.
- [Secrets a Docker Compose]({{< relref "/posts/docker/compose/secrets/" >}}): maneres més segures de passar contrasenyes.
