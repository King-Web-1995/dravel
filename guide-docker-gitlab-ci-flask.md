# Guide d'organisation : Docker et CI/CD GitLab pour un projet Flask

## Table des matières

- Objectif et périmètre
- 1. Vocabulaire
- 2. Architecture Docker
- 3. Pipeline CI/CD GitLab
- 4. Checklist de migration depuis l'existant
- 5. Erreurs courantes à éviter

## Objectif et périmètre

Ce document part du principe que le code de l'application Flask est déjà fonctionnel et bien organisé : il ne traite pas la logique applicative. Il couvre uniquement les deux parties à remettre en ordre : la conteneurisation (`Dockerfile` et `docker-compose.yaml`) et le pipeline d'intégration et de déploiement continu (`.gitlab-ci.yml`).

L'objectif est de fournir une structure de référence complète : tous les services Docker courants pour ce type de projet, tous les types de jobs et tous les déclencheurs possibles côté GitLab (Merge Request, branche develop, branche main, tag). Chaque bloc de code est autonome et copiable directement, à adapter selon les besoins réels du projet (nom de la base, domaines, etc.).

Les exemples prennent PostgreSQL, Redis et Celery comme référence, ce qui couvre la majorité des projets Flask avec base de données et tâches asynchrones. Si le projet utilise MySQL ou n'a pas de tâches asynchrones, les services correspondants (`db`, `worker`, `beat`, `flower`) sont à adapter ou à retirer.

## 1. Vocabulaire

### 1.1 Vocabulaire Docker

| Terme | Définition |
|---|---|
| Image | Modèle en lecture seule à partir duquel on crée des conteneurs. Construite à partir d'un Dockerfile. |
| Conteneur | Instance en cours d'exécution d'une image. |
| Dockerfile | Fichier texte qui décrit, étape par étape, comment construire une image. |
| Build multi-stage | Plusieurs instructions `FROM` dans un même Dockerfile, pour séparer la phase de compilation/installation des dépendances de l'image finale, plus légère et sans outils de build inutiles. |
| Build context | Dossier envoyé au démon Docker lors du build (en général le dossier contenant le Dockerfile). Le `.dockerignore` permet d'en exclure des fichiers. |
| docker-compose.yml | Fichier qui décrit un ensemble de conteneurs (services) destinés à fonctionner ensemble, avec leurs dépendances, réseaux et volumes. |
| Service | Dans docker-compose, un conteneur défini avec sa configuration (image ou build, ports, volumes, variables). |
| Volume nommé | Espace de stockage géré par Docker, persistant indépendamment du cycle de vie du conteneur. |
| Bind mount | Montage direct d'un dossier de la machine hôte dans le conteneur (forme `./dossier:/chemin/conteneur`). |
| Réseau (network) | Couche virtuelle qui permet à des conteneurs de communiquer entre eux par leur nom de service. |
| Réseau internal | Réseau sans route vers l'extérieur : les conteneurs qui y sont connectés ne peuvent pas joindre Internet via cette interface. |
| depends_on | Indique l'ordre de démarrage des services. Sans condition associée, garantit seulement que le conteneur est démarré, pas qu'il est prêt. |
| healthcheck | Test exécuté périodiquement dans un conteneur pour déterminer s'il est réellement prêt à recevoir du trafic. |
| Registry | Dépôt qui stocke et distribue des images Docker. GitLab fournit un registre intégré par projet. |

### 1.2 Vocabulaire GitLab CI/CD

