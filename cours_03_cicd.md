# Cours 03 - CI/CD avec Docker et GitLab CI
## Projet fil rouge : SkillHub Tickets

> L'objectif : faire passer l'application du stade "ça marche sur ma machine" au stade "ça tourne partout, automatiquement".

## Table des matières

1. [Qu'est-ce que la CI/CD](#1-quest-ce-que-la-cicd)
2. [Docker - Concepts fondamentaux](#2-docker---concepts-fondamentaux)
3. [Les commandes Docker essentielles](#3-les-commandes-docker-essentielles)
4. [Le Dockerfile - Expliqué mot par mot](#4-le-dockerfile---expliqué-mot-par-mot)
5. [Docker Compose - Expliqué mot par mot](#5-docker-compose---expliqué-mot-par-mot)
6. [GitLab CI/CD - Le fichier .gitlab-ci.yml](#6-gitlab-cicd---le-fichier-gitlab-ciyml)
7. [Les variables et secrets dans GitLab](#7-les-variables-et-secrets-dans-gitlab)
8. [Le déploiement vers un serveur distant](#8-le-déploiement-vers-un-serveur-distant)
9. [Workflow complet du projet](#9-workflow-complet-du-projet)
10. [Checklist de vérification](#10-checklist-de-vérification)

---

## 1. Qu'est-ce que la CI/CD

### Définitions

**CI - Continuous Integration (Intégration Continue)**
= Vérifier automatiquement que le code fonctionne à chaque modification.

Quand un développeur pousse du code sur GitLab :
1. GitLab CI installe les dépendances
2. Lance les tests automatiquement
3. Si un test échoue, la pipeline échoue = on est alerté immédiatement

**CD - Continuous Delivery/Deployment (Livraison/Déploiement Continu)**
= Déployer automatiquement l'application sur un serveur.

### Pourquoi c'est important ?

| Sans CI/CD | Avec CI/CD |
|------------|------------|
| "Ça marchait sur ma machine" | Environnement identique partout |
| Tests oubliés | Tests lancés automatiquement |
| Déploiement manuel risqué | Déploiement automatisé et reproductible |
| Bugs découverts en production | Bugs détectés avant la mise en ligne |

### La chaîne CI/CD complète

```
Développeur pousse le code (git push)
        ↓
GitLab CI déclenche la pipeline
        ↓
Étape 1 : Installation des dépendances (composer install)
        ↓
Étape 2 : Exécution des tests (php bin/phpunit)
        ↓
    Tests OK ?
   ↙         ↘
  NON         OUI
Pipeline    Étape 3 : Build Docker
échoue           ↓
               Étape 4 : Déploiement sur le serveur
                         (SSH + git pull + docker compose up)
```

---

## 2. Docker - Concepts fondamentaux

### Qu'est-ce que Docker ?

**Docker** est un outil qui permet de créer des **conteneurs** : des environnements isolés et reproductibles qui contiennent exactement ce dont l'application a besoin.

### Les 3 concepts clés

| Concept | Analogie | Explication |
|---------|----------|-------------|
| **Image** | Recette de cuisine | Blueprint immuable qui décrit l'environnement |
| **Conteneur** | Plat cuisiné | Instance en cours d'exécution d'une image |
| **Volume** | Livre de comptes | Données persistantes partagées entre conteneur et hôte |

### Image vs Conteneur

```
Dockerfile (instructions)
    ↓ docker build
Image (snapshot figé)
    ↓ docker run
Conteneur (en cours d'exécution)
```

**Analogie :** L'image est le plan d'architecte, le conteneur est la maison construite.

### Les avantages de Docker

1. **Reproductibilité** : même environnement partout (dev, test, production)
2. **Isolation** : chaque service dans son propre conteneur
3. **Portabilité** : fonctionne sur Linux, Mac, Windows
4. **Rapidité** : démarrage en quelques secondes

---

## 3. Les commandes Docker essentielles

### Commandes de base

```bash
# Vérifier que Docker est installé
docker --version
docker compose version

# Télécharger une image depuis Docker Hub
docker pull php:8.2-fpm

# Lister les images téléchargées
docker images

# Lister les conteneurs en cours d'exécution
docker ps

# Lister TOUS les conteneurs (même arrêtés)
docker ps -a
```

### Commandes de construction et exécution

```bash
# Construire une image depuis un Dockerfile
# -t = tag (nom de l'image)
# . = répertoire du Dockerfile (point = répertoire courant)
docker build -t skillhub-tickets:latest .

# Lancer un conteneur
# -d = détaché (arrière-plan)
# -p = port (hôte:conteneur)
# --name = nom du conteneur
docker run -d -p 8080:80 --name mon-app skillhub-tickets:latest

# Arrêter un conteneur
docker stop mon-app

# Supprimer un conteneur
docker rm mon-app

# Supprimer une image
docker rmi skillhub-tickets:latest
```

### Commandes d'inspection et debug

```bash
# Voir les logs d'un conteneur
docker logs mon-app

# Suivre les logs en temps réel
docker logs -f mon-app

# Entrer dans un conteneur en cours d'exécution
# -it = interactif + terminal
# bash = shell à lancer
docker exec -it mon-app bash

# Inspecter les détails d'un conteneur
docker inspect mon-app

# Voir les ressources utilisées
docker stats
```

### Commandes Docker Compose

```bash
# Lancer tous les services définis dans docker-compose.yaml
# -d = en arrière-plan (détaché)
docker compose up -d

# Lancer et reconstruire les images si nécessaire
docker compose up -d --build

# Arrêter tous les services
docker compose down

# Arrêter et supprimer les volumes
docker compose down -v

# Voir les logs de tous les services
docker compose logs

# Voir les logs d'un service spécifique
docker compose logs app

# Suivre les logs en temps réel
docker compose logs -f

# Exécuter une commande dans un service
docker compose exec app bash
docker compose exec app php bin/console cache:clear

# Vérifier l'état des services
docker compose ps

# Redémarrer un service
docker compose restart app
```

### Commandes de nettoyage

```bash
# Supprimer tous les conteneurs arrêtés
docker container prune

# Supprimer toutes les images non utilisées
docker image prune

# Supprimer tout ce qui n'est pas utilisé (conteneurs, images, volumes, réseaux)
docker system prune

# Voir l'espace utilisé par Docker
docker system df
```

---

## 4. Le Dockerfile - Expliqué mot par mot

### Structure générale

Un **Dockerfile** est un fichier texte qui contient les instructions pour construire une image Docker. Chaque ligne est une **instruction** qui crée une nouvelle couche dans l'image.

### Dockerfile pour Symfony 7.4

```dockerfile
# syntax=docker/dockerfile:1

# =============================================
# ÉTAPE 1 : IMAGE DE BASE
# =============================================

# FROM : définit l'image de base
# php:8.2-fpm = image officielle PHP 8.2 avec FPM (FastCGI Process Manager)
# FPM = gestionnaire de processus PHP, requis avec Nginx
FROM php:8.2-fpm

# =============================================
# ÉTAPE 2 : INSTALLATION DES DÉPENDANCES SYSTÈME
# =============================================

# RUN : exécute une commande pendant la construction de l'image
# apt-get update = met à jour la liste des paquets disponibles
# apt-get install -y = installe des paquets Linux sans demander confirmation
# \ = continue la commande sur la ligne suivante (lisibilité)
# && = enchaîne les commandes (la suivante s'exécute seulement si la précédente réussit)
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    libzip-dev \
    libpq-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# =============================================
# ÉTAPE 3 : INSTALLATION DES EXTENSIONS PHP
# =============================================

# docker-php-ext-install : commande spéciale de l'image PHP officielle
# installe des extensions PHP compilées
# pdo_mysql = connexion MySQL
# mbstring = manipulation de chaînes multi-octets
# zip = compression ZIP
# exif = données EXIF des images
# bcmath = calculs de haute précision
# gd = manipulation d'images
RUN docker-php-ext-install pdo_mysql mbstring zip exif bcmath gd

# opcache = cache de bytecode PHP (améliore les performances)
RUN docker-php-ext-install opcache

# =============================================
# ÉTAPE 4 : INSTALLATION DE COMPOSER
# =============================================

# Copie le binaire Composer depuis son image officielle
# --from=composer:latest = image source
# /usr/bin/composer = destination dans notre image
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# =============================================
# ÉTAPE 5 : CONFIGURATION DU RÉPERTOIRE DE TRAVAIL
# =============================================

# WORKDIR : définit le répertoire de travail pour les commandes suivantes
# Toutes les commandes RUN, COPY, CMD suivantes s'exécutent depuis ce dossier
WORKDIR /var/www/html

# =============================================
# ÉTAPE 6 : COPIE DES FICHIERS DU PROJET
# =============================================

# COPY : copie des fichiers de la machine hôte vers l'image
# COPY source destination
# ./ = tout le répertoire courant de la machine hôte
# ./ = dans /var/www/html (WORKDIR)

# Copier d'abord uniquement composer.json pour profiter du cache Docker
# (si composer.json ne change pas, cette couche est mise en cache)
COPY composer.json composer.lock ./

# =============================================
# ÉTAPE 7 : INSTALLATION DES DÉPENDANCES PHP
# =============================================

# composer install = installe les dépendances PHP
# --no-dev = n'installe pas les dépendances de développement (production)
# --optimize-autoloader = optimise l'autoloader pour la production
# --no-interaction = pas de questions interactives
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Copier le reste du code source
COPY . .

# =============================================
# ÉTAPE 8 : PERMISSIONS
# =============================================

# Donne les droits d'écriture sur les dossiers var/ et public/
# www-data = utilisateur du serveur web (Nginx/Apache)
# chown -R = change le propriétaire récursivement
RUN chown -R www-data:www-data /var/www/html/var
RUN chown -R www-data:www-data /var/www/html/public

# =============================================
# ÉTAPE 9 : EXPOSITION DU PORT
# =============================================

# EXPOSE : documente le port utilisé par le conteneur
# (ne publie pas réellement le port, c'est informatif)
# 9000 = port par défaut de PHP-FPM
EXPOSE 9000

# =============================================
# ÉTAPE 10 : COMMANDE DE DÉMARRAGE
# =============================================

# CMD : commande lancée quand le conteneur démarre
# ["php-fpm"] = lance PHP-FPM
# Différence avec RUN : CMD est exécuté au démarrage, pas à la construction
CMD ["php-fpm"]
```

### Dockerfile multi-stage (optimisé pour la production)

```dockerfile
# =============================================
# STAGE 1 : Construction (builder)
# =============================================
# AS builder = nom de l'étape, utilisable plus tard
FROM php:8.2-fpm AS builder

RUN apt-get update && apt-get install -y \
    git zip unzip libzip-dev \
    && apt-get clean

RUN docker-php-ext-install pdo_mysql zip

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /app

# Installe toutes les dépendances (y compris dev)
COPY composer.json composer.lock ./
RUN composer install --no-interaction

COPY . .

# =============================================
# STAGE 2 : Production (image finale légère)
# =============================================
FROM php:8.2-fpm AS production

# Copie seulement les fichiers nécessaires depuis le builder
# --from=builder = copie depuis l'étape "builder"
COPY --from=builder /app /var/www/html

WORKDIR /var/www/html

# Installe seulement les dépendances de production
RUN composer install --no-dev --optimize-autoloader --no-interaction

EXPOSE 9000
CMD ["php-fpm"]
```

### Fichier .dockerignore

```
# .dockerignore - fichiers à ne PAS copier dans l'image
# Fonctionne comme .gitignore

.git
.gitignore
docker-compose.yaml
docker-compose.dev.yaml
Dockerfile
*.md
var/cache/
var/log/
vendor/
node_modules/
.env.local
.env.*.local
tests/
```

### Tableau des instructions Dockerfile

| Instruction | Rôle | Exemple |
|-------------|------|---------|
| `FROM` | Image de base | `FROM php:8.2-fpm` |
| `RUN` | Exécute une commande à la construction | `RUN apt-get install -y git` |
| `COPY` | Copie des fichiers hôte vers image | `COPY . /var/www/html` |
| `WORKDIR` | Définit le répertoire de travail | `WORKDIR /var/www/html` |
| `EXPOSE` | Documente le port exposé | `EXPOSE 9000` |
| `CMD` | Commande lancée au démarrage | `CMD ["php-fpm"]` |
| `ENV` | Définit une variable d'environnement | `ENV APP_ENV=prod` |
| `ARG` | Variable de construction (build-time) | `ARG VERSION=7.4` |

---

## 5. Docker Compose - Expliqué mot par mot

### Qu'est-ce que Docker Compose ?

**Docker Compose** orchestre plusieurs conteneurs qui fonctionnent ensemble. Pour Symfony, on a besoin au minimum de :
- Un conteneur **PHP-FPM** (l'application)
- Un conteneur **Nginx** (serveur web)
- Un conteneur **MySQL** (la base de données)

### docker-compose.yaml complet et annoté

```yaml
# docker-compose.yaml

# version : version du format Docker Compose (3.8 est stable et largement supporté)
version: '3.8'

# services : liste de tous les conteneurs à lancer
services:

  # =============================================
  # SERVICE 1 : Application PHP-FPM
  # =============================================
  app:
    # build : construit l'image depuis un Dockerfile local
    build:
      # context : dossier contenant le Dockerfile (. = répertoire courant)
      context: .
      # dockerfile : nom du fichier Dockerfile à utiliser
      dockerfile: Dockerfile
      # target : étape multi-stage à utiliser (optionnel)
      target: production

    # container_name : nom du conteneur (sinon Docker génère un nom aléatoire)
    container_name: skillhub_app

    # volumes : dossiers partagés entre hôte et conteneur
    # format : "chemin_hôte:chemin_conteneur"
    # Le code source est partagé -> modifications visibles immédiatement
    volumes:
      - .:/var/www/html
      # named volume : données persistantes gérées par Docker
      - app_cache:/var/www/html/var/cache

    # environment : variables d'environnement du conteneur
    environment:
      APP_ENV: prod
      APP_SECRET: ${APP_SECRET}
      DATABASE_URL: "mysql://utilisateur:${MYSQL_PASSWORD}@bdd:3306/${MYSQL_DATABASE}"

    # env_file : charge des variables depuis un fichier .env
    env_file:
      - .env

    # depends_on : ce service démarre seulement après le service bdd
    depends_on:
      bdd:
        # condition : attend que le service bdd soit "sain" (health check ok)
        condition: service_healthy

    # networks : réseaux auxquels appartient ce conteneur
    networks:
      - reseau_skillhub

    # restart : politique de redémarrage
    # unless-stopped = redémarre sauf si arrêté manuellement
    restart: unless-stopped

  # =============================================
  # SERVICE 2 : Base de données MySQL
  # =============================================
  bdd:
    # image : utilise une image existante depuis Docker Hub (pas de build local)
    image: mysql:8.0

    container_name: skillhub_bdd

    # environment : configuration de MySQL
    environment:
      # Mot de passe root MySQL
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      # Nom de la base de données créée automatiquement au premier démarrage
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      # Utilisateur de l'application (moins de droits que root)
      MYSQL_USER: ${MYSQL_USER}
      # Mot de passe de l'utilisateur
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    # volumes : persistance des données MySQL
    # Si le conteneur est supprimé, les données restent dans le volume nommé
    volumes:
      - donnees_mysql:/var/lib/mysql

    # ports : rend le port MySQL accessible depuis la machine hôte
    # format : "port_hôte:port_conteneur"
    ports:
      - "3306:3306"

    # healthcheck : vérifie que MySQL est prêt à accepter des connexions
    healthcheck:
      # test : commande exécutée pour vérifier la santé du service
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      # interval : fréquence des vérifications
      interval: 10s
      # timeout : délai maximum d'attente de réponse
      timeout: 5s
      # retries : nombre d'essais avant de déclarer le service "unhealthy"
      retries: 5

    networks:
      - reseau_skillhub

    restart: unless-stopped

  # =============================================
  # SERVICE 3 : Nginx (serveur web)
  # =============================================
  nginx:
    # image officielle Nginx version stable légère (alpine = image minimaliste)
    image: nginx:stable-alpine

    container_name: skillhub_nginx

    # ports : exposition du port 80 vers la machine hôte
    ports:
      - "80:80"

    volumes:
      # Configuration Nginx personnalisée (remplace la config par défaut)
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
      # Partage le code source pour servir les fichiers statiques
      - .:/var/www/html

    # Nginx dépend de PHP-FPM (app)
    depends_on:
      - app

    networks:
      - reseau_skillhub

    restart: unless-stopped

# =============================================
# RÉSEAUX
# =============================================
# networks : réseaux virtuels Docker
# Les conteneurs dans le même réseau peuvent communiquer par leur nom de service
# Ex: depuis "nginx", on accède à "app" via l'hôte "app:9000"
networks:
  reseau_skillhub:
    # driver : type de réseau Docker
    # bridge = réseau pont (par défaut, isolé de la machine hôte)
    driver: bridge

# =============================================
# VOLUMES NOMMÉS
# =============================================
# volumes : volumes persistants gérés par Docker
# Les données survivent même si les conteneurs sont supprimés
volumes:
  donnees_mysql:
    driver: local
  app_cache:
    driver: local
```

### Configuration Nginx (docker/nginx/default.conf)

```nginx
server {
    # Port d'écoute du serveur Nginx
    listen 80;

    # Répertoire racine : seul le dossier public/ est accessible
    root /var/www/html/public;

    # Fichier d'index par défaut
    index index.php;

    # Gestion des URLs propres Symfony (routing)
    location / {
        # try_files : cherche d'abord le fichier exact, puis le dossier,
        # sinon passe tout à index.php (le front controller Symfony)
        try_files $uri $uri/ /index.php$is_args$args;
    }

    # Délègue les fichiers PHP à PHP-FPM
    location ~ \.php$ {
        # fastcgi_pass : adresse du service PHP-FPM
        # "app" = nom du service dans docker-compose.yaml
        # 9000 = port PHP-FPM
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
    }

    # Interdit l'accès aux fichiers .htaccess
    location ~ /\.ht {
        deny all;
    }
}
```

### Fichier .env pour Docker

```dotenv
# .env (ne pas versionner avec les vraies valeurs en production)
# Utiliser .env.example pour versionner les noms de variables sans valeurs

APP_ENV=prod
APP_SECRET=changez_cette_valeur_en_production

MYSQL_ROOT_PASSWORD=root_secret
MYSQL_DATABASE=skillhub_tickets
MYSQL_USER=skillhub_user
MYSQL_PASSWORD=skillhub_password
```

### Lancer l'application complète

```bash
# Construire et lancer tous les services
docker compose up -d --build

# Vérifier que tout tourne
docker compose ps

# Exécuter les migrations
docker compose exec app php bin/console doctrine:migrations:migrate --no-interaction

# Charger les fixtures (dev uniquement)
docker compose exec app php bin/console doctrine:fixtures:load --no-interaction

# Voir les logs de tous les services
docker compose logs -f

# Accéder à l'application
# http://localhost:80
```

---

## 6. GitLab CI/CD - Le fichier .gitlab-ci.yml

### Qu'est-ce que GitLab CI ?

**GitLab CI** est un système d'intégration continue intégré à GitLab. Il lit le fichier `.gitlab-ci.yml` à la racine du projet et exécute automatiquement des tâches (appelées **jobs**) quand on pousse du code.

### Vocabulaire GitLab CI

| Terme | Définition |
|-------|------------|
| **Pipeline** | L'ensemble du processus CI/CD déclenché par un push |
| **Stage** | Une étape de la pipeline (ex: installation, test, build) |
| **Job** | Une tâche concrète dans une étape (ex: lancer phpunit) |
| **Runner** | Le serveur qui exécute les jobs |
| **Artifact** | Fichier produit par un job et transmis aux jobs suivants |
| **Cache** | Fichiers réutilisés entre les pipelines pour accélérer |

### .gitlab-ci.yml complet et annoté

```yaml
# .gitlab-ci.yml
# Ce fichier doit être à la RACINE du projet

# =============================================
# IMAGE PAR DÉFAUT
# =============================================
# image : image Docker utilisée pour exécuter les jobs
# Tous les jobs utilisent cette image sauf indication contraire
image: php:8.2-fpm

# =============================================
# VARIABLES GLOBALES
# =============================================
# variables : variables d'environnement disponibles dans tous les jobs
variables:
  COMPOSER_NO_INTERACTION: "1"
  COMPOSER_ALLOW_SUPERUSER: "1"
  MYSQL_ROOT_PASSWORD: root_test
  MYSQL_DATABASE: skillhub_test
  MYSQL_USER: test_user
  MYSQL_PASSWORD: test_password
  DATABASE_URL: "mysql://test_user:test_password@mysql:3306/skillhub_test"
  APP_ENV: test

# =============================================
# CACHE
# =============================================
# cache : fichiers mis en cache entre les pipelines pour accélérer
cache:
  # key : identifiant du cache (un cache par branche)
  # $CI_COMMIT_BRANCH = variable GitLab automatique = nom de la branche
  key: "$CI_COMMIT_BRANCH"
  paths:
    - vendor/     # Met vendor/ en cache pour éviter de tout re-télécharger

# =============================================
# STAGES : ORDRE DES ÉTAPES
# =============================================
# Si une étape échoue, les étapes suivantes ne s'exécutent pas
stages:
  - installation    # 1. Installer les dépendances
  - verification    # 2. Lancer les tests
  - build           # 3. Construire l'image Docker
  - deploiement     # 4. Déployer sur le serveur

# =============================================
# JOB 1 : INSTALLATION DES DÉPENDANCES
# =============================================
installer_dependances:
  # stage : indique dans quelle étape ce job s'exécute
  stage: installation

  # before_script : commandes exécutées AVANT le script principal
  # Permet de préparer l'environnement
  before_script:
    - apt-get update -qq && apt-get install -y -qq git zip unzip
    - docker-php-ext-install pdo pdo_mysql zip
    - curl -sS https://getcomposer.org/installer | php
    - mv composer.phar /usr/local/bin/composer

  # script : commandes principales du job
  script:
    - composer install --no-dev --prefer-dist --no-progress

  # artifacts : fichiers conservés après le job et transmis aux jobs suivants
  artifacts:
    paths:
      - vendor/
    # expire_in : durée avant suppression des artifacts
    expire_in: 1 hour

  # only : déclenche ce job seulement sur ces branches/événements
  only:
    - merge_requests
    - main
    - develop

# =============================================
# JOB 2 : TESTS UNITAIRES ET FONCTIONNELS
# =============================================
lancer_tests_unitaires:
  stage: verification

  # services : conteneurs supplémentaires lancés pendant CE job uniquement
  # Le job peut les contacter via leur alias (nom d'hôte)
  services:
    - name: mysql:8.0
      # alias : nom utilisé pour se connecter au service (= hôte dans DATABASE_URL)
      alias: mysql
      variables:
        MYSQL_ROOT_PASSWORD: root_test
        MYSQL_DATABASE: skillhub_test
        MYSQL_USER: test_user
        MYSQL_PASSWORD: test_password

  before_script:
    - apt-get update -qq && apt-get install -y -qq git zip unzip
    - docker-php-ext-install pdo pdo_mysql zip
    - curl -sS https://getcomposer.org/installer | php
    - mv composer.phar /usr/local/bin/composer
    # Installe TOUTES les dépendances (y compris PHPUnit pour les tests)
    - composer install --prefer-dist --no-progress
    - php bin/console doctrine:database:create --env=test --if-not-exists
    - php bin/console doctrine:migrations:migrate --env=test --no-interaction

  script:
    - php bin/phpunit --coverage-text

  # needs : ce job attend que "installer_dependances" soit terminé
  needs:
    - installer_dependances

  only:
    - merge_requests
    - main
    - develop

# =============================================
# JOB 3 : CONSTRUCTION DE L'IMAGE DOCKER
# =============================================
construire_image_docker:
  stage: build

  # image : ce job utilise Docker-in-Docker (pour construire des images Docker)
  image: docker:24

  # services : active le daemon Docker-in-Docker
  services:
    - docker:24-dind

  variables:
    # DOCKER_TLS_CERTDIR vide = désactive TLS (plus simple en CI)
    DOCKER_TLS_CERTDIR: ""
    # IMAGE_TAG = adresse complète de l'image dans le registre GitLab
    # $CI_REGISTRY_IMAGE = adresse du registre du projet
    # $CI_COMMIT_SHA = hash du commit = tag unique
    IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

  before_script:
    # Connexion au registre Docker intégré de GitLab
    # $CI_REGISTRY_USER et $CI_REGISTRY_PASSWORD sont automatiquement fournis par GitLab
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
    # Si on est sur main, on tague aussi "latest"
    - |
      if [ "$CI_COMMIT_BRANCH" = "main" ]; then
        docker tag $IMAGE_TAG $CI_REGISTRY_IMAGE:latest
        docker push $CI_REGISTRY_IMAGE:latest
      fi

  needs:
    - lancer_tests_unitaires

  only:
    - main

# =============================================
# JOB 4 : DÉPLOIEMENT EN PRODUCTION
# =============================================
deployer_production:
  stage: deploiement

  # image légère avec SSH disponible
  image: alpine:latest

  before_script:
    # Installe le client SSH
    - apk add --no-cache openssh-client
    # Crée le dossier .ssh et configure la clé privée
    - mkdir -p ~/.ssh
    # $SSH_PRIVATE_KEY = variable GitLab (secret, masquée)
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    # La clé SSH doit avoir des permissions strictes (600 = lecture seule par le propriétaire)
    - chmod 600 ~/.ssh/id_rsa
    # Désactive la vérification de la clé hôte du serveur distant
    - echo -e "Host *\n\tStrictHostKeyChecking no\n\n" > ~/.ssh/config

  script:
    # Se connecte au serveur via SSH et exécute les commandes de déploiement
    # $SERVEUR_IP = variable GitLab = adresse IP du serveur de production
    # $SERVEUR_USER = variable GitLab = utilisateur SSH sur le serveur
    - ssh $SERVEUR_USER@$SERVEUR_IP "
        cd /var/www/skillhub-tickets &&
        git pull origin main &&
        docker compose up -d --build &&
        docker compose exec -T app php bin/console doctrine:migrations:migrate --no-interaction &&
        docker compose exec -T app php bin/console cache:clear
      "

  needs:
    - construire_image_docker

  # when : quand déclencher ce job
  # manual = le déploiement est déclenché manuellement (bouton dans GitLab)
  when: manual

  # environment : déclare un environnement GitLab pour le suivi des déploiements
  environment:
    name: production
    url: https://skillhub.example.com

  only:
    - main
```

### Variables GitLab CI automatiques utiles

| Variable | Valeur |
|----------|--------|
| `$CI_COMMIT_BRANCH` | Nom de la branche courante |
| `$CI_COMMIT_SHA` | Hash complet du commit |
| `$CI_REGISTRY` | Adresse du registre Docker GitLab |
| `$CI_REGISTRY_IMAGE` | Adresse de l'image du projet |
| `$CI_REGISTRY_USER` | Utilisateur pour le registre |
| `$CI_REGISTRY_PASSWORD` | Mot de passe pour le registre |
| `$CI_PROJECT_NAME` | Nom du projet |
| `$CI_PIPELINE_ID` | ID de la pipeline en cours |

---

## 7. Les variables et secrets dans GitLab

### Pourquoi ne pas mettre les secrets dans le code ?

Ne **jamais** versionner :
- Mots de passe de base de données
- Clés API
- Clés SSH privées
- Tokens d'accès

### Configurer les variables dans GitLab

```
GitLab > Votre projet > Settings > CI/CD > Variables > Add variable
```

| Nom de la variable | Valeur | Option |
|-------------------|--------|--------|
| `SSH_PRIVATE_KEY` | Contenu de id_rsa | Masked + File |
| `SERVEUR_IP` | 192.168.1.100 | Variable |
| `SERVEUR_USER` | ubuntu | Variable |
| `MYSQL_PASSWORD` | mot_de_passe_bdd | Masked |
| `APP_SECRET` | votre_secret_symfony | Masked |

**Masked** = la valeur n'apparaît pas dans les logs de la pipeline.

### Générer une paire de clés SSH pour le déploiement

```bash
# Générer une paire de clés SSH dédiée au CI/CD
ssh-keygen -t ed25519 -C "gitlab-ci-deploy" -f ~/.ssh/gitlab_deploy

# Afficher la clé PUBLIQUE (à ajouter sur le serveur de production)
cat ~/.ssh/gitlab_deploy.pub

# Afficher la clé PRIVÉE (à mettre dans GitLab Settings > CI/CD > Variables > SSH_PRIVATE_KEY)
cat ~/.ssh/gitlab_deploy

# Sur le serveur de production : ajouter la clé publique
echo "contenu_clé_publique" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

---

## 8. Le déploiement vers un serveur distant

### Prérequis sur le serveur Ubuntu

```bash
# Installer Docker sur Ubuntu
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Installer le plugin Docker Compose
sudo apt-get install docker-compose-plugin

# Ajouter l'utilisateur au groupe docker (évite de taper sudo)
sudo usermod -aG docker $USER
newgrp docker

# Cloner le projet sur le serveur
git clone https://gitlab.com/votre-groupe/skillhub-tickets.git /var/www/skillhub-tickets
cd /var/www/skillhub-tickets

# Créer le fichier .env de production avec les vraies valeurs
cp .env .env.local
nano .env.local

# Premier lancement
docker compose up -d --build
docker compose exec app php bin/console doctrine:migrations:migrate --no-interaction
```

### Script de déploiement manuel (deploy.sh)

```bash
#!/bin/bash
# deploy.sh - Script de déploiement

# set -e : arrête le script si une commande échoue
set -e

echo "Déploiement en cours..."

# Récupérer le dernier code depuis GitLab
git pull origin main

# Reconstruire et relancer les conteneurs
docker compose up -d --build

# Appliquer les migrations de base de données
docker compose exec -T app php bin/console doctrine:migrations:migrate --no-interaction

# Vider le cache de production
docker compose exec -T app php bin/console cache:clear --env=prod

echo "Déploiement terminé !"
```

---

## 9. Workflow complet du projet

### Du développement à la production

```
1. DÉVELOPPEMENT LOCAL
   git clone https://gitlab.com/groupe/skillhub-tickets.git
   docker compose up -d --build
   docker compose exec app php bin/console doctrine:migrations:migrate
   # Développement du code...
   git add .
   git commit -m "feat: ajouter la liste des tickets"

2. PUSH SUR GITLAB
   git push origin feature/liste-tickets
   # GitLab CI se déclenche automatiquement

3. PIPELINE CI (automatique)
   Job installer_dependances → composer install → artifacts: vendor/
   Job lancer_tests_unitaires → php bin/phpunit
   Si tous les tests passent : pipeline verte

4. MERGE REQUEST
   Ouvrir une MR vers main sur GitLab
   Revue de code par un collègue
   Merge si la pipeline est verte

5. PIPELINE SUR MAIN (automatique après merge)
   Job construire_image_docker → docker build + push registre GitLab
   Job deployer_production → en attente (déclenchement manuel)

6. DÉPLOIEMENT (manuel)
   GitLab > CI/CD > Pipelines > Cliquer sur "deployer_production"
   SSH vers serveur → git pull → docker compose up → migrations
```

### Commandes à retenir absolument

```bash
# Développement local avec Docker
docker compose up -d --build                    # Démarrer l'environnement
docker compose exec app php bin/console cache:clear    # Vider le cache
docker compose exec app php bin/phpunit               # Lancer les tests
docker compose logs -f                                # Suivre les logs
docker compose down                                   # Arrêter l'environnement

# Migrations dans Docker
docker compose exec app php bin/console make:migration
docker compose exec app php bin/console doctrine:migrations:migrate

# Vérifier la pipeline GitLab
# Interface : GitLab > CI/CD > Pipelines
```

---

## 10. Checklist de vérification

### Avant de pousser le code

```
[ ] Les tests passent en local : php bin/phpunit
[ ] Le Dockerfile build sans erreur : docker build -t test .
[ ] docker compose up -d fonctionne correctement
[ ] Les variables sensibles sont dans .env (pas en dur dans le code)
[ ] .gitignore contient : .env.local, vendor/, var/cache/, var/log/
[ ] .dockerignore est configuré pour exclure vendor/, .git, tests/
```

### Fichiers CI/CD

```
[ ] .gitlab-ci.yml est à la racine du projet
[ ] Les stages sont dans le bon ordre : installation, verification, build, deploiement
[ ] Les variables GitLab sont configurées : SSH_PRIVATE_KEY, SERVEUR_IP, SERVEUR_USER
[ ] La pipeline se déclenche automatiquement au push
[ ] Les tests s'exécutent dans la pipeline
[ ] La pipeline échoue si les tests échouent
[ ] L'image Docker est construite et poussée sur le registre GitLab
```

### Déploiement sur le serveur

```
[ ] Le serveur Ubuntu a Docker et Docker Compose installés
[ ] La clé SSH publique est dans ~/.ssh/authorized_keys sur le serveur
[ ] Le projet est cloné dans /var/www/skillhub-tickets sur le serveur
[ ] Le fichier .env de production est configuré avec les vraies valeurs
[ ] docker compose up -d --build fonctionne sur le serveur
[ ] Les migrations s'appliquent correctement
[ ] L'application est accessible via le navigateur
```

### Tableau des commandes clés

| Commande | Explication |
|----------|-------------|
| `docker compose up -d` | Lance tous les services en arrière-plan |
| `docker compose up -d --build` | Lance et reconstruit les images si nécessaire |
| `docker compose down` | Arrête et supprime les conteneurs |
| `docker compose down -v` | Arrête, supprime conteneurs ET volumes |
| `docker compose logs -f` | Suit les logs en temps réel |
| `docker compose exec app bash` | Entre dans le conteneur app en mode interactif |
| `docker compose exec app php bin/console ...` | Lance une commande Symfony dans le conteneur |
| `docker compose ps` | Vérifie l'état de tous les services |
| `docker compose restart app` | Redémarre uniquement le service app |
| `docker build -t nom:tag .` | Construit une image depuis le Dockerfile courant |
| `docker images` | Liste toutes les images Docker locales |
| `docker ps` | Liste les conteneurs en cours d'exécution |
| `docker ps -a` | Liste tous les conteneurs (y compris arrêtés) |
| `docker system prune` | Nettoie tout ce qui n'est pas utilisé |
| `docker logs -f nom` | Suit les logs d'un conteneur spécifique |
