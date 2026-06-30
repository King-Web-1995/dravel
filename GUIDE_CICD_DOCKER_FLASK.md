# Guide complet CI/CD et Docker pour une API Flask - Projet SkillHub

## Table des matieres

1. [Structure du projet](#1-structure-du-projet)
2. [Strategie Git et branches](#2-strategie-git-et-branches)
3. [Application Flask](#3-application-flask)
4. [Dockerfile](#4-dockerfile)
5. [Docker Compose](#5-docker-compose)
6. [Pipeline GitLab CI/CD](#6-pipeline-gitlab-cicd)
7. [Variables et secrets GitLab](#7-variables-et-secrets-gitlab)
8. [Commandes etape par etape](#8-commandes-etape-par-etape)
9. [Lexique des mots-cles](#9-lexique-des-mots-cles)

---

## 1. Structure du projet

La structure suivante est la reference a reproduire dans votre depot GitLab. Chaque fichier a un role precis dans la chaine CI/CD.

```
skillhub-learning/
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── models.py
│   └── config.py
├── tests/
│   ├── __init__.py
│   ├── test_routes.py
│   └── test_models.py
├── .gitlab-ci.yml
├── Dockerfile
├── docker-compose.yml
├── docker-compose.override.yml
├── docker-compose.prod.yml
├── requirements.txt
├── requirements-dev.txt
├── .flake8
├── .env.example
└── README.md
```

**Explication de chaque fichier :**

- `app/` : code source de l'API Flask
- `tests/` : tests automatises avec pytest
- `.gitlab-ci.yml` : definition du pipeline CI/CD GitLab
- `Dockerfile` : instructions pour construire l'image Docker de l'application
- `docker-compose.yml` : orchestration de tous les services en local et en production
- `docker-compose.override.yml` : surcharge automatique pour le developpement local
- `docker-compose.prod.yml` : configuration specifique a la production
- `requirements.txt` : dependances Python de production
- `requirements-dev.txt` : dependances Python supplementaires pour les outils de qualite et tests
- `.flake8` : configuration du linter Python
- `.env.example` : modele de fichier d'environnement a copier en `.env`

---

## 2. Strategie Git et branches

### Schema de branches

```
main          ──────────────────────────────────────────>  production
                 ^                         ^
                 | merge request           | merge request
develop       ───┴──────────────────────┬─┴──────────────>  staging
                                        |
feature/*     ──────────────────────────┘
              (feature/add-login, feature/fix-auth, etc.)
```

### Regles par branche

| Branche      | Declenchement pipeline     | Deploiement         |
|--------------|----------------------------|---------------------|
| `feature/*`  | lint + test                | aucun               |
| `develop`    | lint + test + build + security + deploy:staging | environnement staging |
| `main`       | lint + test + build + security + deploy:production | production (manuel) |
| Merge Request | lint + test               | aucun               |

### Initialisation du depot Git

```bash
# Etape 1 : initialiser le depot local
git init
git remote add origin https://gitlab.com/votre-groupe/skillhub-learning.git

# Etape 2 : creer la branche develop depuis main
git checkout -b develop
git push -u origin develop

# Etape 3 : proteger les branches dans GitLab
# Settings > Repository > Protected Branches
# main   : Maintainers peuvent push, Developers peuvent merge request
# develop: Developers peuvent push et merge request

# Etape 4 : creer une branche de feature
git checkout -b feature/add-courses-endpoint
git push -u origin feature/add-courses-endpoint
```

**Pourquoi proteger les branches :** empecher un push direct sur `main` ou `develop` oblige a passer par un Merge Request, ce qui declenche le pipeline de validation avant toute integration.

---

## 3. Application Flask

### requirements.txt

```text
flask==3.0.3
flask-sqlalchemy==3.1.1
flask-migrate==4.0.7
psycopg2-binary==2.9.9
redis==5.0.4
gunicorn==22.0.0
python-dotenv==1.0.1
```

### requirements-dev.txt

```text
-r requirements.txt
pytest==8.2.2
pytest-cov==5.0.0
flake8==7.0.0
black==24.4.2
bandit==1.7.9
safety==3.2.3
```

**Explication :**
- `gunicorn` : serveur WSGI de production (remplace le serveur de developpement Flask)
- `psycopg2-binary` : pilote PostgreSQL pour Python
- `pytest-cov` : genere un rapport de couverture de code
- `bandit` : analyse de securite statique du code Python
- `safety` : verifie les vulnerabilites dans les dependances

### app/__init__.py

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from .config import Config

db = SQLAlchemy()

def create_app(config_class=Config):
    app = Flask(__name__)
    app.config.from_object(config_class)
    db.init_app(app)

    from .routes import bp
    app.register_blueprint(bp)

    return app
```

### app/config.py

```python
import os

class Config:
    SECRET_KEY = os.environ.get("SECRET_KEY", "dev-secret-key")
    SQLALCHEMY_DATABASE_URI = os.environ.get(
        "DATABASE_URL",
        "postgresql://skillhub:skillhub@db:5432/skillhub_db"
    )
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    REDIS_URL = os.environ.get("REDIS_URL", "redis://redis:6379/0")

class TestConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = "sqlite:///:memory:"
```

### app/routes.py

```python
from flask import Blueprint, jsonify

bp = Blueprint("main", __name__)

@bp.route("/health")
def health():
    return jsonify({"status": "ok", "service": "skillhub-learning"}), 200

@bp.route("/api/v1/courses")
def get_courses():
    return jsonify({"courses": []}), 200
```

### app/models.py

```python
from . import db

class Course(db.Model):
    __tablename__ = "courses"
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    description = db.Column(db.Text)
    created_at = db.Column(db.DateTime, server_default=db.func.now())
```

### tests/test_routes.py

```python
import pytest
from app import create_app
from app.config import TestConfig

@pytest.fixture
def client():
    app = create_app(TestConfig)
    with app.test_client() as client:
        yield client

def test_health_check(client):
    response = client.get("/health")
    assert response.status_code == 200
    data = response.get_json()
    assert data["status"] == "ok"

def test_get_courses(client):
    response = client.get("/api/v1/courses")
    assert response.status_code == 200
```

### .flake8

```ini
[flake8]
max-line-length = 88
extend-ignore = E203, W503
exclude =
    .git,
    __pycache__,
    .venv,
    migrations
```

**Explication :** `max-line-length = 88` correspond au formatage de Black. `extend-ignore` desactive deux regles incompatibles avec Black. Sans ce fichier, flake8 et black se contrediraient.

### .env.example

```env
SECRET_KEY=changez-moi-en-production
DATABASE_URL=postgresql://skillhub:skillhub@db:5432/skillhub_db
REDIS_URL=redis://redis:6379/0
FLASK_ENV=development
FLASK_DEBUG=1
POSTGRES_USER=skillhub
POSTGRES_PASSWORD=skillhub
POSTGRES_DB=skillhub_db
```

**Comment l'utiliser :**

```bash
# Copier le modele et remplir avec vos vraies valeurs
cp .env.example .env
# Ne jamais commiter .env dans Git
echo ".env" >> .gitignore
```

---

## 4. Dockerfile

### Version finale recommandee (multi-stage)

```dockerfile
# ============================================================
# STAGE 1 : builder - installe les dependances
# ============================================================
FROM python:3.12-slim AS builder

WORKDIR /app

# Copier uniquement les fichiers de dependances en premier
# Cela exploite le cache Docker : si requirements.txt n'a pas change,
# cette couche n'est pas reconstruite
COPY requirements.txt .

# --no-cache-dir : ne pas stocker le cache pip dans l'image
# --upgrade pip  : s'assurer d'avoir la derniere version de pip
RUN pip install --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# ============================================================
# STAGE 2 : production - image finale legere
# ============================================================
FROM python:3.12-slim AS production

# Creer un utilisateur non-root pour la securite
# Ne jamais faire tourner l'application en tant que root
RUN addgroup --system appgroup && \
    adduser --system --ingroup appgroup appuser

WORKDIR /app

# Copier les packages Python installes depuis le stage builder
COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=builder /usr/local/bin/gunicorn /usr/local/bin/gunicorn

# Copier le code source de l'application
COPY app/ ./app/

# Changer le proprietaire des fichiers vers l'utilisateur non-root
RUN chown -R appuser:appgroup /app

# Passer sur l'utilisateur non-root
USER appuser

# Exposer le port sur lequel gunicorn va ecouter
# EXPOSE est documentaire, il n'ouvre pas reellement le port
EXPOSE 5000

# Variables d'environnement par defaut
ENV FLASK_APP=app \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Commande de demarrage en production
# -w 4 : 4 workers pour gerer les requetes en parallele
# -b 0.0.0.0:5000 : ecouter sur toutes les interfaces reseau
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:create_app()"]
```

### Explication ligne par ligne des instructions Dockerfile

| Instruction | Role |
|-------------|------|
| `FROM` | Image de base a utiliser (python:3.12-slim = Python 3.12 sans les outils inutiles) |
| `AS builder` | Nomme ce stage pour le reutiliser avec `--from=builder` |
| `WORKDIR` | Definit le repertoire de travail dans le conteneur |
| `COPY` | Copie des fichiers de l'hote vers le conteneur |
| `RUN` | Execute une commande pendant la construction de l'image |
| `USER` | Definit l'utilisateur qui executera les commandes suivantes |
| `EXPOSE` | Documente le port utilise par le conteneur |
| `ENV` | Definit des variables d'environnement dans l'image |
| `CMD` | Commande executee au demarrage du conteneur |

### .dockerignore

```
.git
.gitignore
__pycache__
*.pyc
*.pyo
.pytest_cache
.coverage
htmlcov/
.env
.venv
venv/
*.egg-info
dist/
build/
README.md
docker-compose*.yml
.gitlab-ci.yml
tests/
```

**Pourquoi .dockerignore :** reduit la taille du contexte envoye au daemon Docker lors du `docker build`. Sans ce fichier, le dossier `.git` entier serait copie dans l'image.

---

## 5. Docker Compose

### docker-compose.yml - Fichier de base (commun a tous les environnements)

```yaml
version: "3.9"

# ============================================================
# SERVICES
# ============================================================
services:

  # Service principal : l'API Flask
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    image: registry.gitlab.com/votre-groupe/skillhub-learning:${IMAGE_TAG:-latest}
    container_name: skillhub_api
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - SECRET_KEY=${SECRET_KEY}
      - DATABASE_URL=postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend
      - frontend
    volumes:
      - api_logs:/app/logs

  # Base de donnees PostgreSQL
  db:
    image: postgres:16-alpine
    container_name: skillhub_db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${POSTGRES_USER:-skillhub}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD:-skillhub}
      - POSTGRES_DB=${POSTGRES_DB:-skillhub_db}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-skillhub} -d ${POSTGRES_DB:-skillhub_db}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  # Cache Redis
  redis:
    image: redis:7-alpine
    container_name: skillhub_redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  # Proxy inverse Nginx
  nginx:
    image: nginx:1.25-alpine
    container_name: skillhub_nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - nginx_certs:/etc/nginx/certs
    depends_on:
      - api
    networks:
      - frontend

# ============================================================
# VOLUMES - donnees persistantes
# ============================================================
volumes:
  postgres_data:
    driver: local
    name: skillhub_postgres_data
  redis_data:
    driver: local
    name: skillhub_redis_data
  api_logs:
    driver: local
    name: skillhub_api_logs
  nginx_certs:
    driver: local
    name: skillhub_nginx_certs

# ============================================================
# RESEAUX - isolation des communications
# ============================================================
networks:
  backend:
    driver: bridge
    name: skillhub_backend
    internal: true
  frontend:
    driver: bridge
    name: skillhub_frontend
```

**Explication des concepts Docker Compose :**

| Cle | Explication |
|-----|-------------|
| `depends_on` | Demarre les services dans l'ordre. `condition: service_healthy` attend que le healthcheck passe avant de demarrer le service suivant |
| `healthcheck` | Commande executee periodiquement pour verifier que le service fonctionne. Sans ca, `depends_on` ne garantit rien |
| `restart: unless-stopped` | Redemarrage automatique si le conteneur plante, sauf si l'arret est manuel |
| `networks: internal: true` | Le reseau `backend` n'est pas accessible depuis l'exterieur. Seuls les conteneurs dans ce reseau peuvent communiquer entre eux |
| `volumes: :ro` | Monte en lecture seule (`read-only`) pour empecher le conteneur de modifier le fichier de configuration |
| `${VARIABLE:-valeur_defaut}` | Syntaxe Docker Compose : utilise la variable d'environnement ou la valeur par defaut si elle n'est pas definie |

---

### docker-compose.override.yml - Surcharge pour le developpement local

Ce fichier est charge **automatiquement** par Docker Compose quand vous etes en local. Il surcharge `docker-compose.yml` sans le modifier.

```yaml
version: "3.9"

services:

  # En developpement : on monte le code source en volume pour le hot-reload
  api:
    build:
      target: builder
    command: flask run --host=0.0.0.0 --port=5000 --debug
    environment:
      - FLASK_ENV=development
      - FLASK_DEBUG=1
    volumes:
      - ./app:/app/app
    ports:
      - "5000:5000"

  # Interface d'administration PostgreSQL (uniquement en developpement)
  pgadmin:
    image: dpage/pgadmin4:8
    container_name: skillhub_pgadmin
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@skillhub.local
      - PGADMIN_DEFAULT_PASSWORD=admin
    ports:
      - "5050:80"
    depends_on:
      - db
    networks:
      - backend

  # Mailhog pour intercepter les emails en developpement
  mailhog:
    image: mailhog/mailhog:latest
    container_name: skillhub_mailhog
    ports:
      - "1025:1025"
      - "8025:8025"
    networks:
      - backend
```

**Pourquoi deux fichiers :** en developpement on veut le hot-reload, pgadmin, mailhog. En production on ne veut rien de tout ca. L'override permet de ne pas polluer la configuration de production.

---

### docker-compose.prod.yml - Configuration de production

```yaml
version: "3.9"

services:

  api:
    image: registry.gitlab.com/votre-groupe/skillhub-learning:${IMAGE_TAG}
    deploy:
      replicas: 2
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
    environment:
      - FLASK_ENV=production
      - FLASK_DEBUG=0

  db:
    environment:
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  nginx:
    ports:
      - "80:80"
      - "443:443"
```

**Comment l'utiliser en production :**

```bash
# Fusionner le fichier de base et le fichier de production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## 6. Pipeline GitLab CI/CD

### Ordre des stages

```
lint --> test --> build --> security --> deploy:staging --> deploy:production
```

**Pourquoi cet ordre :**
1. `lint` : verifier la syntaxe en premier, cout minimal, echec rapide
2. `test` : executer les tests si le code est syntaxiquement correct
3. `build` : construire l'image Docker seulement si les tests passent
4. `security` : scanner l'image construite pour des vulnerabilites
5. `deploy:staging` : deployer sur staging si tout est propre
6. `deploy:production` : deployer en production apres validation manuelle

---

### .gitlab-ci.yml - Fichier complet et ordonne

```yaml
# ============================================================
# DEFINITION DES STAGES (ordre obligatoire)
# ============================================================
stages:
  - lint
  - test
  - build
  - security
  - deploy

# ============================================================
# VARIABLES GLOBALES
# ============================================================
variables:
  # Nom de l'image dans le registre GitLab
  IMAGE_NAME: registry.gitlab.com/$CI_PROJECT_PATH
  # Tag de l'image : utilise le SHA du commit pour la tracabilite
  IMAGE_TAG: $CI_COMMIT_SHA
  # Desactive le clone complet (optimisation)
  GIT_DEPTH: "10"
  # Desactive TLS pour les communications avec le registre Docker interne
  DOCKER_TLS_CERTDIR: ""

# ============================================================
# TEMPLATES REUTILISABLES (ancres YAML)
# ============================================================

# Template pour les jobs Python (lint et test)
.python_template: &python_template
  image: python:3.12-slim
  before_script:
    - pip install --upgrade pip
    - pip install -r requirements-dev.txt
  cache:
    key: "$CI_COMMIT_REF_SLUG-pip"
    paths:
      - .pip_cache/
    policy: pull-push

# Template pour les regles sur les branches de feature
.rules_feature: &rules_feature
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH =~ /^feature\//'
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'

# ============================================================
# STAGE 1 : LINT
# Verifie la qualite du code sans l'executer
# ============================================================

lint:flake8:
  <<: *python_template
  stage: lint
  <<: *rules_feature
  script:
    - flake8 app/ tests/
  allow_failure: false

lint:black:
  <<: *python_template
  stage: lint
  <<: *rules_feature
  script:
    # --check : verifie sans modifier les fichiers
    # --diff  : affiche les differences
    - black --check --diff app/ tests/
  allow_failure: false

# ============================================================
# STAGE 2 : TEST
# Execute les tests et genere un rapport de couverture
# ============================================================

test:unit:
  <<: *python_template
  stage: test
  <<: *rules_feature
  services:
    # Base de donnees de test separee (sqlite en memoire via TestConfig)
    # Si vous avez besoin de PostgreSQL en test :
    - name: postgres:16-alpine
      alias: db
  variables:
    POSTGRES_USER: testuser
    POSTGRES_PASSWORD: testpass
    POSTGRES_DB: testdb
    DATABASE_URL: postgresql://testuser:testpass@db:5432/testdb
  script:
    # --cov=app           : mesurer la couverture du dossier app/
    # --cov-report=term   : afficher dans le terminal
    # --cov-report=xml    : generer coverage.xml pour GitLab
    # --cov-fail-under=70 : faire echouer si couverture < 70%
    - pytest tests/ --cov=app --cov-report=term --cov-report=xml --cov-fail-under=70 -v
  coverage: '/TOTAL.*\s+(\d+%)$/'
  artifacts:
    when: always
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
      junit: pytest-report.xml
    paths:
      - coverage.xml
      - htmlcov/
    expire_in: 7 days

# ============================================================
# STAGE 3 : BUILD
# Construit et pousse l'image Docker dans le registre GitLab
# Uniquement sur develop et main
# ============================================================

build:docker:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  before_script:
    # Se connecter au registre Docker de GitLab
    # CI_REGISTRY_USER et CI_REGISTRY_PASSWORD sont automatiquement
    # fournis par GitLab, pas besoin de les definir manuellement
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  script:
    # Construire l'image avec deux tags :
    # 1. Le SHA du commit (immuable, pour la tracabilite)
    # 2. Le nom de la branche (flottant, pour le deploiement)
    - |
      docker build \
        --target production \
        --tag "$IMAGE_NAME:$IMAGE_TAG" \
        --tag "$IMAGE_NAME:$CI_COMMIT_REF_SLUG" \
        --label "git.commit=$CI_COMMIT_SHA" \
        --label "git.branch=$CI_COMMIT_REF_NAME" \
        --label "build.date=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
        .
    - docker push "$IMAGE_NAME:$IMAGE_TAG"
    - docker push "$IMAGE_NAME:$CI_COMMIT_REF_SLUG"
  after_script:
    - docker logout "$CI_REGISTRY"

# ============================================================
# STAGE 4 : SECURITY
# Analyse statique du code et scan de l'image Docker
# Uniquement sur develop et main
# ============================================================

security:bandit:
  <<: *python_template
  stage: security
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    # -r app/ : analyser recursivement le dossier app/
    # -f json : sortie au format JSON
    # -o bandit-report.json : ecrire dans un fichier
    - bandit -r app/ -f json -o bandit-report.json || true
    - bandit -r app/ -ll
  artifacts:
    when: always
    paths:
      - bandit-report.json
    expire_in: 7 days

security:safety:
  <<: *python_template
  stage: security
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    # Verifier que les dependances n'ont pas de vulnerabilites connues
    - safety check -r requirements.txt --json > safety-report.json || true
    - safety check -r requirements.txt
  artifacts:
    when: always
    paths:
      - safety-report.json
    expire_in: 7 days

security:trivy:
  stage: security
  image: aquasec/trivy:latest
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  variables:
    TRIVY_NO_PROGRESS: "true"
    TRIVY_CACHE_DIR: ".trivycache/"
  cache:
    key: trivy-cache
    paths:
      - .trivycache/
  script:
    # Scanner l'image Docker pour des CVE (vulnerabilites connues)
    # --exit-code 1 : faire echouer le job si une vulnerabilite CRITICAL est trouvee
    # --severity HIGH,CRITICAL : ne signaler que les niveaux eleves
    - |
      trivy image \
        --exit-code 1 \
        --severity HIGH,CRITICAL \
        --format table \
        "$IMAGE_NAME:$IMAGE_TAG"
    # Generer aussi un rapport SARIF pour GitLab Security Dashboard
    - |
      trivy image \
        --format sarif \
        --output trivy-report.sarif \
        "$IMAGE_NAME:$IMAGE_TAG"
  artifacts:
    when: always
    reports:
      sast: trivy-report.sarif
    paths:
      - trivy-report.sarif
    expire_in: 7 days
  needs:
    - job: build:docker

# ============================================================
# STAGE 5 : DEPLOY
# Deploiement sur staging (develop) et production (main)
# ============================================================

deploy:staging:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
  environment:
    name: staging
    url: https://staging.skillhub.votre-domaine.com
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    # La cle SSH est stockee dans les variables GitLab CI/CD
    - echo "$STAGING_SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$STAGING_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$STAGING_USER@$STAGING_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${IMAGE_TAG} &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml pull api &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps api &&
        docker compose exec -T api flask db upgrade
      "
  needs:
    - job: build:docker
    - job: security:trivy

deploy:production:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  environment:
    name: production
    url: https://skillhub.votre-domaine.com
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$PRODUCTION_SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$PRODUCTION_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$PRODUCTION_USER@$PRODUCTION_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${IMAGE_TAG} &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml pull api &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps api &&
        docker compose exec -T api flask db upgrade
      "
  needs:
    - job: deploy:staging
```

---

### Explication des mots-cles GitLab CI/CD

| Mot-cle | Explication |
|---------|-------------|
| `stages` | Liste ordonnee des etapes. Les jobs d'un meme stage s'executent en parallele. L'etape suivante ne commence qu'apres la reussite de tous les jobs de l'etape actuelle |
| `image` | Image Docker utilisee pour executer le job |
| `services` | Conteneurs Docker demarres a cote du job (base de donnees de test, Docker-in-Docker) |
| `before_script` | Commandes executees avant `script`, dans chaque job qui l'utilise |
| `script` | Commandes principales du job |
| `after_script` | Commandes executees apres `script`, meme en cas d'echec |
| `rules` | Conditions de declenchement du job. Remplace `only`/`except` (deprecie) |
| `when: manual` | Le job ne se lance pas automatiquement, il faut cliquer dans l'interface GitLab |
| `artifacts` | Fichiers conserves apres le job et partages entre jobs |
| `cache` | Dossiers conserves entre executions du pipeline pour accelerer les builds |
| `needs` | Definit les dependances entre jobs. Permet d'executer un job sans attendre tous les jobs du stage precedent |
| `environment` | Lie le deploiement a un environnement GitLab (visible dans Deployments > Environments) |
| `allow_failure: false` | Le pipeline echoue si ce job echoue (comportement par defaut) |
| `coverage` | Expression reguliere pour extraire le pourcentage de couverture des logs |
| `<<: *nom_ancre` | Syntaxe YAML pour reutiliser un bloc (DRY - Don't Repeat Yourself) |
| `$CI_COMMIT_SHA` | Variable GitLab predifinie : hash complet du commit (40 caracteres) |
| `$CI_COMMIT_REF_SLUG` | Nom de la branche normalise pour une utilisation dans une URL (ex: `feature-add-login`) |
| `$CI_PIPELINE_SOURCE` | D'ou vient le declenchement : `push`, `merge_request_event`, `schedule`, etc. |

---

## 7. Variables et secrets GitLab

### Ou les configurer

Dans GitLab : `Settings > CI/CD > Variables`

### Variables a creer

| Nom de la variable | Type | Exemple de valeur | Description |
|--------------------|------|-------------------|-------------|
| `SECRET_KEY` | Variable | `un-secret-tres-long-et-aleatoire` | Cle secrete Flask |
| `POSTGRES_USER` | Variable | `skillhub` | Utilisateur PostgreSQL |
| `POSTGRES_PASSWORD` | Variable (masquee) | `motdepasse-fort` | Mot de passe PostgreSQL |
| `POSTGRES_DB` | Variable | `skillhub_db` | Nom de la base de donnees |
| `STAGING_HOST` | Variable | `192.168.1.100` | IP ou domaine du serveur staging |
| `STAGING_USER` | Variable | `deploy` | Utilisateur SSH staging |
| `STAGING_SSH_PRIVATE_KEY` | Variable (fichier) | `-----BEGIN...-----` | Cle SSH privee pour le staging |
| `PRODUCTION_HOST` | Variable | `prod.skillhub.com` | IP ou domaine du serveur de production |
| `PRODUCTION_USER` | Variable | `deploy` | Utilisateur SSH production |
| `PRODUCTION_SSH_PRIVATE_KEY` | Variable (fichier) | `-----BEGIN...-----` | Cle SSH privee pour la production |

### Generer une paire de cles SSH pour le deploiement

```bash
# Generer la paire de cles (sans passphrase pour l'automatisation)
ssh-keygen -t ed25519 -C "gitlab-ci-deploy" -f ~/.ssh/skillhub_deploy -N ""

# Afficher la cle publique (a copier sur le serveur cible)
cat ~/.ssh/skillhub_deploy.pub

# Afficher la cle privee (a coller dans la variable GitLab)
cat ~/.ssh/skillhub_deploy

# Sur le serveur cible : ajouter la cle publique
ssh-copy-id -i ~/.ssh/skillhub_deploy.pub deploy@votre-serveur
```

---

## 8. Commandes etape par etape

### Etape 1 : Preparer l'environnement local

```bash
# Cloner le projet depuis GitLab
git clone https://gitlab.com/votre-groupe/skillhub-learning.git
cd skillhub-learning

# Creer l'environnement virtuel Python
python3 -m venv .venv

# Activer l'environnement virtuel
source .venv/bin/activate         # Linux / macOS
# .venv\Scripts\activate          # Windows

# Installer les dependances de developpement
pip install -r requirements-dev.txt
```

### Etape 2 : Verifier la qualite du code localement

```bash
# Formater le code avec Black
black app/ tests/

# Verifier la conformite avec flake8
flake8 app/ tests/

# Executer les tests avec couverture
pytest tests/ --cov=app --cov-report=term -v

# Analyser la securite du code
bandit -r app/ -ll

# Verifier les vulnerabilites des dependances
safety check -r requirements.txt
```

### Etape 3 : Construire et tester l'image Docker

```bash
# Construire l'image Docker
docker build --target production -t skillhub-api:local .

# Verifier la taille de l'image
docker images skillhub-api

# Inspecter l'image (utilisateur, variables d'environnement, etc.)
docker inspect skillhub-api:local

# Scanner l'image pour des vulnerabilites
docker run --rm aquasec/trivy:latest image skillhub-api:local
```

### Etape 4 : Lancer l'environnement de developpement complet

```bash
# Copier le fichier d'environnement
cp .env.example .env

# Demarrer tous les services (docker-compose.yml + docker-compose.override.yml automatiquement)
docker compose up -d

# Verifier que tous les services sont en bonne sante
docker compose ps

# Voir les logs en temps reel
docker compose logs -f api

# Voir les logs d'un service specifique
docker compose logs -f db

# Executer les migrations de base de donnees
docker compose exec api flask db upgrade

# Ouvrir un shell dans le conteneur de l'API
docker compose exec api sh

# Executer les tests dans le conteneur
docker compose exec api pytest tests/ -v
```

### Etape 5 : Gestion des volumes et des reseaux

```bash
# Lister les volumes Docker
docker volume ls

# Inspecter un volume (voir ou sont stockees les donnees)
docker volume inspect skillhub_postgres_data

# Lister les reseaux Docker
docker network ls

# Inspecter un reseau (voir quels conteneurs sont connectes)
docker network inspect skillhub_backend

# Supprimer tous les conteneurs, reseaux et volumes (ATTENTION : perte de donnees)
docker compose down -v
```

### Etape 6 : Workflow Git complet

```bash
# Creer une branche de feature depuis develop
git checkout develop
git pull origin develop
git checkout -b feature/add-learning-path

# Travailler sur le code...
# Ajouter les fichiers modifies
git add app/routes.py tests/test_routes.py

# Creer un commit avec un message explicite
git commit -m "feat: add learning path endpoint with tests"

# Pousser la branche sur GitLab
git push -u origin feature/add-learning-path

# Dans GitLab : creer un Merge Request de feature/add-learning-path vers develop
# Le pipeline de lint + test se declenche automatiquement

# Apres validation du MR : merger dans develop
# Le pipeline complet (lint + test + build + security + deploy:staging) se declenche

# Apres validation sur staging : creer un MR de develop vers main
# Le pipeline complet se declenche
# Le job deploy:production est en "when: manual" et necessite un clic dans GitLab
```

### Etape 7 : Deployer en production manuellement

```bash
# Se connecter au serveur de production
ssh deploy@votre-serveur-production

# Creer le dossier du projet
mkdir -p /opt/skillhub
cd /opt/skillhub

# Copier le docker-compose.yml et docker-compose.prod.yml sur le serveur
# (via scp, git clone, ou variable CI/CD)

# Creer le fichier .env de production
nano .env

# Tirer la derniere image depuis le registre GitLab
export IMAGE_TAG=abc123def456  # SHA du commit a deployer
docker login registry.gitlab.com

# Lancer les services de production
docker compose -f docker-compose.yml -f docker-compose.prod.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Verifier le deploiement
docker compose ps
curl http://localhost:5000/health
```

### Etape 8 : Commandes de diagnostic et de maintenance

```bash
# Voir la consommation des ressources en temps reel
docker stats

# Voir les evenements Docker
docker events --filter container=skillhub_api

# Sauvegarder la base de donnees PostgreSQL
docker compose exec db pg_dump -U skillhub skillhub_db > backup_$(date +%Y%m%d).sql

# Restaurer une sauvegarde
docker compose exec -T db psql -U skillhub skillhub_db < backup_20250101.sql

# Mettre a jour uniquement le service API sans reconstruire les autres
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps api

# Nettoyer les images non utilisees
docker image prune -f

# Nettoyer tout ce qui n'est plus utilise (images, conteneurs arretes, reseaux, volumes non utilises)
docker system prune -f
```

---

## 9. Lexique des mots-cles

### Docker

| Terme | Definition |
|-------|-----------|
| **Image** | Modele immuable d'un conteneur. Analogie : une classe en POO. Contient le systeme de fichiers et les instructions de demarrage |
| **Conteneur** | Instance en cours d'execution d'une image. Analogie : un objet instancie depuis une classe |
| **Registry** | Depot de stockage d'images Docker. GitLab fournit son propre registry (`registry.gitlab.com`) |
| **Volume** | Mecanisme de persistance des donnees. Les donnees dans un volume survivent a la suppression du conteneur |
| **Bind mount** | Monte un dossier ou fichier de la machine hote dans le conteneur (`:ro` = lecture seule) |
| **Reseau bridge** | Reseau virtuel isole. Les conteneurs d'un meme reseau communiquent par leur nom de service |
| **Multi-stage build** | Technique Dockerfile utilisant plusieurs `FROM` pour produire une image finale legere en copiant uniquement les artefacts necessaires depuis les stages precedents |
| **ENTRYPOINT** | Commande principale du conteneur, difficile a surcharger. Utilise pour des binaires fixes |
| **CMD** | Arguments par defaut passee a l'ENTRYPOINT. Facilement surcharge avec `docker run image commande` |
| **healthcheck** | Commande executee periodiquement par Docker pour determiner si un service est pret a recevoir des connexions |
| **depends_on** | Garantit l'ordre de demarrage des services. Avec `condition: service_healthy`, attend que le healthcheck reussisse |
| **Docker Compose override** | Fichier `docker-compose.override.yml` charge automatiquement par Docker Compose pour surcharger la configuration de base |

### GitLab CI/CD

| Terme | Definition |
|-------|-----------|
| **Pipeline** | Ensemble ordonne de stages et de jobs. Se declenche sur un evenement (push, MR, schedule) |
| **Stage** | Groupe de jobs qui s'executent en parallele. Les stages s'executent sequentiellement |
| **Job** | Unite d'execution dans un pipeline. S'execute dans un conteneur Docker isole |
| **Runner** | Serveur qui execute les jobs. GitLab en fournit des partages, vous pouvez en installer un prive |
| **Artifact** | Fichier produit par un job et conserve apres son execution. Peut etre telecharge ou transmis aux jobs suivants |
| **Cache** | Dossiers conserves entre executions pour accelerer les builds (ex: cache pip, node_modules) |
| **Variable CI/CD** | Variable d'environnement injectee dans les jobs. Peut etre masquee et protegee |
| **Merge Request (MR)** | Equivalant GitLab des Pull Requests GitHub. Permet la revue de code avant fusion |
| **Environment** | Configuration nommee d'un deploiement (staging, production). Visible dans Deployments |
| **when: manual** | Le job necessite une action manuelle dans l'interface GitLab pour s'executer |
| **rules** | Conditions declaratives determinant si un job s'execute. Remplace `only` et `except` |
| **needs** | Dependance directe entre jobs. Permet de sauter l'attente d'un stage entier |
| **DinD (Docker-in-Docker)** | Service `docker:dind` permettant d'executer des commandes Docker dans un job CI/CD |
| **SAST** | Static Application Security Testing. Analyse le code source pour des vulnerabilites |

### DevSecOps

| Terme | Definition |
|-------|-----------|
| **flake8** | Linter Python qui verifie la conformite au style PEP 8 et detecte les erreurs de syntaxe |
| **black** | Formateur de code Python. Reformate automatiquement le code selon un style fixe et non-configurable |
| **bandit** | Analyseur de securite statique pour Python. Detecte les patterns dangereux (injection SQL, secrets en dur, etc.) |
| **safety** | Verifie les dependances Python contre la base de donnees de vulnerabilites connues (CVE) |
| **trivy** | Scanner de vulnerabilites pour images Docker, systemes de fichiers et depots Git |
| **CVE** | Common Vulnerabilities and Exposures. Identifiant standardise pour les vulnerabilites de securite connues |
| **SBOM** | Software Bill of Materials. Inventaire exhaustif des composants d'une application |
| **gunicorn** | Serveur HTTP WSGI Python de production. Gere plusieurs processus workers pour traiter les requetes en parallele |
| **pytest-cov** | Plugin pytest qui mesure la couverture de code (pourcentage de lignes executees par les tests) |
| **Cobertura** | Format XML de rapport de couverture de code. GitLab le comprend nativement pour afficher la couverture dans les MR |

---

## Resume : ordre de creation des fichiers

Suivez cet ordre pour eviter les erreurs de references manquantes :

1. `.gitignore` et `.env.example`
2. `requirements.txt` et `requirements-dev.txt`
3. `app/__init__.py`, `app/config.py`, `app/models.py`, `app/routes.py`
4. `tests/__init__.py`, `tests/test_routes.py`
5. `.flake8`
6. `Dockerfile` et `.dockerignore`
7. `docker-compose.yml`
8. `docker-compose.override.yml`
9. `docker-compose.prod.yml`
10. `.gitlab-ci.yml`

Verifier que tout fonctionne localement avant de pousser sur GitLab :

```bash
# Lancer le lint
flake8 app/ tests/ && black --check app/ tests/

# Lancer les tests
pytest tests/ -v

# Construire l'image
docker build --target production -t skillhub-api:test .

# Lancer les services
docker compose up -d && docker compose ps
```
