# Déploiement d'une Application Laravel avec Docker et Docker Compose (Persistant)

Ce tutoriel vous guidera à travers les étapes pour conteneuriser une application Laravel en utilisant Docker et Docker Compose. Nous mettrons en place un environnement de développement local robuste avec Nginx comme serveur web, PHP-FPM pour exécuter le code PHP, et MySQL pour la base de données, le tout avec une persistance des données.

## Table des Matières

1.  [Introduction](#1-introduction)
2.  [Prérequis](#2-prérequis)
3.  [Structure du Projet](#3-structure-du-projet)
4.  [Configuration des Fichiers Docker](#4-configuration-des-fichiers-docker)
    *   [Dockerfile pour PHP-FPM (`docker/php-fpm/Dockerfile`)](#dockerfile-pour-php-fpm-dockerphp-fpmdockerfile)
    *   [Configuration Nginx (`docker/nginx/default.conf`)](#configuration-nginx-dockernginxdefaultconf)
    *   [Fichier Docker Compose (`docker-compose.yml`)](#fichier-docker-compose-docker-composeyml)
5.  [Configuration du Fichier `.env` de Laravel](#5-configuration-du-fichier-env-de-laravel)
6.  [Construction et Démarrage de l'Environnement](#6-construction-et-démarrage-de-lenvironnement)
    *   [Étape 1: Placer les fichiers](#étape-1-placer-les-fichiers)
    *   [Étape 2: Démarrer les services Docker](#étape-2-démarrer-les-services-docker)
    *   [Étape 3: Installer les dépendances Composer](#étape-3-installer-les-dépendances-composer)
    *   [Étape 4: Générer la clé d'application Laravel](#étape-4-générer-la-clé-dapplication-laravel)
    *   [Étape 5: Exécuter les migrations de base de données](#étape-5-exécuter-les-migrations-de-base-de-données)
    *   [Étape 6: Accéder à votre application](#étape-6-accéder-à-votre-application)
7.  [Commandes Utiles de Docker Compose](#7-commandes-utiles-de-docker-compose)
8.  [Conseils et Dépannage](#8-conseils-et-dépannage)

---

## 1. Introduction

Ce tutoriel vous montrera comment créer un environnement de développement isolé et reproductible pour votre application Laravel en utilisant Docker. Nous utiliserons Docker Compose pour orchestrer plusieurs conteneurs :
*   **Nginx**: Le serveur web qui servira votre application.
*   **PHP-FPM**: Le processeur PHP qui exécutera votre code Laravel.
*   **MySQL**: La base de données pour votre application.
*   **Composer**: Pour gérer les dépendances PHP.
*   **Artisan**: Pour exécuter les commandes Laravel.

La persistance des données MySQL sera assurée par un volume Docker, garantissant que vos données ne sont pas perdues lorsque les conteneurs sont arrêtés ou recréés.

## 2. Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants :

*   **Docker Desktop** (ou Docker Engine et Docker Compose) installé sur votre machine.
*   Un **projet Laravel existant** (ou créez-en un nouveau avec `composer create-project laravel/laravel my-app`).

## 3. Structure du Projet

Pour une meilleure organisation, nous allons créer une structure de dossiers spécifique pour nos fichiers Docker.

```
.
├── app/                  # Votre projet Laravel (à la racine de votre projet)
│   ├── .env
│   ├── composer.json
│   ├── public/
│   └── ...
├── docker/
│   ├── nginx/
│   │   └── default.conf  # Configuration Nginx pour Laravel
│   └── php-fpm/
│       └── Dockerfile    # Dockerfile pour l'image PHP-FPM
└── docker-compose.yml    # Fichier principal Docker Compose
```

Placez votre projet Laravel existant dans le dossier `app/`. Si vous avez un projet Laravel à la racine de votre dépôt Git, vous pouvez simplement le déplacer dans un sous-dossier `app/` ou ajuster les chemins de volume dans `docker-compose.yml` en conséquence.

## 4. Configuration des Fichiers Docker

Nous allons créer les fichiers nécessaires pour nos services Docker.

### Dockerfile pour PHP-FPM (`docker/php-fpm/Dockerfile`)

Ce Dockerfile construira une image PHP-FPM personnalisée avec les extensions nécessaires pour Laravel.

Créez le fichier `docker/php-fpm/Dockerfile` et ajoutez le contenu suivant :

```dockerfile
# Utilise une image PHP-FPM officielle (choisissez la version appropriée, ex: 8.2-fpm-alpine)
FROM php:8.2-fpm-alpine

# Installe les dépendances système et les extensions PHP nécessaires pour Laravel
RUN apk add --no-cache \
    nginx \
    mysql-client \
    git \
    unzip \
    libzip-dev \
    libpng-dev \
    jpeg-dev \
    libwebp-dev \
    freetype-dev \
    icu-dev \
    # Ajoutez d'autres dépendances si votre projet en a besoin (ex: imagemagick, gd, intl)
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd intl zip opcache \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install gd

# Configure les permissions pour l'utilisateur www-data
# Cet utilisateur est souvent utilisé par PHP-FPM et Nginx
RUN addgroup -g 82 -S www-data && adduser -u 82 -D -S -G www-data www-data

# Définit le répertoire de travail à l'intérieur du conteneur
WORKDIR /var/www/html

# Expose le port 9000 pour PHP-FPM (port par défaut)
EXPOSE 9000

# Commande par défaut pour démarrer PHP-FPM
CMD ["php-fpm"]
```

**Explication :**
*   `FROM php:8.2-fpm-alpine`: Utilise une image PHP-FPM légère basée sur Alpine Linux. Vous pouvez changer la version de PHP selon vos besoins (ex: `php:8.1-fpm-alpine`).
*   `RUN apk add --no-cache ...`: Installe les paquets système nécessaires (comme `git`, `unzip`, `mysql-client`) et les bibliothèques requises pour les extensions PHP.
*   `&& docker-php-ext-install ...`: Installe les extensions PHP couramment utilisées par Laravel (PDO MySQL, Mbstring, Exif, etc.).
*   `WORKDIR /var/www/html`: Définit le répertoire de travail par défaut à l'intérieur du conteneur, où votre code Laravel sera monté.
*   `EXPOSE 9000`: Indique que le conteneur écoute sur le port 9000 pour les connexions PHP-FPM.
*   `CMD ["php-fpm"]`: La commande qui sera exécutée au démarrage du conteneur.

### Configuration Nginx (`docker/nginx/default.conf`)

Ce fichier configure Nginx pour servir votre application Laravel.

Créez le fichier `docker/nginx/default.conf` et ajoutez le contenu suivant :

```nginx
server {
    listen 80; # Nginx écoute sur le port 80
    server_name localhost; # Nom de domaine pour votre application (localhost pour le développement)
    root /var/www/html/public; # Le répertoire racine de votre application Laravel (le dossier public)

    # Ajoute des en-têtes de sécurité HTTP
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    index index.php index.html index.htm; # Ordre de recherche des fichiers d'index

    charset utf-8; # Jeu de caractères

    # Gère les requêtes pour les fichiers non trouvés (Laravel utilise index.php pour le routage)
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # Traite les fichiers PHP via PHP-FPM
    location ~ \.php$ {
        # fastcgi_pass pointe vers le service PHP-FPM dans Docker Compose et son port
        fastcgi_pass php-fpm:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params; # Inclut les paramètres FastCGI par défaut
    }

    # Empêche l'accès aux fichiers cachés (commençant par un point, sauf .well-known)
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

**Explication :**
*   `listen 80`: Nginx écoute sur le port 80.
*   `root /var/www/html/public`: Définit le répertoire `public` de votre projet Laravel comme racine du document.
*   `location /` et `try_files`: Permet à Laravel de gérer toutes les requêtes via son fichier `index.php`, ce qui est essentiel pour le routage.
*   `location ~ \.php$`: Envoie toutes les requêtes pour les fichiers `.php` au service `php-fpm` sur le port 9000. Notez que `php-fpm` est le nom du service défini dans `docker-compose.yml`.

### Fichier Docker Compose (`docker-compose.yml`)

Ce fichier orchestre tous les services de votre application. Créez le fichier `docker-compose.yml` à la racine de votre projet (à côté du dossier `app/`) et ajoutez le contenu suivant :

```yaml
version: '3.8' # Version de la spécification Docker Compose

services:
  # Service Nginx (serveur web)
  nginx:
    image: nginx:stable-perl # Utilise l'image nginx:stable-perl
    container_name: laravel_nginx # Nom du conteneur
    ports:
      - "80:80" # Mappe le port 80 du conteneur au port 80 de l'hôte
    volumes:
      - ./app:/var/www/html # Monte le code de l'application Laravel dans le conteneur
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf # Monte la configuration Nginx personnalisée
    depends_on:
      - php-fpm # S'assure que PHP-FPM démarre avant Nginx
    networks:
      - laravel_network # Connecte Nginx au réseau partagé

  # Service PHP-FPM (processeur PHP)
  php-fpm:
    build:
      context: ./docker/php-fpm # Chemin vers le Dockerfile de PHP-FPM
      dockerfile: Dockerfile
    container_name: laravel_php_fpm # Nom du conteneur
    volumes:
      - ./app:/var/www/html # Monte le code de l'application Laravel
    networks:
      - laravel_network # Connecte PHP-FPM au réseau partagé

  # Service MySQL (base de données)
  mysql:
    image: mysql:8.0 # Utilise une image MySQL 8.0 (vous pouvez choisir une autre version)
    container_name: laravel_mysql # Nom du conteneur
    environment: # Variables d'environnement pour la configuration MySQL
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD} # Mot de passe root (lu depuis .env de l'hôte)
      MYSQL_DATABASE: ${DB_DATABASE}     # Nom de la base de données (lu depuis .env de l'hôte)
      MYSQL_USER: ${DB_USERNAME}         # Nom d'utilisateur (lu depuis .env de l'hôte)
      MYSQL_PASSWORD: ${DB_PASSWORD}     # Mot de passe utilisateur (lu depuis .env de l'hôte)
      MYSQL_ALLOW_EMPTY_PASSWORD: "yes"  # Permet un mot de passe vide si DB_PASSWORD est vide
    volumes:
      - db_data:/var/lib/mysql # Volume persistant pour les données de la base de données
    ports:
      - "3306:3306" # Mappe le port 3306 du conteneur au port 3306 de l'hôte (optionnel, pour accès externe)
    networks:
      - laravel_network # Connecte MySQL au réseau partagé

  # Service Composer (pour exécuter composer install/update)
  composer:
    image: composer:latest # Utilise l'image officielle de Composer
    container_name: laravel_composer # Nom du conteneur
    volumes:
      - ./app:/app # Monte le code de l'application Laravel dans le répertoire de travail de Composer
    working_dir: /app # Définit le répertoire de travail
    command: install --ignore-platform-reqs --no-interaction --no-autoloader --no-scripts --prefer-dist # Commande par défaut
    networks:
      - laravel_network # Connecte Composer au réseau partagé

  # Service Artisan (pour exécuter des commandes Laravel comme migrations, tinker, etc.)
  artisan:
    build:
      context: ./docker/php-fpm # Utilise le même Dockerfile que PHP-FPM
      dockerfile: Dockerfile
    container_name: laravel_artisan # Nom du conteneur
    volumes:
      - ./app:/var/www/html # Monte le code de l'application Laravel
    working_dir: /var/www/html # Définit le répertoire de travail
    entrypoint: ["php", "/var/www/html/artisan"] # Point d'entrée pour les commandes Artisan
    networks:
      - laravel_network # Connecte Artisan au réseau partagé
    depends_on:
      - mysql # S'assure que MySQL est démarré avant d'exécuter des commandes Artisan

# Volumes persistants
volumes:
  db_data: # Volume nommé pour les données MySQL. Docker gérera ce volume.

# Réseau personnalisé
networks:
  laravel_network:
    driver: bridge # Utilise un réseau de type "bridge" pour que les services puissent communiquer entre eux
```

**Explication des services :**
*   **`nginx`**:
    *   `image: nginx:stable-perl`: Utilise l'image Nginx officielle.
    *   `ports: - "80:80"`: Mappe le port 80 du conteneur au port 80 de votre machine hôte, rendant l'application accessible via `http://localhost`.
    *   `volumes`: Monte votre code Laravel (`./app`) dans le conteneur et la configuration Nginx personnalisée.
    *   `depends_on: - php-fpm`: Indique que Nginx ne doit démarrer qu'après PHP-FPM.
*   **`php-fpm`**:
    *   `build: ./docker/php-fpm`: Indique à Docker Compose de construire l'image à partir du Dockerfile que nous avons créé.
    *   `volumes: - ./app:/var/www/html`: Monte votre code Laravel dans le conteneur PHP-FPM.
*   **`mysql`**:
    *   `image: mysql:8.0`: Utilise l'image MySQL 8.0.
    *   `environment`: Définit les variables d'environnement pour configurer la base de données (nom, utilisateur, mot de passe). Ces valeurs seront lues depuis le fichier `.env` de votre hôte.
    *   `volumes: - db_data:/var/lib/mysql`: C'est la clé de la persistance. `db_data` est un volume nommé Docker qui stockera les données de MySQL même si le conteneur est supprimé.
    *   `ports: - "3306:3306"`: Optionnel, permet d'accéder à la base de données MySQL depuis votre machine hôte (par exemple, avec un client comme DBeaver ou MySQL Workbench).
*   **`composer`**: Un service utilitaire pour exécuter les commandes Composer. Il monte votre code Laravel et exécute `composer install` par défaut.
*   **`artisan`**: Un service utilitaire pour exécuter les commandes Artisan de Laravel. Il utilise la même image que `php-fpm` et définit `php artisan` comme point d'entrée.

**Volumes et Réseaux :**
*   **`volumes: db_data:`**: Définit un volume nommé `db_data`. Docker gérera ce volume, et il sera utilisé par le service `mysql` pour stocker ses données de manière persistante.
*   **`networks: laravel_network:`**: Crée un réseau Docker personnalisé. Tous les services connectés à ce réseau peuvent communiquer entre eux en utilisant leurs noms de service (par exemple, `nginx` peut communiquer avec `php-fpm` en utilisant `php-fpm:9000`).

## 5. Configuration du Fichier `.env` de Laravel

Votre application Laravel doit savoir comment se connecter à la base de données MySQL qui tourne dans Docker. Ouvrez le fichier `.env` à la racine de votre projet Laravel (`app/.env`) et assurez-vous que les paramètres de connexion à la base de données sont configurés comme suit :

```dotenv
APP_NAME="Laravel Docker"
APP_ENV=local
APP_KEY=base64:YOUR_APP_KEY_HERE # Générez avec `php artisan key:generate`
APP_DEBUG=true
APP_URL=http://localhost

# Configuration de la base de données
DB_CONNECTION=mysql
DB_HOST=mysql # Le nom du service MySQL dans docker-compose.yml
DB_PORT=3306
DB_DATABASE=laravel_db # Nom de la base de données (doit correspondre à MYSQL_DATABASE dans docker-compose.yml)
DB_USERNAME=laravel_user # Nom d'utilisateur (doit correspondre à MYSQL_USER dans docker-compose.yml)
DB_PASSWORD=secret # Mot de passe (doit correspondre à MYSQL_PASSWORD dans docker-compose.yml)

# ... autres configurations Laravel ...
```

**Important :**
*   `DB_HOST=mysql`: C'est crucial. Au lieu d'utiliser `127.0.0.1` ou `localhost`, nous utilisons le nom du service MySQL tel que défini dans `docker-compose.yml`. Docker Compose gère la résolution de noms au sein de son réseau.
*   Assurez-vous que `DB_DATABASE`, `DB_USERNAME`, et `DB_PASSWORD` correspondent aux valeurs que vous avez définies dans la section `environment` du service `mysql` dans votre `docker-compose.yml`.

## 6. Construction et Démarrage de l'Environnement

Maintenant que tous les fichiers de configuration sont en place, nous pouvons construire et démarrer notre environnement Docker.

### Étape 1: Placer les fichiers

Assurez-vous que votre structure de fichiers ressemble à ceci :

```
.
├── docker-compose.yml
├── app/
│   ├── .env
│   ├── ... votre projet Laravel ...
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   └── php-fpm/
│       └── Dockerfile
```

### Étape 2: Démarrer les services Docker

Ouvrez votre terminal, naviguez jusqu'à la racine de votre projet (là où se trouve `docker-compose.yml`) et exécutez la commande suivante :

```bash
docker-compose up -d --build
```

*   `up`: Démarre les services définis dans `docker-compose.yml`.
*   `-d`: (detached mode) Exécute les conteneurs en arrière-plan.
*   `--build`: Force la reconstruction des images si des changements ont été apportés aux Dockerfiles. C'est important lors de la première exécution ou après des modifications dans les Dockerfiles.

Cela prendra un certain temps lors de la première exécution car Docker doit télécharger les images de base et construire l'image PHP-FPM.

Vous pouvez vérifier l'état de vos conteneurs avec :

```bash
docker-compose ps
```

Vous devriez voir `nginx`, `php-fpm`, et `mysql` avec le statut `Up`.

### Étape 3: Installer les dépendances Composer

Une fois les services démarrés, vous devez installer les dépendances de votre projet Laravel. Nous utiliserons le service `composer` que nous avons défini :

```bash
docker-compose run --rm composer install
```

*   `docker-compose run`: Exécute une commande ponctuelle dans un nouveau conteneur basé sur le service spécifié.
*   `--rm`: Supprime le conteneur après son exécution (utile pour les tâches ponctuelles comme Composer).
*   `composer install`: La commande Composer à exécuter.

### Étape 4: Générer la clé d'application Laravel

Laravel nécessite une clé d'application pour des raisons de sécurité. Générez-la en utilisant le service `artisan` :

```bash
docker-compose run --rm artisan key:generate
```

Cela mettra à jour votre fichier `app/.env` avec une nouvelle clé `APP_KEY`.

### Étape 5: Exécuter les migrations de base de données

Si votre application Laravel a des migrations de base de données, exécutez-les maintenant :

```bash
docker-compose run --rm artisan migrate
```

### Étape 6: Accéder à votre application

Votre application Laravel devrait maintenant être accessible via votre navigateur à l'adresse :

```
http://localhost
```

Si tout est configuré correctement, vous devriez voir la page d'accueil de votre application Laravel.

## 7. Commandes Utiles de Docker Compose

Voici quelques commandes `docker-compose` courantes que vous utiliserez :

*   **Démarrer les services (en arrière-plan) :**
    ```bash
    docker-compose up -d
    ```
*   **Arrêter les services :**
    ```bash
    docker-compose stop
    ```
*   **Arrêter et supprimer les conteneurs, réseaux et volumes (attention, cela efface les données de la base de données si le volume `db_data` est supprimé) :**
    ```bash
    docker-compose down
    # Pour supprimer aussi les volumes (efface les données persistantes !)
    docker-compose down -v
    ```
*   **Voir l'état des services :**
    ```bash
    docker-compose ps
    ```
*   **Voir les logs de tous les services (ou d'un service spécifique) :**
    ```bash
    docker-compose logs -f
    docker-compose logs -f php-fpm
    ```
*   **Exécuter une commande dans un conteneur en cours d'exécution :**
    ```bash
    docker-compose exec php-fpm bash # Accéder au shell du conteneur PHP-FPM
    docker-compose exec mysql mysql -u root -p # Accéder à la console MySQL
    ```

## 8. Conseils et Dépannage

*   **Permissions des fichiers Laravel :** Si vous rencontrez des erreurs de permission (par exemple, `storage` ou `bootstrap/cache` non inscriptibles), cela peut être dû aux utilisateurs Docker. Dans ce setup, PHP-FPM et Nginx utilisent l'utilisateur `www-data`. Assurez-vous que les répertoires `storage` et `bootstrap/cache` de votre projet Laravel ont les permissions appropriées (par exemple, `chmod -R 775 storage bootstrap/cache` et `chown -R www-data:www-data storage bootstrap/cache` si vous exécutez ces commandes *à l'intérieur du conteneur* ou via un script d'entrée). Cependant, avec les volumes de montage, les permissions peuvent parfois être gérées par l'utilisateur de votre hôte. Si vous avez des problèmes, essayez de donner des permissions plus larges temporairement (`chmod -R 777 storage bootstrap/cache`) pour voir si c'est un problème de permission, puis affinez.
*   **Version de PHP :** Assurez-vous que la version de PHP dans votre `docker/php-fpm/Dockerfile` correspond à celle requise par votre projet Laravel.
*   **Cache Laravel :** Après des modifications de code, vous devrez peut-être vider le cache Laravel :
    ```bash
    docker-compose run --rm artisan cache:clear
    docker-compose run --rm artisan config:clear
    docker-compose run --rm artisan view:clear
    ```
*   **XDebug :** Pour le débogage, vous devrez ajouter la configuration XDebug à votre `docker/php-fpm/Dockerfile` et configurer votre IDE.
*   **Environnement de production :** Ce setup est excellent pour le développement. Pour la production, des considérations supplémentaires sont nécessaires, comme la gestion des secrets, l'optimisation des images, la surveillance, la gestion des logs centralisée, et potentiellement l'utilisation de volumes nommés pour le code source pour une meilleure performance et sécurité.

Ce tutoriel devrait vous fournir une base solide pour développer vos applications Laravel avec Docker et Docker Compose de manière efficace et persistante.
