# Cours 04 - Guide de préparation EC03
## Concepteur Développeur Web Full Stack - Bloc 2

> Durée de l'épreuve : 4h | Mode : Individuel sur ordinateur
> Projet : SkillHub | Compétences évaluées : C7 à C13

## Table des matières

1. [Présentation de l'épreuve EC03](#1-présentation-de-lépreuve-ec03)
2. [Installer l'environnement sur Windows 11 sans droits admin](#2-installer-lenvironnement-sur-windows-11-sans-droits-admin)
3. [Vérification complète de l'environnement](#3-vérification-complète-de-lenvironnement)
4. [Compétences évaluées C7 à C13](#4-compétences-évaluées-c7-à-c13)
5. [Stratégie pour réussir l'épreuve](#5-stratégie-pour-réussir-lépreuve)

---

## 1. Présentation de l'épreuve EC03

### Informations générales

| Élément | Détail |
|---------|--------|
| Bloc évalué | BC02 - Concevoir et réaliser des applications Back-end sur des architectures serveur complexes |
| Durée | 4 heures |
| Mode | Individuel sur ordinateur |
| Livrable | Le code produit par le candidat |
| Compétences validées | C7, C8, C9, C10, C11, C12, C13 |

### Le projet SkillHub

**SkillHub** est la plateforme fil rouge de l'épreuve. C'est une application interne d'entreprise permettant de :
- Référencer les compétences des collaborateurs
- Proposer des formations
- Suivre les parcours d'apprentissage
- Faciliter la montée en compétence des équipes

**EC03** constitue la première brique back-end structurante du système, qui gère les données et la logique métier.

### Deux sujets possibles

| Sujet | Module | Description |
|-------|--------|-------------|
| Examen | SkillHub Learning | Gestion des formations |
| Rattrapage | SkillHub Mentoring | Gestion du mentorat |

Les deux versions évaluent les mêmes compétences techniques, avec le même niveau d'exigence. Seul le contexte fonctionnel change.

### Ce que l'épreuve attend

En tant que développeur back-end, tu dois :
- Structurer l'application selon une architecture claire (MVC, DDD)
- Concevoir les modèles de données (entités, relations)
- Implémenter les traitements métier (services, logique)
- Gérer la persistance des données (Doctrine, migrations)
- Proposer une solution de stockage complémentaire (NoSQL, MongoDB)
- Justifier tes choix techniques

L'application produite doit être : **fonctionnelle, cohérente, évolutive et maintenable**.

### Technologies attendues

| Catégorie | Technologie recommandée |
|-----------|------------------------|
| Langage | PHP 8.2+ (orienté objet) |
| Framework | Symfony 7.4 LTS (MVC) |
| Base de données SQL | MySQL 8.0 ou PostgreSQL |
| Base de données NoSQL | MongoDB |
| Gestion de version | Git + GitLab |
| Environnement | XAMPP / Docker |

---

## 2. Installer l'environnement sur Windows 11 sans droits admin

### Vue d'ensemble des outils à installer

```
PHP (via XAMPP)   ->  C:\DEV26\Xampp\php\
Composer          ->  installé via installer officiel
Symfony CLI       ->  C:\Utilisateurs\cdwfsec03\tools\
```

### Étape 1 - Vérifier le chemin de PHP

PHP est fourni par **XAMPP**. Le chemin à utiliser est :

```
C:\DEV26\Xampp\php
```

Ce dossier doit contenir le fichier `php.exe`. Vérifie qu'il existe avant de continuer.

### Étape 2 - Ajouter PHP au PATH utilisateur

Le PATH est la liste des dossiers où Windows cherche les exécutables. Sans cette étape, `php` ne sera pas reconnu en ligne de commande.

1. Ouvrir le menu Démarrer
2. Rechercher : `variables d'environnement`
3. Cliquer sur : **Modifier les variables d'environnement pour votre compte**
4. Dans la section **Variables utilisateur**, sélectionner `Path`
5. Cliquer sur **Modifier**
6. Cliquer sur **Nouveau** et ajouter :
   ```
   C:\DEV26\Xampp\php
   ```
7. Cliquer sur **OK** pour valider

### Étape 3 - Vérifier que PHP fonctionne

Ouvrir un **nouveau terminal PowerShell** (important : fermer et rouvrir le terminal pour que le PATH soit pris en compte), puis exécuter :

```powershell
php -v
```

Résultat attendu :
```
PHP 8.2.x (cli) ...
```

### Étape 4 - Installer Composer

**Composer** est le gestionnaire de dépendances PHP (comme npm pour JavaScript).

1. Aller sur le site officiel : `https://getcomposer.org/download/`
2. Télécharger **Composer-Setup.exe**
3. Lancer l'installateur
4. Vérifier que le chemin PHP indiqué est :
   ```
   C:\DEV26\Xampp\php\php.exe
   ```
5. Terminer l'installation

### Étape 5 - Vérifier que Composer fonctionne

Fermer puis rouvrir PowerShell, puis exécuter :

```powershell
composer -V
```

Résultat attendu :
```
Composer version 2.x.x
```

### Étape 6 - Installer Symfony CLI

La **Symfony CLI** est un outil en ligne de commande qui facilite la création et la gestion de projets Symfony.

1. Aller sur le site officiel : `https://symfony.com/download`
2. Télécharger la version **Windows AMD64**
3. Dézipper le fichier dans :
   ```
   C:\Utilisateurs\cdwfsec03\tools\
   ```
4. Le dossier doit contenir le fichier `symfony.exe`

### Étape 7 - Ajouter Symfony CLI au PATH utilisateur

Même procédure que pour PHP :

1. Ouvrir les variables d'environnement
2. Modifier `Path` dans les variables utilisateur
3. Ajouter le chemin :
   ```
   C:\Utilisateurs\cdwfsec03\tools
   ```
4. Valider avec OK

### Étape 8 - Vérifier Symfony CLI

Dans PowerShell :

```powershell
symfony -v
```

Résultat attendu :
```
Symfony CLI version x.x.x
```

---

## 3. Vérification complète de l'environnement

### Commande de vérification globale

Exécuter ces 3 commandes d'un coup pour vérifier que tout fonctionne :

```powershell
php -v
composer -V
symfony -v
```

### Vérification des prérequis Symfony

```powershell
symfony check:requirements
```

Cette commande vérifie que toutes les extensions PHP nécessaires sont activées.

### Résumé des chemins

| Outil | Chemin |
|-------|--------|
| PHP | `C:\DEV26\Xampp\php` |
| Symfony CLI | `C:\Utilisateurs\cdwfsec03\tools` |
| Composer | Installé automatiquement dans le PATH |

### Problèmes fréquents et solutions

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `php` non reconnu | PATH mal configuré | Rouvrir le terminal après modification du PATH |
| `composer` non reconnu | Terminal non redémarré | Fermer et rouvrir PowerShell |
| `symfony` non reconnu | Fichier `symfony.exe` manquant | Vérifier que le dossier contient bien `symfony.exe` |
| Mauvaise version PHP | Mauvais chemin | Vérifier que `C:\DEV26\Xampp\php\php.exe` existe |

### Créer et lancer le projet de test

```powershell
# Créer un projet Symfony 7.4
symfony new skillhub-tickets --version="7.4.*" --webapp

# Aller dans le dossier
cd skillhub-tickets

# Lancer le serveur
symfony serve -d

# Ouvrir dans le navigateur : http://localhost:8000
```

---

## 4. Compétences évaluées C7 à C13

### C7 - Configurer et personnaliser l'environnement de développement

**Ce qu'on évalue :**
- Tous les composants sont installés et configurés (IDE, terminal, débogage)
- Les commandes utilisées sont adaptées à l'environnement de production
- L'IDE est personnalisé (plugins, thèmes, raccourcis)

**Comment l'obtenir :**
- Utiliser VS Code avec les extensions PHP/Symfony
- Configurer le débogage Xdebug
- Utiliser le terminal intégré avec les bonnes commandes

**Extensions VS Code recommandées :**
- PHP Intelephense (autocomplétion PHP)
- Symfony for VSCode
- GitLens (visualisation Git)
- Thunder Client (tester les API)

### C8 - Élaborer et implémenter des solutions Back-end

**Ce qu'on évalue :**
- Qualité de la conception POO (encapsulation, héritage, polymorphisme)
- Utilisation de l'architecture MVC (modèles, vues, contrôleurs séparés)
- Clarté du code (indentation, commentaires, nommage des variables)

**Comment l'obtenir :**
- Entités bien conçues avec getters/setters
- Contrôleurs minces qui délèguent aux services
- Services contenant la logique métier
- Nommage clair et cohérent (en français si possible)

### C9 - Optimiser et sécuriser les serveurs web

**Ce qu'on évalue :**
- Paramètres serveur ajustés (mémoire, processeur)
- Certificats SSL et configuration SSH fonctionnels

**Comment l'obtenir :**
- Configuration Nginx/Apache correcte
- Utilisation de HTTPS en production
- Fichiers `.env` pour les secrets (jamais en dur dans le code)

### C10 - Élaborer et administrer des bases de données relationnelles

**Ce qu'on évalue :**
- Schéma BDD cohérent avec les besoins fonctionnels
- Application des principes de normalisation (pas de redondance)
- Tests de performance et sécurité des accès

**Comment l'obtenir :**
- Entités Doctrine bien modélisées
- Relations correctement définies (OneToMany, ManyToMany...)
- Migrations versionnées et propres
- Requêtes optimisées dans les Repository

### C11 - Concevoir et gérer l'administration des BDD NoSQL

**Ce qu'on évalue :**
- Solution NoSQL adaptée au besoin (MongoDB pour les logs, Redis pour le cache...)
- Optimisation : rapidité de traitement, réplication, partitionnement

**Comment l'obtenir :**
- Justifier le choix de MongoDB (données non structurées, logs, sessions)
- Implémenter un Document Doctrine ODM
- Expliquer quand utiliser NoSQL vs SQL

### C12 - Arbitrer et décider du choix entre les BDD relationnelles

**Ce qu'on évalue :**
- L'arbitrage prend en compte performance, coûts et évolutivité
- Les hypothèses pour chaque critère sont détaillées
- Les caractéristiques des BDD sont comparées

**Comment l'obtenir :**
- Tableau comparatif SQL vs NoSQL argumenté
- Justification du choix pour chaque cas d'usage
- Référence aux besoins concrets du projet SkillHub

### C13 - Mettre en oeuvre des stratégies de sauvegarde et de récupération

**Ce qu'on évalue :**
- Plan de sauvegarde fiable et complet
- Alignement avec les politiques de sécurité de l'entreprise

**Comment l'obtenir :**
- Documenter une stratégie de backup (mysqldump, snapshots Docker...)
- Décrire la procédure de restauration
- Mentionner la fréquence et les supports de sauvegarde

---

## 5. Stratégie pour réussir l'épreuve

### Ordre recommandé pendant les 4 heures

```
0h00 - 0h15 : Lire le sujet, identifier les entités et relations
0h15 - 1h00 : Créer le projet, les entités, les migrations (fondations)
1h00 - 1h45 : Implémenter le CRUD et les services
1h45 - 2h30 : Exposer l'API REST avec les endpoints
2h30 - 3h00 : Ajouter la documentation Swagger et les tests
3h00 - 3h30 : Intégrer un élément NoSQL (MongoDB) et justifier le choix
3h30 - 4h00 : Vérification globale, nettoyage du code, README
```

### Les priorités absolues

1. **L'application doit fonctionner** - Une application qui tourne avec du code basique vaut plus qu'une architecture parfaite qui plante
2. **Le schéma BDD doit être cohérent** - Les entités et relations doivent avoir du sens métier
3. **Le CRUD doit être complet** - Create, Read, Update, Delete fonctionnels
4. **L'API doit répondre correctement** - Bons codes HTTP, JSON propre

### Ce qu'il ne faut PAS faire

- Passer 2h sur une seule fonctionnalité et ne rien finir
- Mettre des secrets en dur dans le code (mots de passe, clés API)
- Ignorer les relations entre entités (le schéma BDD compte beaucoup)
- Laisser la logique métier dans les contrôleurs
- Oublier de committer régulièrement sur Git

### Checklist avant de rendre

```
[ ] Le projet Symfony démarre sans erreur
[ ] Les entités sont créées avec les bonnes propriétés
[ ] Les migrations sont appliquées (BDD à jour)
[ ] Le CRUD fonctionne (liste, voir, créer, modifier, supprimer)
[ ] L'API REST répond en JSON avec les bons codes HTTP
[ ] La documentation Swagger est accessible
[ ] Au moins un élément NoSQL est intégré ou justifié
[ ] Les commits Git sont propres et réguliers
[ ] Pas de secrets dans le code (utiliser .env)
[ ] Le code est lisible et bien structuré
```

### Phrases clés à retenir pour justifier tes choix

**Pourquoi Symfony 7.4 ?**
> "Symfony 7.4 est la version LTS actuelle. Elle garantit le support jusqu'en 2027 et impose une architecture MVC structurée qui facilite la maintenance."

**Pourquoi MySQL pour le SQL ?**
> "MySQL est adapté aux données structurées avec des relations claires entre entités. Il garantit l'intégrité référentielle via les clés étrangères."

**Pourquoi MongoDB pour le NoSQL ?**
> "MongoDB est pertinent pour stocker les journaux d'activité et les données non structurées. Son schéma flexible permet d'évoluer sans migration."

**Pourquoi séparer Service et Contrôleur ?**
> "Le contrôleur gère uniquement les requêtes/réponses HTTP. La logique métier dans le Service est réutilisable, testable et indépendante du protocole HTTP."
