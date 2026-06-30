# Guide avance Git, Docker et CI/CD - Reference complete

## Table des matieres

1. [Cheatsheet Git - toutes les commandes](#1-cheatsheet-git---toutes-les-commandes)
2. [GitFlow vs GitHub Flow vs GitLab Flow](#2-gitflow-vs-github-flow-vs-gitlab-flow)
3. [Conventions de commits](#3-conventions-de-commits)
4. [merge vs rebase vs squash vs cherry-pick](#4-merge-vs-rebase-vs-squash-vs-cherry-pick)
5. [COPY dans Docker - tous les cas](#5-copy-dans-docker---tous-les-cas)
6. [Commandes Docker completes](#6-commandes-docker-completes)
7. [Stage test - toutes les façons de tester](#7-stage-test---toutes-les-façons-de-tester)
8. [Cas de deploiement CI/CD avec Docker](#8-cas-de-deploiement-cicd-avec-docker)

---

## 1. Cheatsheet Git - toutes les commandes

### Configuration initiale (a faire une seule fois)

```bash
# Definir son identite (apparait dans chaque commit)
git config --global user.name "Prenom Nom"
git config --global user.email "email@exemple.com"

# Definir l'editeur par defaut pour les messages de commit
git config --global core.editor "nano"
# ou pour VS Code :
git config --global core.editor "code --wait"

# Definir la branche par defaut au nom main (standard actuel)
git config --global init.defaultBranch main

# Activer la couleur dans le terminal
git config --global color.ui auto

# Afficher la configuration actuelle
git config --list

# Afficher une valeur precise
git config user.email
```

---

### Initialisation et clonage

```bash
# Initialiser un nouveau depot Git dans le dossier actuel
git init

# Initialiser un depot avec un dossier specifique
git init nom-du-projet

# Cloner un depot distant (telechargement complet)
git clone https://gitlab.com/groupe/projet.git

# Cloner dans un dossier avec un nom different
git clone https://gitlab.com/groupe/projet.git mon-dossier

# Cloner uniquement la branche main (plus rapide)
git clone --branch main --single-branch https://gitlab.com/groupe/projet.git

# Cloner avec une profondeur limitee (sans tout l'historique)
# Utile dans les pipelines CI/CD pour accelerer le clone
git clone --depth 1 https://gitlab.com/groupe/projet.git
```

---

### Etat et inspection

```bash
# Voir l'etat des fichiers (modifies, staged, non suivis)
git status

# Version courte (moins verbose)
git status -s

# Voir les differences des fichiers modifies (non staged)
git diff

# Voir les differences des fichiers staged (prets pour le commit)
git diff --staged
# Alias identique :
git diff --cached

# Voir les differences entre deux branches
git diff develop..main

# Voir les differences entre deux commits
git diff abc1234..def5678

# Voir les differences d'un fichier specifique
git diff main..develop -- app/routes.py

# Voir l'historique des commits
git log

# Historique condense (une ligne par commit)
git log --oneline

# Historique avec graphe des branches
git log --oneline --graph --all --decorate

# Historique des 5 derniers commits
git log -5 --oneline

# Historique d'un fichier specifique
git log --oneline -- app/routes.py

# Voir le contenu d'un commit precis
git show abc1234

# Voir qui a modifie chaque ligne d'un fichier
git blame app/routes.py
```

---

### Gestion des fichiers

```bash
# Ajouter un fichier au staging area (preparer pour le commit)
git add app/routes.py

# Ajouter plusieurs fichiers
git add app/routes.py app/models.py

# Ajouter un dossier entier
git add app/

# Ajouter tous les fichiers modifies et nouveaux (attention aux fichiers sensibles)
git add .

# Ajouter interactivement (choisir les morceaux a ajouter)
git add -p

# Retirer un fichier du staging area (annuler le git add) sans modifier le fichier
git restore --staged app/routes.py

# Annuler les modifications d'un fichier (DESTRUCTIF : perte des modifications)
git restore app/routes.py

# Supprimer un fichier du suivi Git ET du disque
git rm app/fichier_inutile.py

# Supprimer un fichier du suivi Git SANS le supprimer du disque
# Utile pour un fichier qu'on aurait oublie de mettre dans .gitignore
git rm --cached .env

# Renommer ou deplacer un fichier (Git garde l'historique)
git mv app/ancien_nom.py app/nouveau_nom.py
```

---

### Commits

```bash
# Creer un commit avec un message
git commit -m "feat: add user authentication endpoint"

# Creer un commit et ouvrir l'editeur pour le message
git commit

# Ajouter tous les fichiers suivis ET commiter en une commande
# (ne prend pas en compte les nouveaux fichiers non suivis)
git commit -am "fix: correct database connection timeout"

# Modifier le DERNIER commit (message ou contenu)
# ATTENTION : ne jamais faire sur un commit deja pousse
git commit --amend -m "feat: add user authentication with JWT"

# Modifier le dernier commit en ajoutant des fichiers sans changer le message
git add app/fichier_oublie.py
git commit --amend --no-edit
```

---

### Branches

```bash
# Lister les branches locales
git branch

# Lister les branches locales et distantes
git branch -a

# Lister les branches distantes uniquement
git branch -r

# Creer une nouvelle branche (sans basculer dessus)
git branch feature/add-login

# Basculer sur une branche existante
git checkout develop
# Syntaxe moderne recommandee :
git switch develop

# Creer et basculer sur une nouvelle branche en une commande
git checkout -b feature/add-login
# Syntaxe moderne :
git switch -c feature/add-login

# Creer une branche a partir d'une autre branche specifique
git checkout -b feature/add-login develop
# Signifie : creer feature/add-login depuis le point actuel de develop

# Renommer la branche actuelle
git branch -m nouveau-nom

# Supprimer une branche locale (apres fusion)
git branch -d feature/add-login

# Supprimer une branche locale de force (meme sans fusion)
git branch -D feature/add-login

# Supprimer une branche distante
git push origin --delete feature/add-login

# Voir quelle branche distante suit la branche locale
git branch -vv
```

---

### Remote (depot distant)

```bash
# Voir les depots distants configures
git remote -v

# Ajouter un depot distant nomme "origin"
git remote add origin https://gitlab.com/groupe/projet.git

# Ajouter un second depot distant (ex: pour mirrorer sur GitHub)
git remote add github https://github.com/utilisateur/projet.git

# Modifier l'URL d'un depot distant
git remote set-url origin https://gitlab.com/nouveau-groupe/projet.git

# Supprimer un depot distant
git remote remove github

# Telecharger les changements distants SANS les appliquer
git fetch origin

# Telecharger toutes les branches distantes
git fetch --all

# Telecharger les changements distants ET les appliquer sur la branche actuelle
git pull origin develop

# Telecharger avec rebase au lieu de merge (historique plus propre)
git pull --rebase origin develop

# Pousser la branche actuelle vers le depot distant
git push origin feature/add-login

# Pousser et configurer le tracking en meme temps (-u = --set-upstream)
# Apres ca, un simple "git push" suffit
git push -u origin feature/add-login

# Pousser toutes les branches locales
git push --all origin

# Forcer le push (DANGEREUX sur main/develop - ecrase l'historique distant)
git push --force origin feature/add-login

# Force push avec protection (echoue si quelqu'un a pousse entre temps)
git push --force-with-lease origin feature/add-login
```

---

### Stash (mise en attente temporaire)

```bash
# Mettre de cote les modifications en cours (sans commiter)
# Utile pour changer de branche proprement
git stash

# Mettre de cote avec un message descriptif
git stash save "travail en cours sur l'authentification"

# Lister les stashs
git stash list

# Recuperer le dernier stash et le supprimer de la liste
git stash pop

# Recuperer un stash specifique sans le supprimer
git stash apply stash@{2}

# Supprimer le dernier stash
git stash drop

# Supprimer tous les stashs
git stash clear
```

---

### Tags (etiquettes de version)

```bash
# Creer un tag leger sur le commit actuel
git tag v1.0.0

# Creer un tag annote (avec message, date, auteur) - recommande
git tag -a v1.0.0 -m "Version 1.0.0 - premiere release stable"

# Creer un tag sur un commit specifique
git tag -a v0.9.0 abc1234 -m "Version 0.9.0 - beta"

# Lister les tags
git tag

# Voir le detail d'un tag
git show v1.0.0

# Pousser un tag specifique vers le depot distant
git push origin v1.0.0

# Pousser tous les tags
git push origin --tags

# Supprimer un tag local
git tag -d v1.0.0

# Supprimer un tag distant
git push origin --delete v1.0.0
```

---

### Reset et revert (annuler des commits)

```bash
# --soft : annule le commit mais garde les modifications dans le staging area
# Utile pour reformuler un message de commit ou decouper un gros commit
git reset --soft HEAD~1

# --mixed (defaut) : annule le commit et sort les fichiers du staging area
# Les modifications restent dans les fichiers
git reset HEAD~1
git reset --mixed HEAD~1

# --hard : annule le commit et SUPPRIME toutes les modifications
# DESTRUCTIF et irreversible (sauf avec git reflog)
git reset --hard HEAD~1

# Annuler les 3 derniers commits
git reset --soft HEAD~3

# Revenir a un commit precis (identifie par son SHA)
git reset --hard abc1234

# ALTERNATIVE SURE : revert cree un nouveau commit qui annule un commit precedent
# Ne modifie pas l'historique, utilisable sur des commits deja pousses
git revert abc1234

# Revert sans ouvrir l'editeur
git revert abc1234 --no-edit

# Revert plusieurs commits
git revert abc1234..def5678
```

---

### Reflog (historique de toutes les actions)

```bash
# Voir toutes les actions recentes (meme les commits supprimes)
# Permet de recuperer un commit apres un git reset --hard
git reflog

# Revenir a un etat precedent trouve dans le reflog
git reset --hard HEAD@{3}
```

---

## 2. GitFlow vs GitHub Flow vs GitLab Flow

### Comparaison des trois modeles

| Critere | GitFlow | GitHub Flow | GitLab Flow |
|---------|---------|-------------|-------------|
| Complexite | Elevee | Simple | Moyenne |
| Branches permanentes | main, develop | main | main + branches d'env. |
| Branches temporaires | feature, release, hotfix | feature | feature, hotfix |
| Adapte pour | Releases versionnees | Deploiement continu | Environnements multiples |
| Taille d'equipe | Moyenne a grande | Petite a moyenne | Moyenne a grande |
| Cadence de release | Periodique | Continue | Continue ou periodique |

---

### GitFlow - Modele complet

GitFlow convient aux projets avec des versions numerotees (v1.0, v2.0) et des cycles de release bien definis.

```
main      ─────────────────────────────────────────────────>
           ^                    ^                  ^
           | tag v1.0           | tag v1.1         | tag v2.0
develop   ─┴──────────────┬────┴────────────┬──────┴────────>
                          |                 |
feature/* ────────────────┘                 |
                                            |
release/1.1 ────────────────────────────────┘
                (corrections de bugs avant release)

hotfix/* ──────────────────────────────────────────────────>
          (correctif urgent depuis main vers main ET develop)
```

**Branches dans GitFlow :**

| Branche | Role | Cree depuis | Fusionne dans |
|---------|------|-------------|---------------|
| `main` | Code en production, tags de version | - | - |
| `develop` | Integration des features, reflet du prochain release | main | main (via release) |
| `feature/*` | Developpement d'une fonctionnalite | develop | develop |
| `release/*` | Preparation d'un release (corrections mineures) | develop | main ET develop |
| `hotfix/*` | Correction urgente en production | main | main ET develop |

```bash
# --- INITIALISATION GitFlow ---

# Initialiser GitFlow (installe l'outil git-flow si disponible)
git flow init
# Reponses aux questions :
# Branch name for production releases: main
# Branch name for "next release": develop
# Feature branch prefix: feature/
# Release branch prefix: release/
# Hotfix branch prefix: hotfix/

# --- FEATURE ---

# Demarrer une feature (cree feature/add-login depuis develop)
git flow feature start add-login
# Equivalent manuel :
git checkout -b feature/add-login develop

# Terminer une feature (fusionne dans develop et supprime la branche)
git flow feature finish add-login
# Equivalent manuel :
git checkout develop
git merge --no-ff feature/add-login
git branch -d feature/add-login

# Publier une feature sur le depot distant (pour collaborer)
git flow feature publish add-login

# --- RELEASE ---

# Demarrer une release 1.1.0 depuis develop
git flow release start 1.1.0
# Equivalent manuel :
git checkout -b release/1.1.0 develop

# Corriger un bug dans la release
git commit -m "fix: correct login redirect on mobile"

# Terminer la release (fusionne dans main ET develop, cree le tag)
git flow release finish 1.1.0
# Equivalent manuel :
git checkout main
git merge --no-ff release/1.1.0
git tag -a v1.1.0 -m "Version 1.1.0"
git checkout develop
git merge --no-ff release/1.1.0
git branch -d release/1.1.0

# Pousser le tag et les branches
git push origin main develop --tags

# --- HOTFIX ---

# Demarrer un hotfix depuis main (correctif urgent)
git flow hotfix start fix-critical-auth-bug
# Equivalent manuel :
git checkout -b hotfix/fix-critical-auth-bug main

# Corriger le bug
git commit -m "fix: resolve token expiration vulnerability"

# Terminer le hotfix (fusionne dans main ET develop, cree le tag)
git flow hotfix finish fix-critical-auth-bug
# Equivalent manuel :
git checkout main
git merge --no-ff hotfix/fix-critical-auth-bug
git tag -a v1.1.1 -m "Hotfix 1.1.1"
git checkout develop
git merge --no-ff hotfix/fix-critical-auth-bug
git branch -d hotfix/fix-critical-auth-bug
```

---

### GitHub Flow - Modele simplifie

GitHub Flow convient aux projets en deploiement continu ou chaque merge sur main est immediatement deploye.

```
main   ──────────────────────────────────────────────────>
         ^           ^              ^
         | PR merge  | PR merge     | PR merge
feature ─┘           |              |
                     |              |
feature ─────────────┘              |
                                    |
feature ─────────────────────────────┘
```

```bash
# Toujours partir depuis main a jour
git checkout main
git pull origin main

# Creer une branche de feature avec un nom descriptif
git checkout -b feature/add-course-enrollment

# Travailler, commiter regulierement
git add .
git commit -m "feat: add enrollment form validation"
git commit -m "test: add enrollment unit tests"

# Pousser regulierement pour sauvegarder et permettre la revue
git push -u origin feature/add-course-enrollment

# Creer un Pull Request sur GitHub / Merge Request sur GitLab
# La CI/CD se declenche automatiquement

# Apres revue et approbation : merger dans main
# Le deploiement en production se declenche automatiquement
```

---

### GitLab Flow - Modele avec environnements

GitLab Flow ajoute des branches d'environnement entre main et la production. Adapte aux projets avec plusieurs environnements (staging, production).

```
main         ────────────────────────────────────────────>
              |              |
              | (auto)        | (auto)
staging       ────────────────────────────────────────────>
                              |
                              | (manuel)
production    ────────────────────────────────────────────>

feature/* --> main --> staging --> production
```

```bash
# Les branches d'environnement ne recoivent jamais de commits directs
# Elles recoivent uniquement des merges depuis la branche superieure

# Flux correct :
# 1. Developper sur feature/*
git checkout -b feature/add-mentoring-session
# ... travail ...
git push -u origin feature/add-mentoring-session

# 2. Merger dans main via Merge Request (pipeline lint + test)

# 3. Merger main dans staging via Merge Request (pipeline + deploy staging)
git checkout staging
git merge main
git push origin staging

# 4. Merger staging dans production via Merge Request (manuel, apres validation)
git checkout production
git merge staging
git push origin production
```

---

### Regles de bonne pratique communes

```bash
# Toujours tirer les dernieres modifications avant de creer une branche
git pull origin develop

# Ne jamais travailler directement sur main ou develop
# Toujours passer par une branche et un Merge Request

# Faire des commits atomiques (un commit = une chose)
# Mauvais :
git commit -m "diverses modifications"
# Bon :
git commit -m "feat: add course search endpoint"
git commit -m "test: add unit tests for course search"

# Pousser regulierement pour eviter les conflits de merge
git push origin feature/ma-feature

# Supprimer les branches apres le merge
git branch -d feature/ma-feature
git push origin --delete feature/ma-feature
```

---

## 3. Conventions de commits

### Format Conventional Commits

```
<type>(<scope>): <description courte>

<corps optionnel - explication detaillee>

<footer optionnel - BREAKING CHANGE ou references d'issues>
```

### Types de commits

| Type | Quand l'utiliser | Exemple |
|------|-----------------|---------|
| `feat` | Nouvelle fonctionnalite | `feat: add user authentication` |
| `fix` | Correction de bug | `fix: resolve token expiration issue` |
| `docs` | Documentation uniquement | `docs: update API endpoint documentation` |
| `style` | Formatage, espaces, points-virgules | `style: apply black formatting` |
| `refactor` | Refactorisation sans ajout de feature ni correction | `refactor: extract database logic to service layer` |
| `test` | Ajout ou modification de tests | `test: add integration tests for auth routes` |
| `chore` | Maintenance, mise a jour de dependances | `chore: update flask to 3.0.3` |
| `perf` | Amelioration des performances | `perf: add Redis caching for course list` |
| `ci` | Modifications du pipeline CI/CD | `ci: add trivy security scan stage` |
| `build` | Modifications du systeme de build | `build: update Dockerfile to multi-stage` |
| `revert` | Annulation d'un commit precedent | `revert: revert "feat: add user authentication"` |

### Exemples complets

```bash
# Feature simple
git commit -m "feat(courses): add pagination to course list endpoint"

# Correction de bug avec reference a une issue
git commit -m "fix(auth): resolve JWT token not refreshing

The token refresh endpoint was returning 401 when the refresh
token was valid but issued more than 1 hour ago.

Closes #42"

# Breaking change (changement d'API incompatible avec l'existant)
git commit -m "feat(api): rename /courses to /api/v1/courses

BREAKING CHANGE: all course endpoints now require /api/v1/ prefix.
Clients must update their base URL."

# Scope optionnel (la partie entre parentheses)
git commit -m "feat: add global error handler"
git commit -m "feat(auth): add JWT middleware"
git commit -m "test(courses): add unit tests for course model"
```

---

## 4. merge vs rebase vs squash vs cherry-pick

### Visualisation de depart

Supposons cet historique :

```
main   : A -- B -- C
                    \
feature:             D -- E -- F
```

---

### git merge (fusion avec conservation de l'historique)

```
main   : A -- B -- C ────────────── M
                    \              /
feature:             D -- E -- F ──
```

Le commit M est un "merge commit". Il a deux parents (C et F). L'historique de la branche feature est conserve tel quel.

```bash
# Se placer sur la branche qui recoit la fusion
git checkout main

# Fusionner feature dans main
git merge feature/add-login

# --no-ff : force la creation d'un merge commit meme si fast-forward est possible
# Recommande pour garder une trace claire des merges
git merge --no-ff feature/add-login

# --ff-only : n'accepte que les fast-forward (echoue si un merge commit serait necessaire)
git merge --ff-only feature/add-login

# En cas de conflit :
# Editer les fichiers en conflit
# Les conflits ressemblent a :
# <<<<<<< HEAD
# code de la branche actuelle (main)
# =======
# code de la branche a fusionner (feature)
# >>>>>>> feature/add-login

# Apres resolution :
git add fichier_resolu.py
git merge --continue

# Annuler le merge et revenir a l'etat avant
git merge --abort
```

**Quand utiliser merge :**
- Sur les branches principales (develop, main) pour garder une trace claire des integrations
- Quand vous voulez conserver l'historique exact de chaque branche
- Pour les Merge Requests / Pull Requests

---

### git rebase (rejouer les commits sur une nouvelle base)

```
Avant :
main   : A -- B -- C
                    \
feature:             D -- E -- F

Apres git rebase main (depuis la branche feature) :
main   : A -- B -- C
                    \
feature:             D' -- E' -- F'
```

Les commits D, E, F sont "rejoues" sur C. Ils deviennent D', E', F' (nouveaux SHA meme si le contenu est identique).

```bash
# Se placer sur la branche a rebaser
git checkout feature/add-login

# Rebaser sur main (rejouer les commits de feature sur main)
git rebase main

# En cas de conflit pendant le rebase :
# Editer les fichiers en conflit
git add fichier_resolu.py
git rebase --continue

# Annuler le rebase
git rebase --abort

# Apres un rebase, le push doit etre force car l'historique a change
# Utiliser --force-with-lease (plus sur que --force)
git push --force-with-lease origin feature/add-login

# Rebase interactif : reordonner, fusionner, modifier, supprimer des commits
# HEAD~3 = les 3 derniers commits
git rebase -i HEAD~3
# Dans l'editeur qui s'ouvre :
# pick abc1234 feat: add login form
# pick def5678 fix: typo in login form
# pick ghi9012 test: add login tests
#
# Changer "pick" par :
# r (reword)  : modifier le message du commit
# e (edit)    : modifier le contenu du commit
# s (squash)  : fusionner avec le commit precedent (garde les deux messages)
# f (fixup)   : fusionner avec le commit precedent (supprime ce message)
# d (drop)    : supprimer ce commit
```

**Quand utiliser rebase :**
- Sur une branche de feature avant de faire un Merge Request (pour avoir un historique propre)
- Pour mettre a jour votre branche feature avec les derniers commits de develop
- Ne JAMAIS rebaser une branche partagee ou deja poussee (sauf avec --force-with-lease en connaissance de cause)

---

### git merge --squash (ecraser tous les commits en un seul)

```
Avant :
main   : A -- B -- C
                    \
feature:             D -- E -- F

Apres git merge --squash (depuis main) :
main   : A -- B -- C -- S
```

S contient les modifications de D + E + F en un seul commit. La branche feature n'est pas fusionnee, S n'a qu'un seul parent (C).

```bash
# Se placer sur la branche qui recoit
git checkout main

# Ecraser tous les commits de feature en un seul
git merge --squash feature/add-login

# A ce stade, les modifications sont dans le staging area mais pas commitees
# Il faut commiter manuellement
git commit -m "feat: add complete login feature"

# Supprimer la branche feature apres
git branch -d feature/add-login
```

**Quand utiliser squash :**
- Quand la branche feature contient des commits "wip", "correction", "typo" qui ne valent pas la peine d'etre gardes
- Pour un historique de main tres propre avec un commit par feature
- Dans GitLab : option "Squash commits when merge request is accepted"

---

### git cherry-pick (copier un commit specifique)

Cherry-pick copie un commit d'une branche vers une autre, sans fusionner toute la branche.

```
Avant :
main   : A -- B -- C
develop: A -- B -- D -- E -- F

# On veut seulement le commit E dans main

Apres git cherry-pick E :
main   : A -- B -- C -- E'
develop: A -- B -- D -- E -- F
```

```bash
# Trouver le SHA du commit a copier
git log --oneline develop

# Copier ce commit dans la branche actuelle
git checkout main
git cherry-pick abc1234

# Cherry-pick sans creer de commit (laisse les modifications en staging)
git cherry-pick abc1234 --no-commit

# Cherry-pick d'une plage de commits (de abc jusqu'a def inclus)
git cherry-pick abc1234^..def5678

# En cas de conflit :
git add fichier_resolu.py
git cherry-pick --continue

# Annuler
git cherry-pick --abort
```

**Quand utiliser cherry-pick :**
- Appliquer un hotfix sur plusieurs branches (main ET develop)
- Recuperer une seule correction d'une branche sans tout merger
- Backporter une correction sur une ancienne version

---

### Tableau comparatif

| Commande | Modifie l'historique | SHA des commits | Utilisation typique |
|----------|---------------------|-----------------|---------------------|
| `merge --no-ff` | Non (ajoute) | Conserves | Merge Request, integration de feature |
| `rebase` | Oui (rejoue) | Changes (D→D') | Nettoyer avant MR, mettre a jour sa branche |
| `merge --squash` | Non (un seul commit) | Nouveau | Feature complete avec commits intermediaires |
| `cherry-pick` | Non (copie) | Nouveau | Appliquer un correctif specifique |

---

## 5. COPY dans Docker - tous les cas

### Cas 1 : Copier un fichier unique

```dockerfile
# Syntaxe : COPY <source_hote> <destination_conteneur>
COPY requirements.txt /app/requirements.txt

# Equivalent plus court (le / final signifie que c'est un dossier)
COPY requirements.txt /app/
```

---

### Cas 2 : Copier plusieurs fichiers en une instruction

```dockerfile
# Copier plusieurs fichiers dans le meme dossier
# Le dernier argument est toujours la destination
COPY requirements.txt requirements-dev.txt /app/

# Avec des jokers (globbing)
# Copier tous les fichiers .txt
COPY *.txt /app/

# Copier tous les fichiers Python a la racine
COPY *.py /app/
```

---

### Cas 3 : Copier un dossier entier

```dockerfile
# Copier le dossier app/ et tout son contenu dans /app/app/
COPY app/ /app/app/

# Copier le contenu de app/ directement dans /app/ (sans creer de sous-dossier)
# La difference est subtile : COPY app/ /app/ copie le contenu, pas le dossier
COPY app/ /app/
```

---

### Cas 4 : Copier depuis un stage precedent (multi-stage)

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt --target=/build/packages

FROM python:3.12-slim AS production
# --from=builder : copie depuis le stage nomme "builder"
# Copier les packages installes sans pip ni les outils de build
COPY --from=builder /build/packages /usr/local/lib/python3.12/site-packages
COPY app/ /app/app/
```

---

### Cas 5 : Copier depuis une image externe

```dockerfile
FROM python:3.12-slim AS production

# Copier un binaire depuis une image officielle sans l'installer
# Utile pour des outils comme wait-for-it, gosu, etc.
COPY --from=docker.io/library/busybox:latest /bin/wget /usr/local/bin/wget

COPY app/ /app/
```

---

### Cas 6 : Copier avec preservation des permissions

```dockerfile
# --chown : changer le proprietaire au moment de la copie
# Evite un RUN chown supplementaire (moins de couches)
COPY --chown=appuser:appgroup app/ /app/app/

# Avec des IDs numeriques (plus portable si les noms d'utilisateurs different)
COPY --chown=1000:1000 app/ /app/app/
```

---

### Cas 7 : Copier avec --chmod (Docker 20.10+)

```dockerfile
# Copier un script et le rendre executable directement
COPY --chmod=755 scripts/entrypoint.sh /entrypoint.sh

# Copier un fichier de configuration en lecture seule
COPY --chmod=644 nginx/nginx.conf /etc/nginx/nginx.conf
```

---

### Cas 8 : Copier des fichiers caches (patterns)

```dockerfile
# Copier tous les fichiers .py dans tous les sous-dossiers
# Le ** necessaire pour la recursivite
COPY app/**/*.py /app/app/

# Copier tous les fichiers sauf ceux dans .dockerignore
# (le .dockerignore s'applique automatiquement a toutes les instructions COPY)
COPY . /app/
```

---

### ADD vs COPY : quand utiliser lequel

`COPY` et `ADD` font la meme chose dans le cas le plus courant, mais `ADD` a des fonctionnalites supplementaires qui peuvent etre surprenantes.

```dockerfile
# COPY : comportement simple et previsible (recommande dans 95% des cas)
COPY requirements.txt /app/

# ADD cas 1 : extraction automatique des archives .tar.gz
# Docker extrait l'archive automatiquement
ADD source-code.tar.gz /app/
# Equivalent avec COPY (plus explicite) :
COPY source-code.tar.gz /app/
RUN tar -xzf /app/source-code.tar.gz -C /app/ && rm /app/source-code.tar.gz

# ADD cas 2 : telechargement depuis une URL (DECONSEILLE)
# Cree une couche Docker qui ne peut pas etre mise en cache proprement
ADD https://example.com/fichier.tar.gz /tmp/
# Alternative recommandee avec curl (meilleur controle) :
RUN curl -fsSL https://example.com/fichier.tar.gz -o /tmp/fichier.tar.gz && \
    tar -xzf /tmp/fichier.tar.gz -C /app/ && \
    rm /tmp/fichier.tar.gz
```

**Regle simple : utilisez toujours COPY sauf si vous avez besoin de l'extraction automatique d'archive.**

---

### Optimisation de l'ordre des COPY (cache Docker)

```dockerfile
# MAUVAIS : toute modification du code source invalide le cache pip
FROM python:3.12-slim
COPY . /app/
RUN pip install -r /app/requirements.txt

# BON : si requirements.txt n'a pas change, la couche pip est en cache
FROM python:3.12-slim
WORKDIR /app
# Copier d'abord uniquement les fichiers de dependances
COPY requirements.txt .
# Installer les dependances (mis en cache si requirements.txt n'a pas change)
RUN pip install --no-cache-dir -r requirements.txt
# Copier le code source en dernier (change a chaque commit)
COPY app/ ./app/
```

**Principe : copier d'abord ce qui change rarement, copier le code en dernier.**

---

## 6. Commandes Docker completes

### Construction d'images

```bash
# Construction basique
docker build -t mon-image:latest .

# Specifier un Dockerfile different
docker build -f Dockerfile.prod -t mon-image:prod .

# Specifier un stage cible (multi-stage)
docker build --target production -t mon-image:prod .

# Passer des arguments de build (disponibles avec ARG dans le Dockerfile)
docker build --build-arg PYTHON_VERSION=3.12 -t mon-image .

# Construire sans utiliser le cache
docker build --no-cache -t mon-image .

# Afficher les etapes de construction
docker build --progress=plain -t mon-image .

# Tagger avec plusieurs tags en une commande
docker build \
  -t registry.gitlab.com/groupe/projet:latest \
  -t registry.gitlab.com/groupe/projet:v1.2.3 \
  -t registry.gitlab.com/groupe/projet:$(git rev-parse --short HEAD) \
  .
```

---

### Lancement de conteneurs

```bash
# Lancer un conteneur en arriere-plan (-d = detached)
docker run -d mon-image

# Lancer et nommer le conteneur
docker run -d --name skillhub_api mon-image

# Lancer avec mapping de port (port_hote:port_conteneur)
docker run -d -p 5000:5000 --name skillhub_api mon-image

# Lancer avec des variables d'environnement
docker run -d \
  -e DATABASE_URL=postgresql://user:pass@db:5432/dbname \
  -e SECRET_KEY=mon-secret \
  mon-image

# Lancer avec un fichier .env
docker run -d --env-file .env mon-image

# Lancer avec un volume (persistance)
docker run -d -v postgres_data:/var/lib/postgresql/data postgres:16

# Lancer avec un bind mount (dossier local dans le conteneur)
docker run -d -v $(pwd)/app:/app/app mon-image

# Lancer avec un bind mount en lecture seule
docker run -d -v $(pwd)/config:/app/config:ro mon-image

# Lancer et supprimer le conteneur a l'arret (--rm)
docker run --rm -it mon-image sh

# Lancer avec une politique de redemarrage
docker run -d --restart unless-stopped mon-image

# Lancer en limitant les ressources
docker run -d \
  --memory="512m" \
  --cpus="1.5" \
  mon-image

# Lancer en interactif avec un terminal
docker run -it mon-image bash
docker run -it python:3.12-slim sh

# Lancer en surchargeant la commande CMD
docker run -it mon-image pytest tests/ -v

# Lancer en surchargeant l'entrypoint
docker run -it --entrypoint sh mon-image
```

---

### Gestion des conteneurs

```bash
# Lister les conteneurs en cours d'execution
docker ps

# Lister tous les conteneurs (y compris arretes)
docker ps -a

# Voir seulement les IDs des conteneurs
docker ps -q

# Arreter un conteneur (envoie SIGTERM, attend 10s, puis SIGKILL)
docker stop skillhub_api

# Arreter brutalement un conteneur (SIGKILL immediat)
docker kill skillhub_api

# Demarrer un conteneur arrete
docker start skillhub_api

# Redemarrer un conteneur
docker restart skillhub_api

# Supprimer un conteneur arrete
docker rm skillhub_api

# Forcer la suppression d'un conteneur en cours d'execution
docker rm -f skillhub_api

# Supprimer tous les conteneurs arretes
docker container prune

# Executer une commande dans un conteneur en cours d'execution
docker exec skillhub_api flask db upgrade

# Ouvrir un shell interactif dans un conteneur en cours
docker exec -it skillhub_api sh
docker exec -it skillhub_api bash

# Executer en tant qu'un utilisateur specifique
docker exec -it -u root skillhub_api sh

# Voir les logs d'un conteneur
docker logs skillhub_api

# Suivre les logs en temps reel (-f = follow)
docker logs -f skillhub_api

# Voir les 50 dernières lignes de logs
docker logs --tail 50 skillhub_api

# Voir les logs avec horodatage
docker logs -t skillhub_api

# Copier un fichier depuis un conteneur vers l'hote
docker cp skillhub_api:/app/logs/error.log ./error.log

# Copier un fichier depuis l'hote vers un conteneur
docker cp ./config.json skillhub_api:/app/config.json

# Voir les statistiques de consommation en temps reel
docker stats

# Voir les statistiques d'un conteneur specifique
docker stats skillhub_api

# Inspecter la configuration complete d'un conteneur
docker inspect skillhub_api

# Voir uniquement l'adresse IP du conteneur
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' skillhub_api

# Voir les processus en cours dans un conteneur
docker top skillhub_api

# Voir les ports exposes
docker port skillhub_api
```

---

### Gestion des images

```bash
# Lister les images locales
docker images
docker image ls

# Supprimer une image
docker rmi mon-image:latest
docker image rm mon-image:latest

# Supprimer toutes les images non utilisees (dangling)
docker image prune

# Supprimer toutes les images (ATTENTION)
docker image prune -a

# Tagger une image existante
docker tag mon-image:latest mon-image:v1.0.0

# Voir l'historique des couches d'une image
docker history mon-image:latest

# Voir la taille de chaque couche
docker history --no-trunc mon-image:latest

# Inspecter une image
docker inspect mon-image:latest

# Sauvegarder une image dans un fichier tar (sans registry)
docker save -o skillhub_api.tar mon-image:latest

# Charger une image depuis un fichier tar
docker load -i skillhub_api.tar

# Exporter le systeme de fichiers d'un conteneur (sans les metadonnees)
docker export skillhub_api -o conteneur.tar
```

---

### Registre Docker

```bash
# Se connecter au registre Docker Hub
docker login

# Se connecter au registre GitLab
docker login registry.gitlab.com

# Se connecter avec identifiants (non recommande en production - mot de passe visible)
docker login -u utilisateur -p motdepasse registry.gitlab.com

# Se connecter avec un token (recommande)
echo "$GITLAB_TOKEN" | docker login registry.gitlab.com -u "$GITLAB_USER" --password-stdin

# Pousser une image vers le registre
docker push registry.gitlab.com/groupe/projet:latest

# Tirer une image depuis le registre
docker pull registry.gitlab.com/groupe/projet:latest

# Se deconnecter
docker logout registry.gitlab.com
```

---

### Volumes

```bash
# Creer un volume nomme
docker volume create postgres_data

# Lister les volumes
docker volume ls

# Inspecter un volume (voir le chemin de stockage sur l'hote)
docker volume inspect postgres_data

# Supprimer un volume
docker volume rm postgres_data

# Supprimer tous les volumes non utilises
docker volume prune

# Sauvegarder le contenu d'un volume
docker run --rm \
  -v postgres_data:/source:ro \
  -v $(pwd)/backup:/backup \
  alpine \
  tar -czf /backup/postgres_data_$(date +%Y%m%d).tar.gz -C /source .

# Restaurer un volume depuis une sauvegarde
docker run --rm \
  -v postgres_data:/target \
  -v $(pwd)/backup:/backup:ro \
  alpine \
  tar -xzf /backup/postgres_data_20250101.tar.gz -C /target
```

---

### Reseaux

```bash
# Lister les reseaux
docker network ls

# Creer un reseau bridge
docker network create mon-reseau

# Creer un reseau avec un sous-reseau specifique
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --gateway 172.20.0.1 \
  skillhub_backend

# Inspecter un reseau
docker network inspect skillhub_backend

# Connecter un conteneur a un reseau
docker network connect skillhub_backend skillhub_api

# Deconnecter un conteneur d'un reseau
docker network disconnect skillhub_backend skillhub_api

# Supprimer un reseau
docker network rm skillhub_backend

# Supprimer tous les reseaux non utilises
docker network prune
```

---

### Nettoyage global

```bash
# Supprimer tout ce qui n'est pas utilise (conteneurs, reseaux, images, cache de build)
docker system prune

# Inclure aussi les volumes (TRES DANGEREUX - perte de donnees)
docker system prune --volumes

# Voir l'espace occupe par Docker
docker system df

# Voir le detail de l'espace occupe
docker system df -v
```

---

### Commandes Docker Compose

```bash
# Demarrer tous les services en arriere-plan
docker compose up -d

# Demarrer en affichant les logs
docker compose up

# Demarrer uniquement certains services
docker compose up -d api db

# Reconstruire les images avant de demarrer
docker compose up -d --build

# Forcer la recreation des conteneurs
docker compose up -d --force-recreate

# Utiliser plusieurs fichiers compose
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Arreter les services (conserve les conteneurs et volumes)
docker compose stop

# Arreter et supprimer les conteneurs et reseaux
docker compose down

# Arreter et supprimer les conteneurs, reseaux ET volumes
docker compose down -v

# Arreter et supprimer les conteneurs, reseaux, volumes ET images
docker compose down -v --rmi all

# Voir l'etat des services
docker compose ps

# Voir les logs de tous les services
docker compose logs

# Suivre les logs en temps reel
docker compose logs -f

# Voir les logs d'un service specifique
docker compose logs -f api

# Executer une commande dans un service
docker compose exec api flask db upgrade
docker compose exec api sh

# Executer sans terminal interactif (pour les scripts CI/CD)
docker compose exec -T api pytest tests/ -v

# Lancer un service one-shot (sans demarrer les dependances)
docker compose run --rm api pytest tests/ -v

# Lancer un service one-shot avec toutes les dependances
docker compose run --rm --service-ports api

# Scaler un service (lancer plusieurs instances)
docker compose up -d --scale api=3

# Tirer les dernieres images
docker compose pull

# Construire les images
docker compose build

# Construire une image specifique
docker compose build api

# Construire sans cache
docker compose build --no-cache

# Voir la configuration fusionnee (utile pour deboguer)
docker compose config

# Supprimer les conteneurs arretes
docker compose rm

# Redemarrer un service
docker compose restart api
```

---

## 7. Stage test - toutes les façons de tester

### Installation des requirements dans le pipeline

```yaml
# Methode 1 : installation directe (simple mais lente)
test:unit:
  image: python:3.12-slim
  script:
    - pip install -r requirements-dev.txt
    - pytest tests/

# Methode 2 : avec cache pip (plus rapide a partir du second run)
test:unit:
  image: python:3.12-slim
  variables:
    PIP_CACHE_DIR: "$CI_PROJECT_DIR/.pip_cache"
  cache:
    key: "$CI_COMMIT_REF_SLUG-pip"
    paths:
      - .pip_cache/
  before_script:
    - pip install --cache-dir .pip_cache -r requirements-dev.txt
  script:
    - pytest tests/

# Methode 3 : avec une image Docker pre-construite contenant les dependances
# Creer une image "builder" qui contient deja les dependances
# et la pousser dans le registre GitLab
# Plus rapide mais necessite de maintenir cette image
test:unit:
  image: registry.gitlab.com/groupe/skillhub-learning/test-env:latest
  script:
    - pytest tests/

# Methode 4 : utiliser docker compose pour orchestrer les services de test
test:integration:
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker compose -f docker-compose.test.yml up -d
    - docker compose -f docker-compose.test.yml exec -T api pytest tests/integration/ -v
    - docker compose -f docker-compose.test.yml down
```

---

### docker-compose.test.yml - Environnement de test isole

```yaml
version: "3.9"

services:
  api:
    build:
      context: .
      target: builder
    command: pytest tests/ --cov=app --cov-report=xml -v
    environment:
      - DATABASE_URL=postgresql://testuser:testpass@db_test:5432/testdb
      - FLASK_ENV=testing
    depends_on:
      db_test:
        condition: service_healthy
    volumes:
      - ./tests:/app/tests
      - test_results:/app/test_results
    networks:
      - test_network

  db_test:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=testuser
      - POSTGRES_PASSWORD=testpass
      - POSTGRES_DB=testdb
    tmpfs:
      - /var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U testuser -d testdb"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - test_network

volumes:
  test_results:

networks:
  test_network:
    driver: bridge
```

**Pourquoi `tmpfs` pour la base de tests :** stocke les donnees de PostgreSQL en RAM plutot que sur disque. Plus rapide pour les tests, et les donnees sont automatiquement supprimees a l'arret.

---

### Options pytest importantes

```bash
# Executer tous les tests
pytest

# Executer un fichier specifique
pytest tests/test_routes.py

# Executer une fonction de test specifique
pytest tests/test_routes.py::test_health_check

# Executer en affichant les print() et les logs
pytest -s

# Mode verbose (affiche le nom de chaque test)
pytest -v

# Les deux en meme temps
pytest -sv

# Arreter au premier echec
pytest -x

# Arreter apres 3 echecs
pytest --maxfail=3

# Rejouer les tests en echec du dernier run
pytest --lf

# Afficher les tests les plus lents
pytest --durations=10

# Executer uniquement les tests avec un marqueur specifique
pytest -m "not slow"
pytest -m "integration"

# Couverture de code
pytest --cov=app

# Couverture avec rapport HTML
pytest --cov=app --cov-report=html

# Couverture avec rapport XML (pour GitLab)
pytest --cov=app --cov-report=xml

# Plusieurs formats en meme temps
pytest --cov=app --cov-report=term --cov-report=xml --cov-report=html

# Echouer si la couverture est inferieure a 80%
pytest --cov=app --cov-fail-under=80

# Rapport JUnit XML (pour GitLab Test Reports)
pytest --junitxml=pytest-report.xml

# Tout en meme temps (pour la CI)
pytest tests/ \
  -v \
  --cov=app \
  --cov-report=term \
  --cov-report=xml \
  --cov-fail-under=70 \
  --junitxml=pytest-report.xml
```

---

### Commandes d'analyse de securite

```bash
# Bandit - analyse statique du code Python
bandit -r app/
# -ll : afficher seulement les niveaux MEDIUM et HIGH
bandit -r app/ -ll
# Sortie JSON
bandit -r app/ -f json -o bandit-report.json
# Ignorer un test specifique (B101 = assert utilise)
bandit -r app/ --skip B101

# Safety - vulnerabilites des dependances
safety check -r requirements.txt
safety check -r requirements.txt --json > safety-report.json
# Ignorer une CVE specifique
safety check -r requirements.txt --ignore 12345

# Trivy - scan de l'image Docker
trivy image mon-image:latest
trivy image --severity HIGH,CRITICAL mon-image:latest
trivy image --format sarif --output trivy.sarif mon-image:latest
# Scanner un dossier de fichiers (sans image Docker)
trivy fs --security-checks vuln,config .
```

---

## 8. Cas de deploiement CI/CD avec Docker

### Cas 1 : Deploiement via SSH sur un VPS (deja couvert, rappel)

```yaml
deploy:vps:
  stage: deploy
  image: alpine:3.19
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$SERVER_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$SERVER_USER@$SERVER_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${CI_COMMIT_SHA} &&
        docker compose pull api &&
        docker compose up -d --no-deps api
      "
```

---

### Cas 2 : Deploiement avec Docker Swarm

Docker Swarm est l'orchestrateur natif de Docker. Plus simple que Kubernetes, il permet la gestion de clusters multi-noeud.

```yaml
# docker-stack.yml (syntaxe pour Docker Swarm)
version: "3.9"

services:
  api:
    image: registry.gitlab.com/groupe/skillhub-learning:${IMAGE_TAG}
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
        failure_action: rollback
      rollback_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
        reservations:
          cpus: "0.25"
          memory: 128M
    ports:
      - "5000:5000"
    networks:
      - skillhub_network
    secrets:
      - db_password
      - secret_key

  db:
    image: postgres:16-alpine
    deploy:
      replicas: 1
      placement:
        constraints:
          - "node.role == manager"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - skillhub_network
    secrets:
      - db_password

  nginx:
    image: nginx:1.25-alpine
    deploy:
      replicas: 2
    ports:
      - "80:80"
    networks:
      - skillhub_network

volumes:
  postgres_data:

networks:
  skillhub_network:
    driver: overlay

secrets:
  db_password:
    external: true
  secret_key:
    external: true
```

```yaml
# .gitlab-ci.yml - job de deploiement Swarm
deploy:swarm:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SWARM_MANAGER_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$SWARM_MANAGER_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$SWARM_USER@$SWARM_MANAGER_HOST" "
        export IMAGE_TAG=${CI_COMMIT_SHA} &&
        docker stack deploy \
          --compose-file /opt/skillhub/docker-stack.yml \
          --with-registry-auth \
          skillhub
      "
    # Verifier le deploiement
    - |
      ssh "$SWARM_USER@$SWARM_MANAGER_HOST" "
        docker stack ps skillhub --no-trunc
      "
```

**Commandes Docker Swarm essentielles :**

```bash
# Initialiser un swarm sur le premier noeud (manager)
docker swarm init --advertise-addr 192.168.1.100

# Rejoindre le swarm comme worker (commande donnee par docker swarm init)
docker swarm join --token SWMTKN-1-xxxxx 192.168.1.100:2377

# Lister les noeuds du swarm
docker node ls

# Deployer ou mettre a jour un stack
docker stack deploy -c docker-stack.yml --with-registry-auth skillhub

# Lister les stacks
docker stack ls

# Voir les services d'un stack
docker stack services skillhub

# Voir les taches (instances) d'un service
docker stack ps skillhub

# Voir les logs d'un service Swarm
docker service logs skillhub_api

# Forcer un redeploi (utile si l'image :latest a change)
docker service update --force skillhub_api

# Passer a 5 replicas
docker service scale skillhub_api=5

# Supprimer un stack
docker stack rm skillhub

# Creer un secret Swarm
echo "mon-mot-de-passe" | docker secret create db_password -

# Lister les secrets
docker secret ls
```

---

### Cas 3 : Deploiement Blue/Green (zero downtime)

Le deploiement Blue/Green maintient deux environnements identiques. Un seul recoit le trafic a la fois. Pour deployer, on met a jour l'environnement inactif, on teste, puis on bascule le trafic.

```
         [Nginx]
            |
  ┌─────────┴──────────┐
  |                    |
[Blue:5001]        [Green:5002]
  (actif v1.0)       (attente v1.1)

Apres deploiement :
  [Nginx] --> [Green:5002] (actif v1.1)
  [Blue:5001] en attente (rollback possible)
```

```yaml
# .gitlab-ci.yml - deploiement Blue/Green
deploy:blue-green:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  environment:
    name: production
  before_script:
    - apk add --no-cache openssh-client curl
    - eval $(ssh-agent -s)
    - echo "$PROD_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$PROD_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$PROD_USER@$PROD_HOST" "
        # Determiner quel environment est actif
        ACTIVE=$(docker ps --filter name=skillhub_blue --format '{{.Names}}' | grep -c blue || echo 0)

        if [ \$ACTIVE -gt 0 ]; then
          # Blue est actif, on deploie sur Green
          NEW_ENV=green
          NEW_PORT=5002
          OLD_ENV=blue
        else
          # Green est actif (ou premier deploiement), on deploie sur Blue
          NEW_ENV=blue
          NEW_PORT=5001
          OLD_ENV=green
        fi

        echo \"Deploiement sur \$NEW_ENV (port \$NEW_PORT)\"

        # Lancer le nouvel environnement
        docker run -d \
          --name skillhub_\${NEW_ENV} \
          --network skillhub_network \
          -e DATABASE_URL=${DATABASE_URL} \
          -e SECRET_KEY=${SECRET_KEY} \
          registry.gitlab.com/groupe/skillhub-learning:${CI_COMMIT_SHA}

        # Attendre que le nouveau conteneur soit pret
        sleep 10
        curl -f http://localhost:\${NEW_PORT}/health || exit 1

        # Basculer Nginx vers le nouvel environnement
        sed -i \"s/skillhub_\${OLD_ENV}/skillhub_\${NEW_ENV}/g\" /etc/nginx/conf.d/skillhub.conf
        nginx -s reload

        # Attendre quelques secondes
        sleep 5

        # Supprimer l'ancien environnement
        docker stop skillhub_\${OLD_ENV} || true
        docker rm skillhub_\${OLD_ENV} || true
      "
```

---

### Cas 4 : Deploiement avec rollback automatique

```yaml
# .gitlab-ci.yml avec rollback automatique en cas d'echec
deploy:with-rollback:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  before_script:
    - apk add --no-cache openssh-client curl
    - eval $(ssh-agent -s)
    - echo "$PROD_SSH_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$PROD_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$PROD_USER@$PROD_HOST" "
        # Sauvegarder le tag actuel pour le rollback
        PREVIOUS_TAG=\$(docker inspect skillhub_api --format '{{.Config.Image}}' 2>/dev/null || echo 'none')
        echo \"Version precedente : \$PREVIOUS_TAG\"

        # Deployer la nouvelle version
        docker pull registry.gitlab.com/groupe/skillhub-learning:${CI_COMMIT_SHA}

        docker stop skillhub_api || true
        docker rm skillhub_api || true

        docker run -d \
          --name skillhub_api \
          --restart unless-stopped \
          --network skillhub_frontend \
          -e DATABASE_URL=${DATABASE_URL} \
          registry.gitlab.com/groupe/skillhub-learning:${CI_COMMIT_SHA}

        # Verifier que le service repond dans les 30 secondes
        for i in \$(seq 1 6); do
          sleep 5
          if curl -sf http://localhost:5000/health; then
            echo 'Deploiement reussi'
            exit 0
          fi
          echo \"Tentative \$i/6...\"
        done

        # Echec : rollback vers la version precedente
        echo 'ECHEC - Rollback en cours vers' \$PREVIOUS_TAG
        docker stop skillhub_api || true
        docker rm skillhub_api || true
        docker run -d \
          --name skillhub_api \
          --restart unless-stopped \
          --network skillhub_frontend \
          -e DATABASE_URL=${DATABASE_URL} \
          \$PREVIOUS_TAG
        exit 1
      "
```

---

### Cas 5 : Deploiement sur plusieurs environnements en parallele

```yaml
# .gitlab-ci.yml - deploy sur staging ET pre-production en meme temps
.deploy_template: &deploy_template
  stage: deploy
  image: alpine:3.19
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$TARGET_HOST" >> ~/.ssh/known_hosts
  script:
    - |
      ssh "$TARGET_USER@$TARGET_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${CI_COMMIT_SHA} &&
        docker compose pull api &&
        docker compose up -d --no-deps api
      "

deploy:staging:
  <<: *deploy_template
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
  variables:
    TARGET_HOST: "$STAGING_HOST"
    TARGET_USER: "$STAGING_USER"
  environment:
    name: staging
    url: https://staging.skillhub.com

deploy:preprod:
  <<: *deploy_template
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
  variables:
    TARGET_HOST: "$PREPROD_HOST"
    TARGET_USER: "$PREPROD_USER"
  environment:
    name: preprod
    url: https://preprod.skillhub.com

# Les deux jobs s'executent en parallele car ils sont dans le meme stage
# et aucun n'a de "needs" vers l'autre
```

---

### Cas 6 : Deploiement avec migration de base de donnees

```yaml
# .gitlab-ci.yml - migration avant deploiement
stages:
  - lint
  - test
  - build
  - security
  - migrate
  - deploy

migrate:database:
  stage: migrate
  image: python:3.12-slim
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  before_script:
    - pip install -r requirements.txt
  script:
    - flask db upgrade
  environment:
    name: production
  # Ce job s'execute avant le deploiement
  # Si la migration echoue, le deploiement ne se lance pas

deploy:production:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  needs:
    - job: migrate:database
    - job: build:docker
  # ... reste du job de deploiement
```

---

### Cas 7 : Deploiement avec notification Slack/Email

```yaml
deploy:production:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  script:
    - echo "Deploiement de $CI_COMMIT_SHA..."
    # ... commandes de deploiement ...
  after_script:
    # Notification de succes ou d'echec
    - |
      if [ "$CI_JOB_STATUS" == "success" ]; then
        MESSAGE="Deploiement reussi - $CI_PROJECT_NAME $CI_COMMIT_SHORT_SHA par $GITLAB_USER_NAME"
        COLOR="good"
      else
        MESSAGE="ECHEC deploiement - $CI_PROJECT_NAME $CI_COMMIT_SHORT_SHA par $GITLAB_USER_NAME"
        COLOR="danger"
      fi

      # Notification Slack
      curl -X POST -H 'Content-type: application/json' \
        --data "{\"attachments\":[{\"color\":\"$COLOR\",\"text\":\"$MESSAGE\"}]}" \
        "$SLACK_WEBHOOK_URL"
```

---

### Cas 8 : Pipeline complet avec tous les cas (fichier de reference final)

```yaml
stages:
  - lint
  - test
  - build
  - security
  - deploy

variables:
  IMAGE_NAME: registry.gitlab.com/$CI_PROJECT_PATH
  IMAGE_TAG: $CI_COMMIT_SHA
  GIT_DEPTH: "10"
  DOCKER_TLS_CERTDIR: ""

# ---- TEMPLATES ----

.python_job: &python_job
  image: python:3.12-slim
  variables:
    PIP_CACHE_DIR: "$CI_PROJECT_DIR/.pip_cache"
  cache:
    key: "$CI_COMMIT_REF_SLUG-pip"
    paths:
      - .pip_cache/
  before_script:
    - pip install --cache-dir .pip_cache -r requirements-dev.txt

.docker_job: &docker_job
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
  after_script:
    - docker logout "$CI_REGISTRY"

.deploy_ssh: &deploy_ssh
  image: alpine:3.19
  before_script:
    - apk add --no-cache openssh-client curl
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh

# ---- LINT ----

lint:flake8:
  <<: *python_job
  stage: lint
  script:
    - flake8 app/ tests/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH'

lint:black:
  <<: *python_job
  stage: lint
  script:
    - black --check --diff app/ tests/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH'

# ---- TEST ----

test:unit:
  <<: *python_job
  stage: test
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH'
  script:
    - pytest tests/ --cov=app --cov-report=term --cov-report=xml --cov-fail-under=70 -v --junitxml=pytest-report.xml
  coverage: '/TOTAL.*\s+(\d+%)$/'
  artifacts:
    when: always
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
      junit: pytest-report.xml
    expire_in: 7 days

# ---- BUILD ----

build:docker:
  <<: *docker_job
  stage: build
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - |
      docker build \
        --target production \
        --tag "$IMAGE_NAME:$IMAGE_TAG" \
        --tag "$IMAGE_NAME:$CI_COMMIT_REF_SLUG" \
        .
    - docker push "$IMAGE_NAME:$IMAGE_TAG"
    - docker push "$IMAGE_NAME:$CI_COMMIT_REF_SLUG"

# ---- SECURITY ----

security:bandit:
  <<: *python_job
  stage: security
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - bandit -r app/ -ll
  artifacts:
    when: always
    paths:
      - bandit-report.json
    expire_in: 7 days

security:trivy:
  stage: security
  image: aquasec/trivy:latest
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
    - if: '$CI_COMMIT_BRANCH == "main"'
  needs:
    - job: build:docker
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL "$IMAGE_NAME:$IMAGE_TAG"
    - trivy image --format sarif --output trivy.sarif "$IMAGE_NAME:$IMAGE_TAG"
  artifacts:
    when: always
    reports:
      sast: trivy.sarif
    expire_in: 7 days

# ---- DEPLOY ----

deploy:staging:
  <<: *deploy_ssh
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
  environment:
    name: staging
    url: https://staging.skillhub.com
  script:
    - ssh-keyscan -H "$STAGING_HOST" >> ~/.ssh/known_hosts
    - |
      ssh "$STAGING_USER@$STAGING_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${CI_COMMIT_SHA} &&
        docker compose pull api &&
        docker compose up -d --no-deps api
      "
  needs:
    - job: build:docker
    - job: security:trivy

deploy:production:
  <<: *deploy_ssh
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  environment:
    name: production
    url: https://skillhub.com
  script:
    - ssh-keyscan -H "$PRODUCTION_HOST" >> ~/.ssh/known_hosts
    - |
      ssh "$PRODUCTION_USER@$PRODUCTION_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${CI_COMMIT_SHA} &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml pull api &&
        docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --no-deps api
      "
  needs:
    - job: deploy:staging

# Job de rollback manuel (disponible a tout moment sur main)
rollback:production:
  stage: deploy
  image: alpine:3.19
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
  environment:
    name: production
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$PRODUCTION_SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$PRODUCTION_HOST" >> ~/.ssh/known_hosts
  script:
    # Revenir a la version precedente (tag de la branche = latest de develop)
    - |
      ssh "$PRODUCTION_USER@$PRODUCTION_HOST" "
        cd /opt/skillhub &&
        export IMAGE_TAG=${ROLLBACK_TAG:-develop} &&
        docker compose pull api &&
        docker compose up -d --no-deps api
      "
  # Ce job est independant, pas de "needs"
```

---

### Resume des 8 cas de deploiement

| Cas | Methode | Avantages | Inconvenients |
|-----|---------|-----------|---------------|
| 1 | SSH + docker compose | Simple, controle total | Manuel, un seul serveur |
| 2 | Docker Swarm | Multi-noeuds, rolling update natif | Moins puissant que Kubernetes |
| 3 | Blue/Green | Zero downtime, rollback instantane | Double les ressources |
| 4 | Rollback automatique | Securite, recuperation auto | Complexite du script |
| 5 | Multi-environnements | Staging + preprod en parallele | Coût de plusieurs serveurs |
| 6 | Avec migration DB | Ordre garanti schema+app | Risque si migration echoue |
| 7 | Avec notifications | Equipe informee en temps reel | Depend d'une integration externe |
| 8 | Pipeline complet | Tous les cas couverts | Complexe a maintenir |
