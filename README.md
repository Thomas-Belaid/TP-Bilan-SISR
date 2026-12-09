# TP Bilan intermédiaire – WordPress et Zabbix avec Docker

**BELAID Thomas – BTS SIO SISR 2e année (B2)**

## Sommaire

- [Présentation](#présentation)
- [Utilisation du projet](#utilisation-du-projet)
  - [Installation](#installation)
  - [Accès aux services](#accès-aux-services)
  - [Exploitation](#exploitation)
- [Déroulement du TP](#déroulement-du-tp)
  - [1. Création du dépôt GitHub](#1-création-du-dépôt-github)
  - [2. Script d'installation de Docker](#2-script-dinstallation-de-docker)
  - [3. Déploiement de WordPress et Zabbix](#3-déploiement-de-wordpress-et-zabbix)
  - [4. WordPress](#4-wordpress)
  - [5. Zabbix](#5-zabbix)
  - [6. Envoi du projet sur GitHub](#6-envoi-du-projet-sur-github)
- [Conclusion](#conclusion)

---

## Présentation

Ce projet déploie sur une VM Debian :

- **WordPress** (CMS), avec sa base de données **MariaDB** ;
- **Zabbix 7.0** (supervision), avec sa base de données **PostgreSQL**.

Toutes les applications tournent dans des conteneurs Docker, décrits dans un seul fichier `docker-compose.yml`. Le script `install_docker.sh` installe Docker et la dernière version de docker-compose.

**Environnement du TP :** VM Debian 12 minimale, clonée sur Proxmox (`TP-Bilan-B2-Thomas`), connectée au réseau de la salle (vmbr0) avec l'adresse `192.168.20.81`.

### Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `install_docker.sh` | Installe Docker Engine (dépôt officiel) et docker-compose (dernière version publiée sur GitHub) |
| `docker-compose.yml` | Décrit les 5 conteneurs, leurs ports et leurs volumes |
| `captures/` | Captures d'écran du TP |
| `README.md` | Cette documentation |

---

## Utilisation du projet

### Prérequis

- VM Debian 12 ou 13 (installation minimale, sans interface graphique)
- Accès à Internet depuis la VM
- Compte **root**
- 2 vCPU, 4 Go de RAM et 20 Go de disque conseillés

### Installation

Toutes les commandes sont à lancer en **root**.

1. Installer git :
   ```bash
   apt update && apt install -y git
   ```
2. Récupérer le projet :
   ```bash
   git clone https://github.com/Thomas-Belaid/TP-Bilan-SISR.git
   cd TP-Bilan-SISR
   ```
3. Installer Docker et docker-compose :
   ```bash
   chmod +x install_docker.sh
   ./install_docker.sh
   ```
   Les versions de Docker et de docker-compose s'affichent à la fin du script.
4. Lancer WordPress et Zabbix :
   ```bash
   docker-compose up -d
   ```
5. Vérifier que les 5 conteneurs sont `Up` :
   ```bash
   docker-compose ps
   ```

### Accès aux services

Remplacer `IP_VM` par l'adresse de la VM (commande `ip a`).

| Service | Adresse | Identifiants |
|---|---|---|
| WordPress | `http://IP_VM:8080` | Créés lors de l'assistant d'installation |
| Zabbix | `http://IP_VM:8081` | `Admin` / `zabbix` (à changer dès la première connexion) |

Au premier lancement, Zabbix crée sa base de données : il faut attendre environ 1 minute avant de se connecter.

### Ports utilisés (mapping)

| Port de la VM | Port du conteneur | Service |
|---|---|---|
| 8080 | 80 | WordPress |
| 8081 | 8080 | Interface web de Zabbix |

Les bases de données et le serveur Zabbix ne sont pas exposés : ils ne sont joignables que par les autres conteneurs, via le réseau créé par docker-compose.

### Exploitation

Commandes à lancer dans le dossier `TP-Bilan-SISR` :

| Action | Commande |
|---|---|
| Voir l'état des conteneurs | `docker-compose ps` |
| Voir les logs d'un service | `docker-compose logs -f wordpress` |
| Arrêter les services | `docker-compose stop` |
| Redémarrer les services | `docker-compose start` |
| Supprimer les conteneurs (données conservées) | `docker-compose down` |
| Tout supprimer, données comprises | `docker-compose down -v` |
| Mettre à jour les images | `docker-compose pull && docker-compose up -d` |

Les données des bases sont stockées dans les volumes `wordpress-db` et `zabbix-db` : elles sont conservées après un `docker-compose down`.

> **Sécurité :** les mots de passe du `docker-compose.yml` sont des valeurs de TP. En production, il faudrait les changer, les sortir du dépôt (fichier `.env` non versionné) et changer le mot de passe `Admin` de Zabbix.

---

## Déroulement du TP

### 1. Création du dépôt GitHub

#### Création du dépôt

![Création du dépôt](captures/01-creation-depot.png)

Nous avons créé sur GitHub un nouveau dépôt public nommé `TP-Bilan-SISR`, avec une description et un fichier README. Le dépôt est public pour que le professeur puisse le récupérer avec `git clone` sans s'authentifier. Le README sert à documenter l'utilisation du projet.

#### Dépôt créé

![Dépôt créé](captures/02-depot-cree.png)

Le dépôt contient pour l'instant un seul fichier, `README.md`, ajouté par le premier commit « Initial commit ». C'est dans ce dépôt que nous envoyons toute notre production.

#### Installation de git

![Installation de git](captures/03-install-git.png)

Notre Debian étant une installation minimale, git n'est pas présent par défaut. Nous l'avons installé avec `apt install -y git` pour pouvoir récupérer le dépôt et y envoyer nos fichiers.

#### Configuration de git

![Configuration du nom](captures/04-git-config-name.png)

![Configuration du mail](captures/05-git-config-email.png)

Avec `git config --global user.name` et `user.email`, nous avons renseigné notre nom et l'adresse mail de notre compte GitHub. Ces informations apparaissent dans chaque commit et permettent d'identifier l'auteur des modifications.

#### Clonage du dépôt

![Clonage du dépôt](captures/06-git-clone.png)

Nous avons récupéré le dépôt sur la VM avec `git clone`. Git a créé le dossier `TP-Bilan-SISR` et y a téléchargé le contenu du dépôt.

#### Contenu du dépôt

![Contenu du dépôt](captures/07-ls-depot.png)

Dans le dossier, la commande `ls` affiche `README.md` : le dépôt local est identique à celui de GitHub. Nous y créons ensuite nos fichiers.

### 2. Script d'installation de Docker

#### Écriture du script install_docker.sh

![Script install_docker.sh](captures/08-script-install-docker.png)

Nous avons écrit le script avec nano. Un **script bash** est un fichier texte qui contient une liste de commandes : au lieu de les taper une par une, on lance le script et il les exécute toutes à la suite. Le script fait tout seul ce que nous avions fait à la main dans le TP Docker.

Voici le script, découpé en blocs, avec ce que fait chaque partie.

**Début du script**

```bash
#!/bin/bash
#Installe Docker et docker-compose (derniere version)
set -e
```

- `#!/bin/bash` : indique que le fichier doit être lu par bash, l'interpréteur de commandes de Linux.
- La ligne qui commence par `#` est un commentaire : elle sert juste à expliquer le script, elle n'est pas exécutée.
- `set -e` : si une commande rate, le script s'arrête tout de suite. On évite ainsi une installation à moitié faite.

**Vérification du compte root**

```bash
if [ "$(id -u)" -ne 0 ]; then
  echo "Lancer en root"
  exit 1
fi
```

- `id -u` donne le numéro de l'utilisateur. Root a toujours le numéro 0.
- Si ce numéro n'est pas 0 (`-ne 0` veut dire « différent de 0 »), le script affiche « Lancer en root » et s'arrête (`exit 1`).
- Installer des logiciels demande les droits root : cette vérification évite des erreurs plus loin.

**Installation des outils nécessaires**

```bash
apt update
apt install -y ca-certificates curl
```

- `apt update` met à jour la liste des logiciels disponibles.
- `curl` sert à télécharger des fichiers depuis Internet, et `ca-certificates` permet de vérifier que les sites en HTTPS sont fiables.
- `-y` répond « oui » automatiquement, pour que le script ne s'arrête pas en attendant une réponse.

**Ajout de la clé de Docker**

```bash
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
```

- La 1re ligne crée le dossier où Debian range les clés de sécurité.
- La 2e ligne télécharge la clé officielle de Docker. Cette clé permet à Debian de vérifier que les paquets viennent bien de Docker et n'ont pas été modifiés.
- La 3e ligne rend la clé lisible par tout le monde, pour que `apt` puisse l'utiliser.

**Ajout du dépôt Docker**

```bash
cat > /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

- Ce bloc crée le fichier `docker.sources`, qui indique à Debian où télécharger Docker. Tout ce qui est écrit entre les deux `EOF` est copié dans ce fichier.
- `URIs` : l'adresse du site de Docker.
- `Suites` : la version de Debian. Elle est trouvée automatiquement dans le fichier `/etc/os-release` (ici `bookworm`, c'est-à-dire Debian 12). Le script fonctionne donc aussi sur une autre version de Debian sans rien modifier.
- `Components: stable` : on prend uniquement les versions stables de Docker.
- `Signed-By` : la clé téléchargée juste avant, qui sert à vérifier les paquets.

**Installation de Docker**

```bash
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

- `apt update` recharge la liste des logiciels, cette fois avec le dépôt Docker.
- La 2e ligne installe Docker : le moteur (`docker-ce`), la commande `docker` (`docker-ce-cli`), le composant qui fait tourner les conteneurs (`containerd.io`) et deux modules complémentaires.

**Installation de docker-compose (dernière version)**

```bash
curl -fsSL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

- La 1re ligne télécharge docker-compose depuis GitHub. Le mot `latest` dans l'adresse donne toujours **la dernière version**, comme le demande le sujet.
- `$(uname -m)` ajoute automatiquement le type de processeur de la machine (ici `x86_64`), pour télécharger la bonne version.
- La 2e ligne rend le fichier exécutable : on peut ensuite taper `docker-compose` comme n'importe quelle commande.

**Démarrage de Docker et vérification**

```bash
systemctl enable --now docker
docker --version
docker-compose --version
```

- `systemctl enable --now docker` démarre Docker tout de suite et le relance automatiquement à chaque démarrage de la VM.
- Les deux dernières lignes affichent les versions installées. Elles prouvent que l'installation a réussi.

#### Exécution du script

![Lancement du script](captures/09-lancement-script.png)

Avec `chmod +x`, nous avons donné au script le droit d'exécution. Git conserve ce droit, donc le script est directement exécutable après un `git clone`. Nous l'avons ensuite lancé avec `./install_docker.sh`.

#### Vérification des versions

![Versions installées](captures/10-versions-docker.png)

À la fin du script, les deux dernières commandes affichent les versions installées : **Docker 29.10.1** et **Docker Compose v5.8.1**. L'installation a donc réussi, et docker-compose est bien dans sa dernière version.

### 3. Déploiement de WordPress et Zabbix

#### docker-compose.yml : partie WordPress

![docker-compose.yml partie WordPress](captures/11-compose-wordpress.png)

Le fichier `docker-compose.yml` décrit tous les conteneurs à lancer. Avec une seule commande, Docker les crée tous, dans le bon ordre et avec les bons réglages. Chaque bloc sous `services:` correspond à un conteneur.

**WordPress** est un logiciel qui permet de créer un site web sans le coder. Il a besoin d'une base de données pour enregistrer ses pages, ses utilisateurs et ses réglages : nous utilisons **MariaDB**.

**Conteneur de la base de données de WordPress**

```yaml
  wordpress-db:
    image: mariadb:11
    restart: always
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wpuser
      MARIADB_PASSWORD: wppass
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - wordpress-db:/var/lib/mysql
```

- `image: mariadb:11` : le conteneur est créé à partir de l'image officielle MariaDB, version 11, téléchargée sur le Docker Hub.
- `restart: always` : si le conteneur s'arrête, ou si la VM redémarre, Docker le relance tout seul.
- `environment` : les réglages donnés au conteneur au démarrage. Ici, il crée une base nommée `wordpress` et un utilisateur `wpuser` avec son mot de passe. Le mot de passe root de la base est choisi au hasard, car on ne s'en sert pas.
- `volumes` : les données de la base sont enregistrées dans un **volume**, un espace de stockage géré par Docker et séparé du conteneur. Même si on supprime le conteneur, les données restent.

**Conteneur WordPress**

```yaml
  wordpress:
    image: wordpress:latest
    restart: always
    depends_on:
      - wordpress-db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: wordpress-db
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress
```

- `image: wordpress:latest` : la dernière version officielle de WordPress.
- `depends_on` : la base de données démarre avant WordPress.
- `ports: "8080:80"` : c'est le **mapping de ports**. WordPress écoute sur le port 80 à l'intérieur du conteneur, et on le rend accessible sur le port **8080 de la VM**. Depuis le réseau, on y accède donc avec `http://IP_VM:8080`.
- `environment` : les informations pour se connecter à la base. On met le même utilisateur, le même mot de passe et le même nom de base que dans `wordpress-db`. Pour l'adresse de la base (`WORDPRESS_DB_HOST`), on met simplement le nom du conteneur, `wordpress-db` : docker-compose crée un réseau commun où les conteneurs se trouvent entre eux par leur nom.

#### docker-compose.yml : partie Zabbix

![docker-compose.yml partie Zabbix](captures/12-compose-zabbix.png)

**Zabbix** est un outil de supervision : il surveille l'état des machines et des services du réseau, et prévient en cas de problème. Il fonctionne avec 3 conteneurs : sa base de données (**PostgreSQL**), le serveur qui collecte les informations, et le site web qui les affiche.

**Conteneur de la base de données de Zabbix**

```yaml
  zabbix-db:
    image: postgres:16-alpine
    restart: always
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbixpass
      POSTGRES_DB: zabbix
    volumes:
      - zabbix-db:/var/lib/postgresql/data
```

- `image: postgres:16-alpine` : PostgreSQL version 16, dans sa version Alpine, plus légère.
- `environment` : crée l'utilisateur `zabbix`, son mot de passe et la base `zabbix`.
- `volumes` : comme pour WordPress, les données sont gardées dans un volume.

**Conteneur du serveur Zabbix**

```yaml
  zabbix-server:
    image: zabbix/zabbix-server-pgsql:alpine-7.0-latest
    restart: always
    depends_on:
      - zabbix-db
    environment:
      DB_SERVER_HOST: zabbix-db
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbixpass
      POSTGRES_DB: zabbix
```

- `image` : le serveur Zabbix version 7.0, prévu pour fonctionner avec PostgreSQL (`pgsql`).
- `depends_on` : la base démarre avant le serveur.
- `environment` : l'adresse de la base (le nom du conteneur `zabbix-db`) et les identifiants pour s'y connecter. Au premier démarrage, le serveur crée automatiquement toutes les tables dont Zabbix a besoin.
- Ce conteneur n'a pas de `ports` : il n'a pas besoin d'être accessible depuis l'extérieur, seul le site web lui parle.

**Conteneur du site web de Zabbix**

```yaml
  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:alpine-7.0-latest
    restart: always
    depends_on:
      - zabbix-server
    ports:
      - "8081:8080"
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: zabbix-db
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbixpass
      POSTGRES_DB: zabbix
      PHP_TZ: Europe/Paris
```

- `image` : l'interface web de Zabbix 7.0, servie par le serveur web nginx.
- `ports: "8081:8080"` : le site écoute sur le port 8080 dans le conteneur, et on le rend accessible sur le port **8081 de la VM**. On n'a pas pu prendre 8080, car ce port est déjà utilisé par WordPress.
- `environment` : l'adresse du serveur Zabbix, l'adresse de la base et ses identifiants. `PHP_TZ` règle le fuseau horaire sur Paris, pour que les heures affichées soient justes.

**Déclaration des volumes**

```yaml
volumes:
  wordpress-db:
  zabbix-db:
```

Ce bloc crée les deux volumes utilisés par les bases de données.

#### Lancement des conteneurs

![Lancement des conteneurs](captures/13-compose-up-ps.png)

`docker-compose config --quiet` n'a rien affiché, ce qui confirme que la syntaxe du fichier est correcte. `docker-compose up -d` a ensuite téléchargé les 5 images et créé le réseau, les 2 volumes et les 5 conteneurs. `docker-compose ps` montre que les 5 conteneurs sont « Up ». Seuls WordPress (8080) et Zabbix (8081) sont accessibles depuis l'extérieur. Les bases de données (3306, 5432) et le serveur Zabbix (10051) restent internes au réseau Docker.

### 4. WordPress

#### Installation de WordPress

![Installation de WordPress](captures/14-wordpress-installation.png)

Depuis le navigateur de notre PC, nous avons ouvert `http://192.168.20.81:8080`, ce qui prouve que le mapping de port fonctionne. L'assistant d'installation de WordPress demande le titre du site, un identifiant administrateur, un mot de passe et une adresse mail.

#### Installation réussie

![Installation réussie](captures/15-wordpress-success.png)

WordPress confirme l'installation avec le message « Success! ». Il a créé ses tables dans la base MariaDB, ainsi que le compte `admin`.

#### Connexion à WordPress

![Connexion à WordPress](captures/16-wordpress-connexion.png)

Nous nous sommes connectés avec le compte `admin` créé à l'étape précédente.

#### Tableau de bord WordPress

![Tableau de bord WordPress](captures/17-wordpress-dashboard.png)

Le tableau de bord de WordPress 7.2 s'affiche : le site est fonctionnel et relié à sa base de données.

### 5. Zabbix

#### Connexion à Zabbix

![Connexion à Zabbix](captures/18-zabbix-connexion.png)

Nous avons ouvert `http://192.168.20.81:8081` et nous sommes connectés avec le compte par défaut de Zabbix, `Admin` / `zabbix`. En production, ce mot de passe doit être changé dès la première connexion.

#### Dashboard Zabbix

![Dashboard Zabbix](captures/19-zabbix-dashboard.png)

Le dashboard de **Zabbix 7.0.32** s'affiche. Le tableau « System information » indique que le serveur Zabbix fonctionne (« Zabbix server is running : Yes »). Le problème « Zabbix agent is not available » est normal : le serveur essaie de se superviser lui-même via un **agent Zabbix**, un petit programme installé sur les machines à surveiller pour remonter leurs informations. Nous n'en avons pas installé, car le sujet ne le demande pas.

### 6. Envoi du projet sur GitHub

#### Ajout et commit des fichiers

![Commit des fichiers](captures/20-git-commit.png)

Avec `git add`, nous avons ajouté `install_docker.sh` et `docker-compose.yml` à l'index, puis nous les avons enregistrés avec `git commit`. Git indique que `install_docker.sh` est enregistré avec le mode `100755`, c'est-à-dire exécutable.

#### Envoi sur GitHub

![git push](captures/21-git-push.png)

GitHub n'accepte plus les mots de passe pour les opérations Git. Nous avons donc utilisé un **token d'accès personnel** : un code généré sur GitHub, avec des droits limités (ici `repo`) et une durée de validité courte (7 jours), qui remplace le mot de passe. Le `git push` a envoyé notre commit sur GitHub, comme le montre la ligne `main -> main`.

#### Retrait du token de la configuration

![Retrait du token](captures/22-retrait-token.png)

Pour le push, nous avions placé le token dans l'URL du dépôt. Nous avons ensuite remis l'URL sans token avec `git remote set-url`, pour qu'il ne reste pas écrit en clair dans la configuration de git. Le token a ensuite été supprimé sur GitHub.

#### Historique des commits

![git log](captures/23-git-log.png)

`git log --oneline` affiche nos deux commits. `origin/main` pointe sur notre dernier commit : le dépôt GitHub est à jour avec notre VM.

---

## Conclusion

Ce TP nous a permis de mettre en place une chaîne complète de déploiement :

- une VM Debian minimale sur Proxmox ;
- un script bash qui installe Docker et docker-compose automatiquement ;
- deux applications (WordPress et Zabbix), chacune avec sa base de données, déployées avec un seul fichier `docker-compose.yml` ;
- un dépôt GitHub qui permet de tout réinstaller avec `git clone`, `./install_docker.sh` et `docker-compose up -d`.

Le projet peut ainsi être redéployé rapidement sur n'importe quelle VM Debian. Pour aller plus loin, on pourrait :

- sortir les mots de passe dans un fichier `.env` non versionné ;
- installer un agent Zabbix pour superviser la VM et les conteneurs ;
- automatiser le déploiement sur plusieurs machines avec Ansible.