| Terme | Définition |
|---|---|
| Pipeline | Ensemble du processus CI/CD déclenché pour un commit, une MR ou un tag. |
| Stage | Grande étape du pipeline (lint, test, build...). Tous les jobs d'un même stage tournent en parallèle ; un stage attend que le précédent soit terminé avant de démarrer. |
| Job | Tâche unitaire à l'intérieur d'un stage, exécutée par un runner. |
| Runner | Machine (ou conteneur) qui exécute réellement les jobs du pipeline. |
| Artifact (CI) | Fichier produit par un job, transmis aux jobs suivants ou téléchargeable depuis l'interface GitLab. |
| rules | Conditions qui déterminent si un job doit s'exécuter, et comment (automatique, manuel...). |
| workflow | Règles globales qui déterminent si le pipeline entier doit se déclencher ; évite les pipelines en double. |
| MR (Merge Request) | Demande de fusion d'une branche vers une autre ; équivalent GitLab de la Pull Request GitHub. |
| environment (CI) | Destination de déploiement nommée (review, staging, production), suivie par GitLab avec historique des déploiements. |
| needs | Permet à un job de démarrer dès que ses dépendances explicites sont terminées, sans attendre la fin complète du stage précédent (mode graphe / DAG). |
| SAST | Analyse statique du code source à la recherche de vulnérabilités, sans exécuter le code. |
| Dependency Scanning | Vérifie les dépendances du projet (`requirements.txt`) par rapport à des bases de vulnérabilités connues. |
| Container Scanning | Analyse l'image Docker construite à la recherche de vulnérabilités dans les paquets système. |
| Secret Detection | Recherche de secrets (clés API, mots de passe) committés par erreur dans le code ou l'historique Git. |
| include / template | Mécanisme permettant d'importer des configurations CI/CD prêtes à l'emploi (notamment les scanners de sécurité fournis par GitLab). |

## 2. Architecture Docker

### 2.1 Vue d'ensemble des services

| Service | Rôle | Image | Statut |
|---|---|---|---|
| web | Application Flask servie par Gunicorn | construite depuis le Dockerfile du projet | obligatoire |
| db | Base de données relationnelle | postgres:16-alpine (ou mysql:8 selon le projet) | obligatoire |
| redis | Cache, stockage de session, broker de tâches | redis:7-alpine | obligatoire si cache ou tâches asynchrones |
| worker | Exécute les tâches asynchrones (Celery) | même Dockerfile que web | optionnel, requis si tâches async |
| beat | Planifie les tâches périodiques (Celery beat) | même Dockerfile que web | optionnel, requis si tâches planifiées |
| flower | Tableau de bord de supervision Celery | mher/flower | optionnel, utile en dev/staging |
| nginx | Reverse proxy, sert les fichiers statiques, termine les requêtes HTTP | nginx:1.27-alpine | recommandé en production |
| adminer | Interface web d'administration de la base de données | adminer | optionnel, dev uniquement |
| mailpit | Capture les emails envoyés par l'application en développement | axllent/mailpit | optionnel, dev uniquement |
| minio | Stockage compatible S3 pour les fichiers/médias | minio/minio | optionnel, si stockage objet nécessaire |

### 2.2 Arborescence de fichiers recommandée

```text
mon-projet-flask/
├── app/
│   └── ...                       (code Flask existant, inchangé)
├── nginx/
│   └── conf.d/
│       └── default.conf
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── docker-compose.override.yml   (surcharges pour le développement)
├── .env
├── .env.example
├── .gitlab-ci.yml
└── requirements.txt
```

### 2.3 Le Dockerfile multi-stage

```dockerfile
# ---------- Étape 1 : builder ----------
FROM python:3.12-slim AS builder

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# ---------- Étape 2 : image finale ----------
FROM python:3.12-slim AS runtime

RUN apt-get update \
    && apt-get install -y --no-install-recommends libpq5 \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --create-home appuser

WORKDIR /app

COPY --from=builder --chown=appuser:appuser /root/.local /home/appuser/.local
COPY --chown=appuser:appuser . .

ENV PATH=/home/appuser/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "4", "--timeout", "60", "app:app"]
```

Explications :

- Deux `FROM` séparés par `AS nom` : la première étape (`builder`) installe les dépendances avec les outils de compilation (gcc, libpq-dev), la seconde (`runtime`) ne récupère que le résultat. Les outils de compilation n'existent pas dans l'image finale, ce qui la rend plus légère et réduit la surface d'attaque.
- `pip install --user` installe les paquets dans `/root/.local` au lieu du système, ce qui permet de les copier proprement avec `COPY --from=builder`.
- `--chown=appuser:appuser` sur les `COPY` évite une étape `RUN chown` séparée (donc une couche d'image en moins).
- `useradd` puis `USER appuser` : le conteneur final ne tourne pas en root. C'est une bonne pratique de sécurité de base.
- `target: runtime` sera précisé dans `docker-compose.yml` pour indiquer explicitement quelle étape construire.
- `app:app` dans le CMD suppose un fichier `app.py` contenant une variable `app = Flask(__name__)` ; adapte selon la structure réelle du projet (par exemple `wsgi:app` si tu as un fichier `wsgi.py` dédié).

### 2.4 Le fichier .dockerignore

```text
__pycache__/
*.pyc
*.pyo
*.pyd
.Python
.git/
.gitignore
.gitlab-ci.yml
.env
.venv/
venv/
*.egg-info/
.pytest_cache/
.coverage
htmlcov/
.vscode/
.idea/
node_modules/
*.md
docker-compose*.yml
Dockerfile
README.md
```

Sans ce fichier, tout le dossier du projet (y compris `.git`, les environnements virtuels, les fichiers de secrets locaux) est envoyé au démon Docker à chaque build, ce qui ralentit le build et peut faire fuiter des fichiers sensibles dans le contexte.

### 2.5 Les réseaux

Deux réseaux suffisent pour la majorité des projets : un réseau exposé (`frontend`) et un réseau interne isolé (`backend`).

```text
                    Internet
                       |
                  [ port 80 ]
                       |
                  +---------+
                  |  nginx  |   réseau "frontend"
                  +---------+
                       |
                  +---------+
                  |   web   |   réseau "frontend" + "backend"
                  +---------+
                    /      \
            +---------+  +---------+
            |   db    |  |  redis  |   réseau "backend" (internal)
            +---------+  +---------+
                              |
                    +-------------------+
                    | worker / beat /   |   réseau "backend" (internal)
                    | flower            |
                    +-------------------+
```

`db` et `redis` ne sont jamais sur le réseau `frontend` : même si `nginx` ou `web` étaient compromis, l'attaquant n'aurait pas de route réseau directe vers la base de données ou Redis sans passer par le conteneur applicatif. C'est le principe de défense en profondeur.

### 2.6 Les volumes

| Volume | Type | Usage |
|---|---|---|
| postgres_data | volume nommé | persistance des données PostgreSQL |
| redis_data | volume nommé | persistance de Redis (utile si Redis sert aussi de file d'attente critique) |
| static_volume | volume nommé, partagé entre web et nginx | fichiers statiques collectés par Flask, servis directement par nginx |
| media_volume | volume nommé, partagé entre web et nginx | fichiers uploadés par les utilisateurs |
| ./nginx/conf.d | bind mount | configuration nginx éditée directement sur l'hôte, montée en lecture seule |

Règle simple : un bind mount pour ce que tu édites toi-même sur l'hôte (configuration, code en développement) ; un volume nommé pour ce que les conteneurs génèrent et qui doit survivre à un `docker compose down` (données de base, fichiers uploadés).

### 2.7 docker-compose.yml complet

L'ordre de déclaration suit la logique des dépendances : d'abord les services de données (`db`, `redis`) dont tout le reste dépend, ensuite le service applicatif principal (`web`), puis les services de traitement en arrière-plan (`worker`, `beat`, `flower`), enfin le service de façade (`nginx`) qui dépend de `web`.

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    env_file: .env
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    volumes:
      - redis_data:/data
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  web:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    restart: unless-stopped
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - static_volume:/app/static
      - media_volume:/app/media
    networks:
      - backend
      - frontend
    expose:
      - "5000"

  worker:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    restart: unless-stopped
    command: celery -A app.celery_app worker --loglevel=info
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend

  beat:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    restart: unless-stopped
    command: celery -A app.celery_app beat --loglevel=info
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend

  flower:
    image: mher/flower:2.0
    restart: unless-stopped
    command: celery flower --broker=redis://redis:6379/0 --port=5555
    ports:
      - "5555:5555"
    depends_on:
      - redis
    networks:
      - backend

  nginx:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - static_volume:/app/static:ro
      - media_volume:/app/media:ro
    depends_on:
      - web
    networks:
      - frontend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

volumes:
  postgres_data:
  redis_data:
  static_volume:
  media_volume:
```

Points à noter :

- Pas de clé `version:` en tête de fichier : elle est obsolète avec Docker Compose v2 (la commande `docker compose`, sans tiret) et génère un avertissement inutile.
- Le fichier nommé exactement `.env` à la racine du projet est lu automatiquement par Docker Compose pour les substitutions `${VARIABLE}` à l'intérieur même du fichier `docker-compose.yml` (par exemple dans le healthcheck de `db`). Le déclarer en plus via `env_file: .env` sur un service injecte ces mêmes variables à l'intérieur du conteneur. Les deux mécanismes sont liés mais distincts.
- `depends_on` avec `condition: service_healthy` attend que le healthcheck passe, pas seulement que le conteneur démarre. C'est la forme à utiliser pour `db` et `redis`. La forme courte (simple liste) garantit seulement l'ordre de démarrage, utilisée ici pour `flower` et `nginx` où une attente stricte n'est pas critique.
- `worker` et `beat` réutilisent le même Dockerfile que `web`, seule la commande change. Adapte `app.celery_app` au chemin réel de l'instance Celery dans le projet (souvent défini dans `app/__init__.py` ou `app/celery_app.py`).
- `web` n'a pas de `ports:` publiés vers l'hôte : il n'est joignable que via `nginx`, sur le réseau `frontend`. `expose: 5000` documente le port utilisé en interne sans le publier.
- Alternative pour `flower` : si tu veux qu'il ait accès au contexte complet de l'application Celery (et pas seulement à l'URL du broker), construis-le depuis ton propre Dockerfile avec `command: celery -A app.celery_app flower --port=5555` plutôt que l'image `mher/flower`.

### 2.8 Surcharge pour le développement

`docker compose up` charge automatiquement `docker-compose.yml` puis le fusionne avec `docker-compose.override.yml` s'il existe, sans rien à préciser en ligne de commande. C'est l'endroit pour les réglages propres au poste de développement.

```yaml
# docker-compose.override.yml
# Fusionné automatiquement avec docker-compose.yml par "docker compose up"
# Ne pas utiliser ce fichier en production

services:
  web:
    command: flask --app app run --host=0.0.0.0 --port=5000 --debug
    volumes:
      - .:/app
    ports:
      - "5000:5000"
```

Ici, `web` tourne avec le serveur de développement Flask (rechargement automatique) plutôt que Gunicorn, le code est monté en bind mount pour un rechargement à chaud, et le port est exposé directement pour accéder à l'application sans passer par nginx.

En production, ce fichier ne doit simplement pas être présent sur le serveur, ou être ignoré explicitement avec `docker compose -f docker-compose.yml up -d`.

### 2.9 Configuration Nginx

```nginx
upstream flask_app {
    server web:5000;
}

server {
    listen 80;
    server_name _;

    client_max_body_size 20M;

    location /static/ {
        alias /app/static/;
    }

    location /media/ {
        alias /app/media/;
    }

    location / {
        proxy_pass http://flask_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

À placer dans `nginx/conf.d/default.conf`. `server_name _;` accepte n'importe quel nom d'hôte ; remplace par le vrai domaine en production.

### 2.10 Variables d'environnement

```text
# Flask
FLASK_ENV=production
SECRET_KEY=change-me

# PostgreSQL
POSTGRES_DB=flask_db
POSTGRES_USER=flask_user
POSTGRES_PASSWORD=change-me
DATABASE_URL=postgresql://flask_user:change-me@db:5432/flask_db

# Redis / Celery
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/1
```

Ce fichier sert de modèle : il s'appelle `.env.example`, est versionné dans Git, et ne contient aucune vraie valeur. Le vrai fichier `.env` (avec les vraies valeurs) est listé dans `.gitignore` et n'est jamais committé.

### 2.11 Services optionnels

À ajouter dans la section `services:` du `docker-compose.yml` selon les besoins réels du projet.

```yaml
  adminer:
    image: adminer
    restart: unless-stopped
    ports:
      - "8080:8080"
    networks:
      - backend
    profiles:
      - dev

  mailpit:
    image: axllent/mailpit
    restart: unless-stopped
    ports:
      - "8025:8025"
      - "1025:1025"
    networks:
      - backend
    profiles:
      - dev

  minio:
    image: minio/minio
    restart: unless-stopped
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    volumes:
      - minio_data:/data
    ports:
      - "9000:9000"
      - "9001:9001"
    networks:
      - backend
```

`adminer` : interface web pour consulter/modifier la base de données sans client lourd. `mailpit` : intercepte les emails envoyés par l'application en développement au lieu de les envoyer pour de vrai (port 1025 pour le SMTP, interface web sur 8025). `minio` : stockage objet compatible S3, utile si le projet stocke des fichiers volumineux ailleurs que sur le disque local.

`profiles: [dev]` garde ces services désactivés par défaut ; ils ne démarrent qu'avec `docker compose --profile dev up`, ce qui évite de les retrouver par erreur en production.

### 2.12 Commandes Docker essentielles

```bash
# Construire (ou reconstruire) toutes les images
docker compose build

# Reconstruire une image précise sans cache, après modification du Dockerfile
docker compose build web --no-cache

# Démarrer tous les services en arrière-plan
docker compose up -d

# Démarrer uniquement certains services
docker compose up -d db redis

# Démarrer avec les services optionnels du profil dev (adminer, mailpit...)
docker compose --profile dev up -d

# Suivre les logs d'un service en direct
docker compose logs -f web

# Lister les conteneurs actifs du projet
docker compose ps

# Exécuter une commande ponctuelle dans un conteneur déjà démarré
docker compose exec web flask db upgrade

# Ouvrir un shell dans un conteneur
docker compose exec web sh

# Arrêter les services sans supprimer conteneurs ni volumes
docker compose stop

# Arrêter et supprimer conteneurs + réseaux (les volumes nommés sont conservés)
docker compose down

# Arrêter et tout supprimer, y compris les volumes nommés (perte de données)
docker compose down -v

# Voir l'utilisation des ressources des conteneurs du projet
docker compose top
```

## 3. Pipeline CI/CD GitLab

### 3.1 Logique générale et ordre des stages

```text
stages: lint -> test -> security -> build -> container-scan -> deploy
```

Logique de cet ordre : les vérifications les plus rapides et les moins coûteuses passent en premier (lint, test), pour échouer vite si le code a un problème basique. La sécurité du code source (SAST, dépendances, secrets) vient ensuite, avant de construire quoi que ce soit. L'image n'est construite (`build`) que si tout ce qui précède est vert, ce qui évite de consommer des minutes de pipeline pour construire une image qui ne sera de toute façon pas déployée. L'image construite est ensuite scannée (`container-scan`), et le déploiement n'arrive qu'en dernier.

Trois cas de déclenchement couvrent l'essentiel des besoins :

```text
MERGE REQUEST (MR)
  lint -> test -> security -> [deploy_review : manuel]

PUSH sur develop
  lint -> test -> security -> build -> container-scan -> deploy_staging (automatique)

PUSH sur main
  lint -> test -> security -> build -> container-scan -> deploy_production (manuel)
```

`build` et `container-scan` ne tournent pas sur les MR : construire une image à chaque MR consomme du temps de pipeline pour un usage limité. Si le projet a besoin d'images de prévisualisation par MR, il suffit d'ajouter develop dans les règles de `build_image` une condition `if: $CI_PIPELINE_SOURCE == "merge_request_event"`.

### 3.2 .gitlab-ci.yml complet

```yaml
# ============================================================
# INCLUDES - templates de sécurité fournis par GitLab
# Si "Jobs/" ne fonctionne pas sur ton instance GitLab (version
# plus ancienne), remplace par l'ancien chemin "Security/", par
# exemple "Security/SAST.gitlab-ci.yml"
# ============================================================
include:
  - template: Jobs/SAST.gitlab-ci.yml
  - template: Jobs/Secret-Detection.gitlab-ci.yml
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
  - template: Jobs/Container-Scanning.gitlab-ci.yml

# ============================================================
# STAGES - ordre d'exécution
# ============================================================
stages:
  - lint
  - test
  - security
  - build
  - container-scan
  - deploy

# ============================================================
# VARIABLES GLOBALES
# ============================================================
variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  IMAGE_LATEST: "$CI_REGISTRY_IMAGE:latest"
  AST_ENABLE_MR_PIPELINES: "true"

cache:
  key:
    files:
      - requirements.txt
  paths:
    - .cache/pip

# ============================================================
# WORKFLOW - quand le pipeline se déclenche
# ============================================================
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
    - if: '$CI_COMMIT_TAG'

# ============================================================
# STAGE : lint
# ============================================================
lint:
  stage: lint
  image: python:3.12-slim
  before_script:
    - pip install flake8 black isort
  script:
    - flake8 . --max-line-length=120
    - black --check .
    - isort --check-only .
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'

# ============================================================
# STAGE : test
# ============================================================
test:
  stage: test
  image: python:3.12-slim
  services:
    - name: postgres:16-alpine
      alias: postgres
    - name: redis:7-alpine
      alias: redis
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: test_user
    POSTGRES_PASSWORD: test_pass
    DATABASE_URL: "postgresql://test_user:test_pass@postgres:5432/test_db"
  before_script:
    - pip install -r requirements.txt
    - pip install pytest pytest-cov
  script:
    - pytest --cov=app --cov-report=term --cov-report=xml --junitxml=report.xml
  coverage: '/TOTAL.+ ([0-9]{1,3}%)/'
  artifacts:
    when: always
    reports:
      junit: report.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'

# ============================================================
# STAGE : security - analyse du code source
# Les jobs ci-dessous viennent des templates inclus plus haut ;
# on ne fait que les rattacher au stage "security"
# ============================================================
sast:
  stage: security

secret_detection:
  stage: security

dependency_scanning:
  stage: security

# ============================================================
# STAGE : build
# ============================================================
build_image:
  stage: build
  image: docker:25
  services:
    - docker:25-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    - docker build --target runtime -t "$IMAGE_TAG" -t "$IMAGE_LATEST" .
    - docker push "$IMAGE_TAG"
    - docker push "$IMAGE_LATEST"
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'

# ============================================================
# STAGE : container-scan - analyse de l'image construite
# ============================================================
container_scanning:
  stage: container-scan
  variables:
    CS_IMAGE: "$IMAGE_TAG"

# ============================================================
# STAGE : deploy
# ============================================================
deploy_review:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Déploiement de la review app pour $CI_COMMIT_REF_SLUG"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: "https://$CI_COMMIT_REF_SLUG.review.example.com"
    on_stop: stop_review
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: manual

stop_review:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Arrêt de la review app pour $CI_COMMIT_REF_SLUG"
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: manual

deploy_staging:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Déploiement en staging"
  environment:
    name: staging
    url: "https://staging.example.com"
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'

deploy_production:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Déploiement en production"
  environment:
    name: production
    url: "https://example.com"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

### 3.3 Explication section par section

`include` importe quatre templates officiels GitLab. Chacun ajoute automatiquement un job tout fait (analyseur de code, détection de secrets, etc.) sans avoir à l'écrire. La disponibilité de Dependency Scanning et Container Scanning peut dépendre du palier GitLab (Free, Premium, Ultimate) selon l'instance utilisée : vérifie l'onglet Sécurité du projet si un job n'apparaît pas.

Par défaut, ces jobs importés se rattachent au stage `test` et ne tournent que sur les pipelines de branche (pas sur les MR). Les blocs `sast:`, `secret_detection:` et `dependency_scanning:` plus bas dans le fichier ne redéfinissent qu'une seule clé (`stage:`) pour les déplacer dans le stage `security` : déclarer un job avec exactement le même nom qu'un job importé permet de surcharger certaines de ses propriétés sans tout réécrire. La variable globale `AST_ENABLE_MR_PIPELINES: "true"` les fait en plus tourner sur les pipelines de Merge Request.

`workflow.rules` contrôle si le pipeline entier se déclenche. Sans ce bloc, pousser sur une branche qui a une MR ouverte déclenche deux pipelines en parallèle (un pour la branche, un pour la MR) : ce `workflow` évite ce doublon en limitant le déclenchement aux quatre cas utiles.

Le job `test` utilise `services:` pour démarrer une vraie base PostgreSQL et un vrai Redis le temps du job, accessibles par leur alias (`postgres`, `redis`) comme des noms d'hôte, exactement comme dans `docker-compose.yml`.

`build_image` utilise Docker-in-Docker (`docker:25-dind` comme service) pour pouvoir construire une image Docker à l'intérieur d'un job qui est lui-même un conteneur. C'est le mécanisme standard documenté par GitLab pour ce cas ; il nécessite un runner configuré pour autoriser le mode privilégié. Alternative plus sûre si le runner ne permet pas le mode privilégié : kaniko, qui construit des images sans nécessiter de démon Docker.

`container_scanning` réutilise l'image qui vient d'être poussée (`CS_IMAGE: "$IMAGE_TAG"`) ; comme `build_image` ne tourne que sur develop et main, ce job n'a logiquement de résultat utile que sur ces deux branches.

Les quatre jobs `deploy_*` montrent les quatre cas de déploiement : un environnement de review éphémère par MR (avec son pendant `stop_review` pour le couper), un déploiement automatique en staging à chaque push sur develop, et un déploiement manuel en production à chaque push sur main. `environment:` donne à GitLab un suivi visuel des déploiements et de leur historique.

### 3.4 Tableau récapitulatif des déclenchements

| Job | MR | develop | main | Déclenchement |
|---|---|---|---|---|
| lint | oui | oui | oui | automatique |
| test | oui | oui | oui | automatique |
| sast / secret_detection / dependency_scanning | oui | oui | oui | automatique |
| build_image | non | oui | oui | automatique |
| container_scanning | non | oui | oui | automatique |
| deploy_review | oui | non | non | manuel |
| stop_review | oui | non | non | manuel |
| deploy_staging | non | oui | non | automatique |
| deploy_production | non | non | oui | manuel |

### 3.5 Pour aller plus loin

Accélérer le pipeline avec `needs` : par défaut, un stage attend que tous les jobs du stage précédent soient terminés. Le mot-clé `needs` permet à un job de démarrer dès que les jobs dont il dépend explicitement sont finis, sans attendre tout le stage :

```yaml
container_scanning:
  stage: container-scan
  needs: ["build_image"]
  variables:
    CS_IMAGE: "$IMAGE_TAG"
```

Cela transforme le pipeline en graphe plutôt qu'en suite strictement linéaire de stages, ce qui peut réduire le temps total d'exécution sur un pipeline qui devient long.

Analyse dynamique (DAST) : contrairement à SAST qui lit le code, DAST teste l'application réellement déployée. Elle nécessite une URL cible et s'ajoute généralement après un déploiement :

```yaml
include:
  - template: Jobs/DAST.gitlab-ci.yml

dast:
  stage: deploy
  needs: ["deploy_staging"]
  variables:
    DAST_WEBSITE: "https://staging.example.com"
```

## 4. Checklist de migration depuis l'existant

1. Avant toute modification, committer ou sauvegarder l'état actuel du `docker-compose.yaml` et du `.gitlab-ci.yml`.
2. Lister tous les jobs existants dans le `.gitlab-ci.yml` actuel et les classer dans le tableau récapitulatif de la section 3.4 (stage, déclencheur).
3. Repérer et supprimer les jobs en double ou obsolètes.
4. Réécrire le `docker-compose.yaml` en suivant l'ordre proposé en 2.7 : `db`/`redis`, puis `web`, puis `worker`/`beat`/`flower`, puis `nginx`.
5. Séparer les éléments propres au développement (bind mounts, port exposé directement, `flask run`) dans `docker-compose.override.yml`.
6. Tester l'ensemble en local avec `docker compose up` avant de pousser quoi que ce soit.
7. Pousser les changements sur une branche de test (ni develop, ni main) et vérifier que le pipeline se comporte comme attendu pour chaque cas (MR, develop, main).
8. Une fois validé, fusionner vers develop, vérifier le déploiement en staging, puis seulement ensuite vers main.
9. Documenter dans `.env.example` toutes les variables nécessaires, sans jamais committer les vraies valeurs.

## 5. Erreurs courantes à éviter

Ne jamais committer un fichier `.env` contenant de vraies valeurs ; seul `.env.example` doit être versionné.

Éviter de faire tourner le conteneur final en root ; créer un utilisateur dédié dans le Dockerfile, comme dans l'exemple de la section 2.3.

Toujours utiliser un `.dockerignore` pour ne pas alourdir le contexte de build et éviter de copier des fichiers sensibles dans l'image.

Éviter le tag `latest` pour les déploiements ; préférer un tag basé sur le SHA du commit (`$CI_COMMIT_SHORT_SHA`) pour savoir précisément quelle version tourne à un instant donné.

Ne pas utiliser le serveur de développement intégré de Flask en production ; toujours passer par Gunicorn ou un autre serveur WSGI.

Définir un healthcheck pour tout service dont d'autres dépendent (`db`, `redis`) : sans healthcheck, `depends_on` garantit seulement l'ordre de démarrage, pas la disponibilité réelle du service.

Ne pas exposer la base de données ou Redis sur des ports publics si ce n'est pas strictement nécessaire ; les garder sur le réseau interne `backend`.

Vérifier régulièrement les résultats des scans (onglet Sécurité du projet GitLab) : un stage `security` qui tourne sans que personne ne regarde les résultats ne sert à rien.
