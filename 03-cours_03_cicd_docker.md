# 🚀 Cours 03 – CI/CD, Docker et Qualité de code
## Symfony 7.4 LTS · PHP-CS-Fixer · PHPStan · Psalm · Docker · GitLab CI

> **Symfony 7.4 LTS** = Dernière version Long Term Support (novembre 2025).
> Nécessite **PHP 8.2 minimum**. C'est la version de référence pour ce cours.
>
> Ce cours couvre l'étape 3 du projet SkillHub Tickets :
> passer de "ça marche sur ma machine" à "on peut travailler proprement avec".

---

## 📋 Table des matières

1. [Qu'est-ce que la CI/CD ?](#1-quest-ce-que-la-cicd)
2. [Qualité de code PHP : les outils essentiels](#2-qualité-de-code-php)
3. [PHP-CS-Fixer — Style de code](#3-php-cs-fixer--style-de-code)
4. [PHPCS — PHP CodeSniffer](#4-phpcs--php-codesniffer)
5. [PHPStan — Analyse statique](#5-phpstan--analyse-statique)
6. [Psalm — Alternative à PHPStan](#6-psalm--alternative-à-phpstan)
7. [Docker — Concepts et vocabulaire](#7-docker--concepts-et-vocabulaire)
8. [Le Dockerfile — ligne par ligne](#8-le-dockerfile--ligne-par-ligne)
9. [docker-compose.yml — ligne par ligne](#9-docker-composeyml--ligne-par-ligne)
10. [Commandes Docker essentielles](#10-commandes-docker-essentielles)
11. [GitLab CI/CD — Concepts](#11-gitlab-cicd--concepts)
12. [.gitlab-ci.yml — ligne par ligne](#12-gitlab-ciyml--ligne-par-ligne)
13. [Variables GitLab et données sensibles](#13-variables-gitlab-et-données-sensibles)
14. [Déploiement SSH vers Ubuntu](#14-déploiement-ssh-vers-ubuntu)
15. [Pipeline complète : vue d'ensemble](#15-pipeline-complète--vue-densemble)

---

## 1. Qu'est-ce que la CI/CD ?

### Définitions

**CI — Intégration Continue (Continuous Integration)**

À chaque fois qu'un développeur pousse du code (`git push`), une série de vérifications automatiques se déclenche :
- Vérification du style de code
- Analyse statique (détection d'erreurs sans exécuter le code)
- Exécution de tous les tests

**But** : Détecter les problèmes le plus tôt possible, avant qu'ils arrivent en production.

**CD — Livraison/Déploiement Continu (Continuous Delivery/Deployment)**

Après que la CI réussit, le code est automatiquement déployé sur un serveur (staging, production).

**Continuous Delivery** = Le déploiement est prêt à être déclenché (parfois manuellement).
**Continuous Deployment** = Le déploiement se fait automatiquement sans intervention humaine.

### Sans CI/CD vs Avec CI/CD

```
❌ Sans CI/CD (situation classique) :
1. Développeur code une fonctionnalité
2. Il pousse sur GitLab
3. Quelqu'un (ou personne) relit le code
4. On déploie manuellement en copiant des fichiers (FTP, SCP)
5. "Ça marchait chez moi..." → Bug en production à 17h un vendredi

✅ Avec CI/CD :
1. Développeur code une fonctionnalité
2. Il pousse sur GitLab → pipeline se déclenche automatiquement
3. PHP-CS-Fixer vérifie le style → erreur si code mal formaté
4. PHPStan analyse le code → erreur si types incorrects
5. PHPUnit exécute les tests → erreur si un test échoue
6. SI TOUT EST VERT → déploiement automatique sur le serveur
7. Zéro intervention manuelle, zéro oubli
```

### Flux global du projet

```
Développeur
    │
    │  git push origin main
    ▼
GitLab
    │
    │  Déclenche automatiquement la pipeline
    ▼
┌────────────────────────────────────────────────────────┐
│  PIPELINE GITLAB CI                                    │
│                                                        │
│  Stage 1: install     → composer install               │
│  Stage 2: quality     → php-cs-fixer, phpstan, psalm   │
│  Stage 3: test        → phpunit                        │
│  Stage 4: deploy      → ssh → git pull → docker up     │
└────────────────────────────────────────────────────────┘
    │
    │  Si tout est vert ✅
    ▼
Serveur Ubuntu
    │
    └── Application mise à jour et redémarrée via Docker
```

---

## 2. Qualité de code PHP

### Pourquoi des outils de qualité ?

| Problème | Sans outil | Avec outil |
|----------|-----------|------------|
| Style incohérent (espaces, accolades) | Révision manuelle laborieuse | PHP-CS-Fixer corrige automatiquement |
| Type PHP incorrect (`string` reçoit un `int`) | Bug découvert en prod | PHPStan détecte sans exécuter |
| Variable utilisée sans être initialisée | Bug aléatoire | PHPStan/Psalm alertent |
| Méthode inexistante appelée | Exception en prod | PHPStan l'attrape à l'avance |
| Code dupliqué | Maintenance difficile | PHPStan + règles custom |

### Vue d'ensemble des outils

```
Outil          |  Rôle                           | Se lance avec
───────────────────────────────────────────────────────────────────
PHP-CS-Fixer   | Style du code (formatage)       | vendor/bin/php-cs-fixer fix
PHPCS          | Standard de codage (PSR-12)     | vendor/bin/phpcs
PHPStan        | Analyse statique (types, erreurs)| vendor/bin/phpstan analyse
Psalm          | Analyse statique (alternative)  | vendor/bin/psalm
PHPUnit        | Tests unitaires et fonctionnels | php bin/phpunit
```

### Installation globale

```bash
# Symfony 7.4 nécessite PHP 8.2+
# Vérifier la version PHP
php -v  # PHP 8.2.x ou supérieur requis

# Créer le projet Symfony 7.4
symfony new skillhub-tickets --version="7.4.*" --webapp
cd skillhub-tickets

# Installer tous les outils de qualité en dépendances de développement
composer require --dev \
    friendsofphp/php-cs-fixer \
    squizlabs/php_codesniffer \
    phpstan/phpstan \
    phpstan/phpstan-symfony \
    phpstan/phpstan-doctrine \
    phpstan/extension-installer \
    vimeo/psalm \
    psalm/plugin-symfony \
    psalm/plugin-doctrine

# Vérifier que les binaires sont disponibles
./vendor/bin/php-cs-fixer --version
./vendor/bin/phpcs --version
./vendor/bin/phpstan --version
./vendor/bin/psalm --version
```

---

## 3. PHP-CS-Fixer — Style de code

### Qu'est-ce que PHP-CS-Fixer ?

PHP-CS-Fixer est un outil qui **vérifie et corrige automatiquement** le style de ton code PHP selon des règles prédéfinies (PSR-1, PSR-2, PSR-12, @Symfony, etc.).

**Deux modes** :
- `fix` : corrige automatiquement les problèmes
- `fix --dry-run` : affiche les problèmes sans les corriger (utile pour la CI)

### Fichier de configuration `.php-cs-fixer.php`

Ce fichier doit être placé **à la racine** du projet.

```php
<?php

declare(strict_types=1);

// .php-cs-fixer.php — configuration du style de code

use PhpCsFixer\Config;
use PhpCsFixer\Finder;
use PhpCsFixer\Runner\Parallel\ParallelConfigFactory;

/**
 * Finder : définit les fichiers et dossiers à analyser.
 */
$finder = Finder::create()
    ->in([
        __DIR__ . '/src',    // ton code source
        __DIR__ . '/tests',  // tes tests
    ])
    ->exclude([
        'var',               // dossier de cache Symfony — ne pas modifier
        'vendor',            // dépendances — ne pas modifier
        'node_modules',
    ])
    ->notPath('Migrations') // exclure les migrations auto-générées
    ->name('*.php')          // uniquement les fichiers PHP
    ->ignoreDotFiles(true)
    ->ignoreVCS(true);       // ignorer les dossiers Git

/**
 * Config : définit les règles de style.
 */
return (new Config())
    ->setParallelConfig(ParallelConfigFactory::detect()) // exécution parallèle (plus rapide)
    ->setRiskyAllowed(true) // autorise les règles qui peuvent changer le comportement du code
    ->setRules([
        // ─── Standards de base ──────────────────────────────────────────────
        '@PSR12'     => true,    // Standard PSR-12 (indentation, accolades, etc.)
        '@Symfony'   => true,    // Règles supplémentaires propres à Symfony

        // ─── PHP 8.x modern style ───────────────────────────────────────────
        'declare_strict_types'      => true,    // Ajoute declare(strict_types=1) en tête
        'use_arrow_functions'       => true,    // fn($x) => $x * 2 plutôt que function($x) { return $x * 2; }
        'nullable_type_declaration' => ['syntax' => 'union'], // int|null plutôt que ?int

        // ─── Tableaux ────────────────────────────────────────────────────────
        'array_syntax'              => ['syntax' => 'short'],  // [] au lieu de array()
        'trailing_comma_in_multiline' => ['elements' => ['arrays', 'arguments', 'parameters']],

        // ─── Imports ─────────────────────────────────────────────────────────
        'ordered_imports'      => ['sort_algorithm' => 'alpha'],  // use triés alphabétiquement
        'no_unused_imports'    => true,                            // supprime les use inutilisés
        'global_namespace_import' => [
            'import_classes'   => true,
            'import_functions' => false,
        ],

        // ─── Commentaires ────────────────────────────────────────────────────
        'no_empty_comment'           => true,   // supprime les commentaires vides /* */
        'single_line_comment_spacing'=> true,   // // commentaire (avec espace après //)

        // ─── Opérateurs ──────────────────────────────────────────────────────
        'binary_operator_spaces' => [
            'default' => 'single_space',        // $a = $b + $c (espaces autour des opérateurs)
        ],
        'concat_space'           => ['spacing' => 'one'],  // 'Hello' . ' World' (avec espaces)

        // ─── Fonctions et classes ─────────────────────────────────────────────
        'void_return'                 => true,   // function foo(): void
        'return_type_declaration'     => true,   // function foo(): string
        'method_argument_space'       => true,   // foo($a, $b) → un espace après la virgule
        'class_attributes_separation' => [
            'elements' => ['method' => 'one', 'property' => 'one'],
        ],

        // ─── Divers ───────────────────────────────────────────────────────────
        'no_superfluous_phpdoc_tags' => ['remove_inheritdoc' => true],
        'phpdoc_order'               => true,    // ordre des tags PHPDoc (@param avant @return)
        'strict_comparison'          => true,    // === au lieu de == (risqué, mais meilleure pratique)
    ])
    ->setCacheFile(__DIR__ . '/var/.php-cs-fixer.cache') // cache pour accélérer
    ->setFinder($finder);
```

### Utilisation de PHP-CS-Fixer

```bash
# ─── Vérifier le style sans modifier les fichiers ─────────────────────────
# (c'est ce qu'on utilise dans la CI)
./vendor/bin/php-cs-fixer fix --dry-run --diff --verbose

# ─── Corriger automatiquement tous les problèmes ──────────────────────────
# (utiliser pendant le développement)
./vendor/bin/php-cs-fixer fix

# ─── Ne vérifier qu'un seul fichier ───────────────────────────────────────
./vendor/bin/php-cs-fixer fix src/Entity/Ticket.php --dry-run

# ─── Output au format JSON (pour intégration dans d'autres outils) ────────
./vendor/bin/php-cs-fixer fix --dry-run --format=json

# ─── Lister les règles disponibles ────────────────────────────────────────
./vendor/bin/php-cs-fixer describe @Symfony
```

### Intégrer PHP-CS-Fixer dans Composer

```json
// composer.json — ajouter dans "scripts"
{
    "scripts": {
        "cs-check": "php-cs-fixer fix --dry-run --diff --verbose",
        "cs-fix":   "php-cs-fixer fix",
        "quality":  ["@cs-check", "@phpstan", "@psalm"],
        "test":     "php bin/phpunit"
    }
}
```

```bash
# Ensuite, lancer simplement :
composer cs-fix     # corrige le style
composer cs-check   # vérifie (pour la CI)
composer quality    # tous les outils de qualité
```

---

## 4. PHPCS — PHP CodeSniffer

### Qu'est-ce que PHPCS ?

PHPCS (PHP_CodeSniffer) est un outil qui vérifie que le code respecte un **standard de codage** (PSR-1, PSR-2, PSR-12, etc.). Il signale les violations mais ne les corrige pas automatiquement (son outil compagnon `phpcbf` corrige).

**Différence avec PHP-CS-Fixer** :
- PHP-CS-Fixer = corrige le formatage (espaces, accolades, ordre des imports)
- PHPCS = vérifie des standards de codage + peut détecter des problèmes logiques

### Fichier de configuration `phpcs.xml`

```xml
<?xml version="1.0"?>
<!-- phpcs.xml — configuration PHPCS, placé à la racine du projet -->
<ruleset name="SkillHub">
    <description>Standard de codage SkillHub Tickets</description>

    <!-- Fichiers et dossiers à analyser -->
    <file>src</file>
    <file>tests</file>

    <!-- Exclure certains dossiers -->
    <exclude-pattern>*/var/*</exclude-pattern>
    <exclude-pattern>*/vendor/*</exclude-pattern>
    <exclude-pattern>*/migrations/*</exclude-pattern>

    <!-- Analyser uniquement les fichiers PHP -->
    <arg name="extensions" value="php"/>

    <!-- Afficher les couleurs et la progression -->
    <arg name="colors"/>
    <arg value="p"/>

    <!-- Utiliser le standard PSR-12 -->
    <rule ref="PSR12">
        <!-- Exceptions autorisées -->
        <exclude name="PSR12.Properties.ConstantVisibility"/> <!-- Symfony utilise des constantes sans visibility -->
    </rule>

    <!-- Règles supplémentaires -->
    <rule ref="Generic.Arrays.DisallowLongArraySyntax"/>  <!-- Interdire array() au profit de [] -->
    <rule ref="Generic.PHP.DisallowShortOpenTag"/>         <!-- Interdire <? au profit de <?php -->
    <rule ref="Squiz.PHP.CommentedOutCode"/>               <!-- Interdire le code commenté -->

    <!-- Longueur maximale d'une ligne : 120 caractères -->
    <rule ref="Generic.Files.LineLength">
        <properties>
            <property name="lineLimit" value="120"/>
            <property name="absoluteLineLimit" value="0"/>
        </properties>
    </rule>
</ruleset>
```

### Utilisation de PHPCS

```bash
# ─── Vérifier le code ─────────────────────────────────────────────────────
./vendor/bin/phpcs

# ─── Avec plus de détails ─────────────────────────────────────────────────
./vendor/bin/phpcs --report=full

# ─── Sortie pour la CI (format checkstyle) ────────────────────────────────
./vendor/bin/phpcs --report=checkstyle --report-file=phpcs-report.xml

# ─── Corriger automatiquement ce qui peut l'être ─────────────────────────
./vendor/bin/phpcbf

# ─── Voir les règles disponibles ──────────────────────────────────────────
./vendor/bin/phpcs -i
```

---

## 5. PHPStan — Analyse statique

### Qu'est-ce que PHPStan ?

PHPStan est un outil d'**analyse statique** : il analyse ton code PHP sans l'exécuter et détecte des erreurs potentielles.

**Ce que PHPStan détecte** :
- Appel d'une méthode inexistante
- Type incorrect passé à une fonction
- Variable non initialisée
- Valeur potentiellement `null` non vérifiée
- Logique impossible (toujours vrai/faux)

**Niveaux PHPStan** (de 0 à 10) :
- Niveau 0 = vérifications basiques
- Niveau 6 = recommandé pour la plupart des projets
- Niveau 10 = vérifications très strictes (difficile à satisfaire)

### Fichier de configuration `phpstan.neon`

```neon
# phpstan.neon — configuration PHPStan, à la racine du projet

includes:
    # Extensions pour Symfony et Doctrine (installées avec composer)
    - vendor/phpstan/extension-installer/loader.php
    - vendor/phpstan/phpstan-symfony/extension.neon
    - vendor/phpstan/phpstan-doctrine/extension.neon

parameters:

    # Niveau d'analyse : 6 est un bon équilibre rigueur/praticité
    # Augmenter progressivement (0 → 3 → 6 → max)
    level: 6

    # Dossiers à analyser
    paths:
        - src
        - tests

    # Dossiers à ignorer
    excludePaths:
        - src/Kernel.php  # Fichier généré par Symfony

    # Indiquer où se trouve le fichier XML du container Symfony
    # (nécessaire pour que PHPStan comprenne les services injectés)
    symfony:
        containerXmlPath: var/cache/dev/App_KernelDevDebugContainer.xml
        # Pour les tests :
        # containerXmlPath: var/cache/test/App_KernelTestDebugContainer.xml

    # Ignorer des erreurs spécifiques (utiliser avec parcimonie !)
    ignoreErrors:
        # Exemple : ignorer les erreurs sur les entités Doctrine auto-générées
        - message: '#Property .+ is never read, only written#'
          path: src/Entity/*
          count: 5  # Ignorer seulement 5 occurrences de cette erreur

    # Activer les vérifications de type strict (recommandé avec PHP 8.x)
    checkMissingIterableValueType: false  # évite beaucoup de faux positifs avec Doctrine

    # Version PHP cible (doit correspondre à ce qu'on utilise)
    phpVersion: 80300  # PHP 8.3 (pour Symfony 7.4)

    # Paramètres pour Doctrine (PHPStan comprend alors le QueryBuilder, etc.)
    doctrine:
        objectManagerLoader: tests/object-manager.php
```

```php
<?php
// tests/object-manager.php — aide PHPStan à comprendre Doctrine

use App\Kernel;

require_once __DIR__ . '/../vendor/autoload.php';

$kernel = new Kernel('dev', true);
$kernel->boot();

return $kernel->getContainer()->get('doctrine')->getManager();
```

### Utilisation de PHPStan

```bash
# ─── Analyser le code (niveau défini dans phpstan.neon) ───────────────────
./vendor/bin/phpstan analyse

# ─── Analyser avec un niveau spécifique ───────────────────────────────────
./vendor/bin/phpstan analyse --level=6

# ─── Analyser un seul fichier ─────────────────────────────────────────────
./vendor/bin/phpstan analyse src/Entity/Ticket.php

# ─── Format JSON (pour la CI) ─────────────────────────────────────────────
./vendor/bin/phpstan analyse --error-format=json > phpstan-report.json

# ─── Générer un fichier de baseline (ignorer les erreurs existantes) ──────
# Utile quand on intègre PHPStan sur un projet existant
./vendor/bin/phpstan analyse --generate-baseline phpstan-baseline.neon

# ─── Vider le cache PHPStan ───────────────────────────────────────────────
./vendor/bin/phpstan clear-result-cache
```

### Exemples d'erreurs que PHPStan détecte

```php
// ❌ PHPStan détecte : appel d'une méthode inexistante
$ticket->getTitreFauxNom(); // ERROR : Call to undefined method Ticket::getTitreFauxNom()

// ❌ PHPStan détecte : null potentiel non géré
$ticket = $this->ticketDepot->find(5); // Retourne Ticket|null
echo $ticket->getTitre(); // ERROR : Calling method getTitre() on possible null

// ✅ Correct : vérifier le null d'abord
$ticket = $this->ticketDepot->find(5);
if ($ticket === null) {
    throw new \RuntimeException('Ticket introuvable');
}
echo $ticket->getTitre(); // OK : PHPStan sait que $ticket est Ticket ici

// ❌ PHPStan détecte : type incorrect
public function changerStatut(string $statut): void {}
$ticket->changerStatut(42); // ERROR : Argument #1 expects string, int given

// ❌ PHPStan détecte : variable jamais définie
function exemple(): string {
    if (rand() > 0.5) {
        $resultat = 'ok';
    }
    return $resultat; // ERROR : Variable $resultat might not be defined
}
```

---

## 6. Psalm — Alternative à PHPStan

### Qu'est-ce que Psalm ?

Psalm est un autre outil d'analyse statique, développé par Vimeo. Il est souvent utilisé **en complément** de PHPStan car ils ne détectent pas exactement les mêmes problèmes.

**PHPStan vs Psalm** :
- PHPStan : meilleure intégration Symfony/Doctrine, plus simple à configurer
- Psalm : analyse plus approfondie des flux de données, meilleure détection des tainted data (sécurité)

### Fichier de configuration `psalm.xml`

```xml
<?xml version="1.0"?>
<!-- psalm.xml — configuration Psalm, à la racine du projet -->
<psalm
    version="6"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns="https://getpsalm.org/schema/config"
    xsi:schemaLocation="https://getpsalm.org/schema/config vendor/vimeo/psalm/config.xsd"
    errorLevel="4"
    phpVersion="8.3"
    resolveFromConfigFile="true"
    findUnusedVariablesAndParams="true"
    findUnusedCode="true"
>
    <!-- Dossiers à analyser -->
    <projectFiles>
        <directory name="src"/>
        <directory name="tests"/>
        <ignoreFiles>
            <directory name="vendor"/>
            <directory name="var"/>
            <directory name="migrations"/>
        </ignoreFiles>
    </projectFiles>

    <!-- Plugins pour Symfony et Doctrine -->
    <plugins>
        <pluginClass class="Psalm\SymfonyPsalmPlugin\Plugin"/>
        <pluginClass class="Psalm\DoctrinePlugin\Plugin"/>
    </plugins>

    <!-- Ignorer certaines erreurs sur des patterns spécifiques -->
    <issueHandlers>
        <!-- Les entités Doctrine ont des propriétés non initialisées dans le constructeur -->
        <UninitializedProperty>
            <errorLevel type="suppress">
                <directory name="src/Entity"/>
            </errorLevel>
        </UninitializedProperty>

        <!-- Ignorer les MissingReturnType dans les contrôleurs générés -->
        <MissingReturnType>
            <errorLevel type="info">
                <directory name="src/Controller"/>
            </errorLevel>
        </MissingReturnType>
    </issueHandlers>
</psalm>
```

### Utilisation de Psalm

```bash
# ─── Initialiser Psalm (première fois) ────────────────────────────────────
./vendor/bin/psalm --init src 4

# ─── Analyser le code ─────────────────────────────────────────────────────
./vendor/bin/psalm

# ─── Mode verbose ─────────────────────────────────────────────────────────
./vendor/bin/psalm --show-info=true

# ─── Format pour la CI ────────────────────────────────────────────────────
./vendor/bin/psalm --output-format=github  # Format GitLab/GitHub annotations

# ─── Générer une baseline (ignorer les erreurs existantes) ────────────────
./vendor/bin/psalm --set-baseline=psalm-baseline.xml

# ─── Vider le cache ───────────────────────────────────────────────────────
./vendor/bin/psalm --clear-cache
```

### PHPStan + Psalm : utilisation combinée

```
Utiliser PHPStan ET Psalm dans la CI est une bonne pratique :
PHPStan est plus rapide → le lancer en premier
Psalm est plus exhaustif → le lancer en second

Si les deux passent → haute confiance dans la qualité du code
```

---

## 7. Docker — Concepts et vocabulaire

### Qu'est-ce que Docker ?

Docker est un outil qui permet de créer des **conteneurs** : des environnements isolés et reproductibles qui contiennent tout ce dont l'application a besoin pour fonctionner.

**Problème résolu** : "Ça marche sur ma machine mais pas sur le serveur"
**Solution** : L'application tourne dans le même environnement partout (dev, CI, prod).

### Vocabulaire Docker

| Terme | Définition |
|-------|------------|
| **Image** | "Recette" qui décrit l'environnement. Construite depuis un `Dockerfile`. Immuable. |
| **Conteneur** | Instance en cours d'exécution d'une image. Comme un processus isolé. |
| **Dockerfile** | Fichier texte avec les instructions pour construire une image. |
| **docker-compose.yml** | Fichier qui orchestre plusieurs conteneurs (app + BDD + etc.) |
| **Volume** | Espace de stockage persistant monté dans un conteneur. |
| **Réseau (Network)** | Permet aux conteneurs de communiquer entre eux. |
| **Port** | `8080:80` = port 8080 sur l'hôte → port 80 dans le conteneur |
| **Registry** | Entrepôt d'images (Docker Hub, GitLab Registry) |
| **Build** | Construire une image depuis un Dockerfile |
| **Pull** | Télécharger une image depuis un registry |
| **Push** | Envoyer une image vers un registry |

### Comparaison Machine Virtuelle vs Conteneur

```
Machine Virtuelle (VM)          Conteneur Docker
────────────────────────        ────────────────────────
OS Hôte                         OS Hôte
Hypervisor (VMware, VBox)       Docker Engine
VM 1 | VM 2 | VM 3              Conteneur 1 | 2 | 3
OS Invité complet (2Go)         Partage le kernel hôte (quelques Mo)
Application                     Application
─────────────────               ─────────────────
⏱ Démarrage : minutes          ⏱ Démarrage : secondes
💾 Taille : Go                  💾 Taille : Mo
```

---

## 8. Le Dockerfile — ligne par ligne

### Qu'est-ce qu'un Dockerfile ?

Un Dockerfile est un fichier texte qui contient une suite d'instructions pour construire une image Docker. Chaque instruction crée une couche (layer) dans l'image.

### Dockerfile pour Symfony 7.4 / PHP 8.3

```dockerfile
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# Dockerfile — Application Symfony 7.4 / PHP 8.3 FPM
# Placé à la racine du projet
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# ─── Étape 1 : Image de base ──────────────────────────────────────────────
# FROM : point de départ de l'image
# php:8.3-fpm = image officielle PHP 8.3 avec PHP-FPM (FastCGI Process Manager)
# PHP-FPM est le serveur qui exécute PHP, Nginx lui envoie les requêtes PHP
# -alpine = version légère basée sur Alpine Linux (moins de 20Mo vs ~150Mo pour debian)
FROM php:8.3-fpm-alpine

# ─── Étape 2 : Métadonnées de l'image ────────────────────────────────────
# LABEL : informations sur l'image (optionnel mais bonne pratique)
LABEL maintainer="equipe-dev@skillhub.fr"
LABEL version="1.0"
LABEL description="Symfony 7.4 application — SkillHub Tickets"

# ─── Étape 3 : Variables de configuration ────────────────────────────────
# ARG : variable disponible PENDANT la construction de l'image seulement
# (pas accessible dans le conteneur en cours d'exécution)
ARG APP_ENV=prod
ARG APP_DEBUG=0

# ENV : variable d'environnement disponible DANS le conteneur en cours d'exécution
# et aussi pendant le build (contrairement à ARG qui n'est que pour le build)
ENV APP_ENV=${APP_ENV}
ENV APP_DEBUG=${APP_DEBUG}

# Répertoire de travail par défaut dans le conteneur
# Tous les chemins relatifs des instructions suivantes seront relatifs à ce dossier
ENV APP_HOME=/var/www/html

# ─── Étape 4 : Installer les dépendances système ──────────────────────────
# RUN : exécute une commande PENDANT la construction de l'image
# Bonne pratique : tout en une seule commande RUN pour minimiser les couches
# Alpine Linux utilise apk (au lieu de apt-get pour Debian/Ubuntu)
RUN apk update && apk add --no-cache \
    # git : nécessaire pour composer (certains packages Git)
    git \
    # curl : pour les téléchargements
    curl \
    # unzip : pour décompresser les packages Composer
    unzip \
    # icu-dev : pour l'extension PHP intl (internationalisation)
    icu-dev \
    # libpng-dev, libjpeg-turbo-dev : pour l'extension PHP gd (images)
    libpng-dev \
    libjpeg-turbo-dev \
    # freetype-dev : polices pour gd
    freetype-dev \
    # oniguruma-dev : pour l'extension PHP mbstring (encodage multi-octets)
    oniguruma-dev \
    # libxml2-dev : pour les extensions PHP xml, soap
    libxml2-dev \
    # mysql-client : pour se connecter à MySQL depuis le conteneur
    mysql-client \
    # bash : shell amélioré (alpine n'a que sh par défaut)
    bash \
    # shadow : pour useradd/usermod
    shadow

# ─── Étape 5 : Installer et configurer les extensions PHP ─────────────────
# docker-php-ext-configure : configure une extension avant de l'installer
RUN docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg

# docker-php-ext-install : compile et installe les extensions PHP
RUN docker-php-ext-install -j$(nproc) \
    # pdo_mysql : connexion MySQL (nécessaire pour Doctrine avec MySQL)
    pdo_mysql \
    # intl : internationalisation (recommandé par Symfony)
    intl \
    # mbstring : gestion des chaînes multi-octets (UTF-8)
    mbstring \
    # exif : lecture des métadonnées des images
    exif \
    # pcntl : contrôle des processus (nécessaire pour certaines commandes Symfony)
    pcntl \
    # gd : manipulation d'images
    gd \
    # opcache : cache du bytecode PHP → accélère drastiquement les performances
    opcache

# ─── Étape 6 : Installer l'extension Redis (cache) ────────────────────────
# Certaines extensions ne sont pas dans docker-php-ext-install → PECL
RUN apk add --no-cache $PHPIZE_DEPS \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && apk del $PHPIZE_DEPS

# ─── Étape 7 : Configuration PHP ─────────────────────────────────────────
# COPY : copie des fichiers de ta machine hôte vers l'image
# On copie les fichiers de configuration PHP personnalisés
COPY docker/php/php.ini /usr/local/etc/php/php.ini
COPY docker/php/opcache.ini /usr/local/etc/php/conf.d/opcache.ini

# ─── Étape 8 : Installer Composer ─────────────────────────────────────────
# --from=composer:2 = copier le binaire depuis l'image officielle Composer
# C'est plus propre qu'un RUN curl | php
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# ─── Étape 9 : Créer un utilisateur non-root ──────────────────────────────
# Bonne pratique de sécurité : ne pas tourner en tant que root
RUN addgroup -g 1000 symfony && \
    adduser -u 1000 -G symfony -h /home/symfony -s /bin/bash -D symfony

# ─── Étape 10 : Définir le répertoire de travail ─────────────────────────
# WORKDIR : définit le répertoire courant pour les instructions suivantes
# et pour les commandes exécutées dans le conteneur
WORKDIR ${APP_HOME}

# ─── Étape 11 : Copier les fichiers de dépendances en premier ─────────────
# Bonne pratique : copier composer.json/lock AVANT le reste du code
# → Si composer.json ne change pas, Docker réutilise le cache de cette couche
# → Évite de re-télécharger les dépendances à chaque changement de code
COPY composer.json composer.lock symfony.lock ./

# ─── Étape 12 : Installer les dépendances PHP ────────────────────────────
RUN composer install \
    # Ne pas exécuter les scripts Symfony au build (pas de BDD disponible)
    --no-scripts \
    # En production : pas de dépendances de développement
    --no-dev \
    # Optimiser l'autoloader pour la production (génère une classmap)
    --optimize-autoloader \
    # Pas d'affichage interactif (mode CI/CD)
    --no-interaction \
    # Préférer les sources stables
    --prefer-dist

# ─── Étape 13 : Copier le reste du code source ────────────────────────────
# On copie APRÈS composer install pour profiter du cache Docker
COPY . .

# ─── Étape 14 : Ajuster les permissions ──────────────────────────────────
# Symfony a besoin d'écrire dans var/ (cache, logs)
RUN chown -R symfony:symfony ${APP_HOME} \
    && chmod -R 755 ${APP_HOME}/var

# ─── Étape 15 : Utilisateur par défaut ────────────────────────────────────
# USER : toutes les instructions suivantes et le processus principal
# tourneront avec cet utilisateur
USER symfony

# ─── Étape 16 : Port exposé ───────────────────────────────────────────────
# EXPOSE : déclare que le conteneur écoute sur ce port
# (informatif, ne publie pas le port sur l'hôte — c'est docker-compose qui le fait)
# PHP-FPM écoute sur le port 9000 par défaut
EXPOSE 9000

# ─── Étape 17 : Commande par défaut ──────────────────────────────────────
# CMD : commande exécutée quand le conteneur démarre
# Différence FROM ENTRYPOINT :
# CMD peut être surchargé au lancement (docker run image autre_commande)
# ENTRYPOINT ne peut pas être surchargé facilement
CMD ["php-fpm"]
```

### Fichiers de configuration PHP personnalisés

```ini
; docker/php/php.ini — configuration PHP pour le conteneur

; ─── Performances ──────────────────────────────────────────────────────────
memory_limit = 256M           ; Limite mémoire PHP par processus
max_execution_time = 60       ; Temps max d'exécution d'un script (secondes)
max_input_vars = 3000         ; Nombre max de variables dans une requête

; ─── Uploads ───────────────────────────────────────────────────────────────
upload_max_filesize = 20M     ; Taille max d'un fichier uploadé
post_max_size = 25M           ; Taille max totale d'une requête POST

; ─── Encodage ──────────────────────────────────────────────────────────────
default_charset = "UTF-8"
mbstring.language = "French"

; ─── Erreurs (dev) ─────────────────────────────────────────────────────────
; En production, mettre display_errors = Off et log_errors = On
display_errors = Off
log_errors = On
error_log = /var/www/html/var/log/php_errors.log
```

```ini
; docker/php/opcache.ini — configuration OPcache (accélérateur PHP)

opcache.enable = 1            ; Activer OPcache
opcache.memory_consumption = 256  ; Mémoire allouée (Mo)
opcache.max_accelerated_files = 20000  ; Nombre max de fichiers en cache
opcache.validate_timestamps = 0   ; 0 = ne pas re-valider (prod) | 1 = vérifier (dev)
opcache.revalidate_freq = 0   ; Fréquence de revalidation (secondes)
opcache.fast_shutdown = 1     ; Libération mémoire accélérée
```

---

## 9. docker-compose.yml — ligne par ligne

### Qu'est-ce que Docker Compose ?

Docker Compose est un outil qui permet de **définir et lancer plusieurs conteneurs** en même temps, en décrivant leur configuration dans un fichier YAML.

Pour SkillHub Tickets, on a besoin de :
- Un conteneur **PHP-FPM** (l'application Symfony)
- Un conteneur **Nginx** (le serveur web qui reçoit les requêtes HTTP)
- Un conteneur **MySQL** (la base de données)
- Un conteneur **Redis** (optionnel, pour le cache)

```yaml
# docker-compose.yml — orchestration des conteneurs
# Version 3.8 de la syntaxe docker-compose
# Placé à la racine du projet

services:

  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  # SERVICE 1 : Application PHP Symfony
  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  app:
    # build : construire l'image depuis le Dockerfile local
    # Si on utilisait une image existante : image: php:8.3-fpm
    build:
      context: .             # Répertoire de build (ici = racine du projet)
      dockerfile: Dockerfile # Nom du Dockerfile (facultatif si c'est "Dockerfile")
      args:
        APP_ENV: ${APP_ENV:-dev}  # Passer des ARG au Dockerfile (valeur .env ou 'dev' par défaut)

    # container_name : nom du conteneur (sinon Docker en génère un aléatoire)
    container_name: skillhub_app

    # restart : politique de redémarrage si le conteneur s'arrête
    # unless-stopped : redémarre automatiquement SAUF si arrêté manuellement
    # Autres valeurs : no (jamais), always (toujours), on-failure (si erreur)
    restart: unless-stopped

    # working_dir : répertoire de travail dans le conteneur
    working_dir: /var/www/html

    # volumes : monter des dossiers/fichiers de l'hôte dans le conteneur
    # Format : chemin_hôte:chemin_conteneur[:options]
    volumes:
      # Monter le code source — modifications sur l'hôte visibles immédiatement (dev)
      - .:/var/www/html
      # Exclure vendor/ du volume (utiliser celui construit dans le Dockerfile)
      - /var/www/html/vendor

    # environment : variables d'environnement disponibles dans le conteneur
    # On les lit depuis le fichier .env (pratique : pas de secrets en dur ici)
    environment:
      APP_ENV:      ${APP_ENV:-dev}
      APP_SECRET:   ${APP_SECRET}
      DATABASE_URL: "mysql://\
        ${MYSQL_USER:-skillhub}:\
        ${MYSQL_PASSWORD:-skillhub}@\
        mysql:3306/\
        ${MYSQL_DATABASE:-skillhub_tickets}?serverVersion=8.0"
      # Nom du service MySQL (pas localhost !) car les conteneurs communiquent par nom

    # depends_on : ce conteneur attend que mysql soit prêt
    # Note : ne garantit pas que MySQL est PRÊT, juste démarré
    # Pour s'assurer que MySQL est prêt, utiliser healthcheck
    depends_on:
      mysql:
        condition: service_healthy  # attend que le healthcheck de mysql soit OK

    # networks : réseau(x) auquel appartient ce service
    networks:
      - skillhub_reseau

  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  # SERVICE 2 : Serveur web Nginx
  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  nginx:
    # Utiliser l'image officielle Nginx (version légère Alpine)
    image: nginx:1.27-alpine

    container_name: skillhub_nginx
    restart: unless-stopped

    # ports : publier un port du conteneur sur l'hôte
    # Format : port_hôte:port_conteneur
    # Ici : http://localhost:8080 → port 80 du conteneur Nginx
    ports:
      - "8080:80"
      # Pour HTTPS :
      # - "443:443"

    volumes:
      # Code source (Nginx sert les fichiers statiques directement)
      - .:/var/www/html:ro  # ro = read-only (Nginx n'a pas besoin d'écrire)
      # Configuration Nginx
      - ./docker/nginx/conf.d:/etc/nginx/conf.d:ro

    depends_on:
      - app  # Nginx doit démarrer après PHP-FPM

    networks:
      - skillhub_reseau

  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  # SERVICE 3 : Base de données MySQL
  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  mysql:
    image: mysql:8.0
    container_name: skillhub_mysql
    restart: unless-stopped

    environment:
      MYSQL_DATABASE:      ${MYSQL_DATABASE:-skillhub_tickets}   # BDD créée automatiquement
      MYSQL_USER:          ${MYSQL_USER:-skillhub}               # Utilisateur créé automatiquement
      MYSQL_PASSWORD:      ${MYSQL_PASSWORD:-skillhub_password}  # Son mot de passe
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root_secret}   # Mot de passe root

    ports:
      - "3306:3306"  # Exposer MySQL pour pouvoir l'atteindre depuis l'hôte (DBeaver, etc.)

    volumes:
      # Volume nommé : les données MySQL persistent même si le conteneur est supprimé
      # Sans ça, les données sont perdues à chaque docker compose down
      - donnees_mysql:/var/lib/mysql
      # Scripts SQL exécutés à l'initialisation (si BDD vide)
      - ./docker/mysql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

    # healthcheck : vérifie que MySQL est prêt à accepter des connexions
    # Docker attendra que ce check réussisse avant de lancer les services depends_on
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s    # Vérifier toutes les 10 secondes
      timeout: 5s      # Abandon après 5 secondes sans réponse
      retries: 5       # 5 tentatives avant de considérer le service comme unhealthy
      start_period: 30s # Attendre 30s avant de commencer les checks (MySQL met du temps à démarrer)

    networks:
      - skillhub_reseau

  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  # SERVICE 4 : Redis (cache, sessions)
  # ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  redis:
    image: redis:7-alpine
    container_name: skillhub_redis
    restart: unless-stopped
    # Pas de ports exposés sur l'hôte (accessible uniquement par les autres services)
    networks:
      - skillhub_reseau

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# RÉSEAUX
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
networks:
  skillhub_reseau:
    # driver bridge : réseau privé virtuel pour tous les services
    # Les conteneurs peuvent se parler par leur nom de service (ex: "mysql", "redis")
    driver: bridge

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# VOLUMES NOMMÉS
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
volumes:
  # Volume nommé pour MySQL : les données persistent entre les docker compose down/up
  donnees_mysql:
    driver: local
```

### Configuration Nginx pour Symfony

```nginx
# docker/nginx/conf.d/skillhub.conf

server {
    # Nginx écoute sur le port 80 dans le conteneur
    listen 80;
    server_name localhost;

    # Racine web : le dossier public/ de Symfony
    root /var/www/html/public;
    index index.php;

    # Gestion de l'URL rewriting Symfony
    # Toutes les requêtes qui ne correspondent pas à un fichier existant
    # sont redirigées vers index.php (le front-controller Symfony)
    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    # Passer les fichiers .php à PHP-FPM
    location ~ ^/index\.php(/|$) {
        # "app" = nom du service PHP dans docker-compose.yml
        # 9000 = port de PHP-FPM
        fastcgi_pass app:9000;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;

        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT   $realpath_root;

        # Éviter d'exposer le fait que Symfony est utilisé
        internal;
    }

    # Bloquer l'accès aux autres fichiers .php
    location ~ \.php$ {
        return 404;
    }

    # Logs
    error_log  /var/log/nginx/skillhub_error.log;
    access_log /var/log/nginx/skillhub_access.log;
}
```

---

## 10. Commandes Docker essentielles

```bash
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# COMMANDES docker compose (avec les services de docker-compose.yml)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Démarrer tous les services en arrière-plan
docker compose up -d
# -d = detached (mode démon, terminal libéré)

# Démarrer ET reconstruire les images modifiées
docker compose up -d --build
# Utiliser quand : Dockerfile modifié, composer.json modifié

# Arrêter tous les services (sans supprimer les volumes)
docker compose down

# Arrêter ET supprimer les volumes (⚠️ perd les données MySQL !)
docker compose down -v

# Afficher l'état des services
docker compose ps

# Afficher les logs en temps réel
docker compose logs -f
docker compose logs -f app     # Logs du service "app" seulement
docker compose logs -f nginx   # Logs de Nginx seulement

# Exécuter une commande dans un service en cours d'exécution
docker compose exec app bash                      # Ouvrir un shell dans le conteneur app
docker compose exec app php bin/console about     # Lancer une commande Symfony
docker compose exec app php bin/console doctrine:migrations:migrate
docker compose exec app php bin/phpunit
docker compose exec mysql mysql -u root -p        # Se connecter à MySQL

# Reconstruire une image spécifique
docker compose build app

# Arrêter un seul service
docker compose stop mysql

# Redémarrer un service
docker compose restart nginx

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# COMMANDES docker (images et conteneurs)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Lister les images locales
docker images
docker image ls

# Lister les conteneurs en cours d'exécution
docker ps

# Lister tous les conteneurs (actifs et arrêtés)
docker ps -a

# Construire une image depuis un Dockerfile
docker build -t skillhub/app:latest .
docker build -t skillhub/app:1.0.0 --build-arg APP_ENV=prod .

# Télécharger une image depuis Docker Hub
docker pull php:8.3-fpm-alpine

# Supprimer une image
docker rmi skillhub/app:latest

# Supprimer les images/conteneurs/volumes inutilisés
docker system prune          # Supprime tout ce qui n'est pas utilisé
docker system prune -a --volumes  # + les images non utilisées et les volumes

# Inspecter un conteneur (IP, volumes montés, variables d'env...)
docker inspect skillhub_app

# Copier un fichier depuis/vers un conteneur
docker cp skillhub_app:/var/www/html/var/log/dev.log ./dev.log

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# WORKFLOW TYPIQUE EN DÉVELOPPEMENT
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# 1. Première fois : construire et démarrer
docker compose up -d --build

# 2. Appliquer les migrations
docker compose exec app php bin/console doctrine:migrations:migrate --no-interaction

# 3. Charger les fixtures (développement)
docker compose exec app php bin/console doctrine:fixtures:load --no-interaction

# 4. Développer normalement (le volume monte le code source en direct)

# 5. Lancer les tests
docker compose exec app php bin/phpunit

# 6. Vider le cache Symfony
docker compose exec app php bin/console cache:clear

# 7. Arrêter la journée
docker compose down
```

---

## 11. GitLab CI/CD — Concepts

### Fonctionnement

Quand tu fais un `git push` sur GitLab, GitLab lit le fichier `.gitlab-ci.yml` à la racine du projet et exécute automatiquement la **pipeline** définie dedans.

### Vocabulaire GitLab CI

| Terme | Définition |
|-------|------------|
| **Pipeline** | La suite complète de jobs déclenchée par un push |
| **Stage** | Une étape de la pipeline (install, quality, test, deploy) |
| **Job** | Une tâche exécutée dans un stage (ex: "lancer phpstan") |
| **Runner** | La machine qui exécute les jobs (GitLab.com ou auto-hébergé) |
| **Artifact** | Fichier produit par un job et partagé avec les jobs suivants |
| **Cache** | Dossiers mis en cache entre les pipelines (ex: vendor/) |
| **Variable** | Variable d'environnement disponible dans les jobs |
| **Image** | Image Docker utilisée pour exécuter un job |

### Ordre d'exécution

```
Push git → GitLab CI lit .gitlab-ci.yml

Stage: install     → Job: composer_install     (tous les jobs d'un stage tournent en parallèle)
     ↓ si succès
Stage: quality     → Job: cs_fixer        }
                  → Job: phpstan          } en parallèle !
                  → Job: psalm            }
     ↓ si tous succès
Stage: test        → Job: phpunit
     ↓ si succès
Stage: deploy      → Job: deploy_prod      (déclenché seulement sur la branche main)
```

---

## 12. .gitlab-ci.yml — ligne par ligne

```yaml
# .gitlab-ci.yml — Pipeline GitLab CI/CD pour SkillHub Tickets (Symfony 7.4)
# Placé à la racine du projet

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# DÉFINITION DES STAGES
# L'ordre des stages détermine l'ordre d'exécution
# Un stage ne commence que si le stage précédent a réussi
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
stages:
  - install   # Installer les dépendances
  - quality   # Vérifications de qualité (style, analyse statique)
  - test      # Exécuter les tests
  - deploy    # Déployer en production

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# VARIABLES GLOBALES
# Disponibles dans tous les jobs
# NE PAS METTRE de secrets ici (utiliser les GitLab CI/CD Variables)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
variables:
  # Image Docker par défaut pour tous les jobs
  # Toutes les commandes s'exécutent dans ce conteneur
  DOCKER_IMAGE: "php:8.3-cli-alpine"

  # Variables pour la base de données de test
  MYSQL_DATABASE:      "skillhub_test"
  MYSQL_USER:          "skillhub"
  MYSQL_PASSWORD:      "skillhub_test_password"
  MYSQL_ROOT_PASSWORD: "root_test_password"

  # URL de connexion à la BDD pour les tests (pointe vers le service mysql du job)
  DATABASE_URL: "mysql://skillhub:skillhub_test_password@mysql:3306/skillhub_test?serverVersion=8.0"

  # App Symfony en mode test
  APP_ENV:   "test"
  APP_DEBUG: "0"

  # Dossier de cache Composer (pour accélérer les installations)
  COMPOSER_HOME: "$CI_PROJECT_DIR/.composer"

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# CACHE GLOBAL
# Mis en commun entre les pipelines pour éviter de re-télécharger vendor/
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
cache:
  # Clé du cache : dépend de la branche ET du contenu de composer.lock
  # Si composer.lock change → nouveau cache → re-téléchargement des dépendances
  key:
    files:
      - composer.lock
    prefix: "$CI_COMMIT_REF_SLUG"  # Différent par branche
  paths:
    - vendor/          # Les dépendances PHP
    - .composer/       # Le cache interne de Composer
  # policy: pull-push (par défaut) = télécharge le cache ET le remet à jour après

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# ANCRE YAML (réutilisation de configuration)
# .before_script_php = configuration commune à tous les jobs PHP
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
.base_php: &base_php
  image: php:8.3-cli-alpine
  before_script:
    # Installer les extensions PHP nécessaires dans l'image CI
    - apk add --no-cache git unzip curl icu-dev oniguruma-dev libxml2-dev \
        mysql-client $PHPIZE_DEPS
    - docker-php-ext-install pdo_mysql intl mbstring opcache
    # Installer Composer
    - curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
    # Vérifier que tout est installé
    - php -v
    - composer --version

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# STAGE 1 : INSTALL
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
composer_install:
  # Héritage de la configuration commune
  <<: *base_php
  stage: install

  script:
    # Installer toutes les dépendances (AVEC les dépendances de dev : phpstan, psalm, etc.)
    - composer install
        --no-interaction
        --no-scripts       # Ne pas exécuter les scripts Composer (pas de BDD ici)
        --prefer-dist      # Télécharger les archives compressées (plus rapide)
        --optimize-autoloader

  # artifacts : fichiers produits par ce job, transmis aux jobs suivants
  # Sans ça, vendor/ n'existe que dans ce job !
  artifacts:
    paths:
      - vendor/     # Transmettre vendor/ aux jobs suivants
    expire_in: 1 hour  # Supprimer les artifacts après 1 heure

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# STAGE 2 : QUALITY — Jobs en PARALLÈLE
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# JOB 2a : Vérification du style de code avec PHP-CS-Fixer
qualite_style_code:
  <<: *base_php
  stage: quality
  needs: ["composer_install"]  # Attend seulement composer_install (pas les autres quality jobs)

  script:
    - echo "=== Vérification du style de code (PHP-CS-Fixer) ==="
    # --dry-run = ne pas modifier les fichiers (mode vérification)
    # --diff    = afficher les différences
    # --format=checkstyle = sortie au format XML pour GitLab
    - vendor/bin/php-cs-fixer fix
        --dry-run
        --diff
        --format=checkstyle
        --config=.php-cs-fixer.php
        2>&1 | tee cs-report.xml
    # Si PHP-CS-Fixer retourne un code non-zéro → le job échoue → pipeline bloquée

  # Rapport en format GitLab Code Quality
  artifacts:
    reports:
      codequality: cs-report.xml
    when: always    # Conserver le rapport même si le job échoue (pour le débug)
    expire_in: 1 week

  # allow_failure: true  # Décommenter pour ne pas bloquer la pipeline (en phase d'adoption)

# JOB 2b : Analyse statique avec PHPStan
qualite_phpstan:
  <<: *base_php
  stage: quality
  needs: ["composer_install"]

  script:
    - echo "=== Analyse statique du code (PHPStan niveau 6) ==="
    # Générer d'abord le cache du kernel Symfony (nécessaire pour l'extension symfony)
    - APP_ENV=dev php bin/console cache:warmup --no-debug 2>/dev/null || true
    # Lancer PHPStan
    - vendor/bin/phpstan analyse
        --configuration=phpstan.neon
        --error-format=gitlab  # Format compris par GitLab pour annoter les MR
        --no-progress
        > phpstan-report.json || (cat phpstan-report.json && exit 1)

  artifacts:
    reports:
      codequality: phpstan-report.json
    when: always
    expire_in: 1 week

# JOB 2c : Analyse statique avec Psalm
qualite_psalm:
  <<: *base_php
  stage: quality
  needs: ["composer_install"]

  script:
    - echo "=== Analyse statique du code (Psalm) ==="
    - vendor/bin/psalm
        --config=psalm.xml
        --output-format=github   # Format annotations (compatible GitLab aussi)
        --no-progress
        --stats                  # Afficher des statistiques à la fin

  allow_failure: true  # En début de projet, Psalm peut être en advisory (non bloquant)

# JOB 2d : Vérification du standard PSR-12 avec PHPCS
qualite_phpcs:
  <<: *base_php
  stage: quality
  needs: ["composer_install"]

  script:
    - echo "=== Vérification PSR-12 (PHPCS) ==="
    - vendor/bin/phpcs
        --standard=phpcs.xml
        --report=checkstyle
        --report-file=phpcs-report.xml
        --no-cache
    - cat phpcs-report.xml

  artifacts:
    reports:
      codequality: phpcs-report.xml
    when: always
    expire_in: 1 week

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# STAGE 3 : TEST
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
tests_phpunit:
  <<: *base_php
  stage: test
  needs: ["composer_install", "qualite_style_code", "qualite_phpstan"]

  # services : conteneurs lancés à côté du job pour ses besoins
  # Ici : MySQL est lancé pour les tests fonctionnels
  services:
    - name: mysql:8.0
      alias: mysql  # Le service est accessible via "mysql" dans le job
      variables:
        MYSQL_DATABASE:      "skillhub_test"
        MYSQL_USER:          "skillhub"
        MYSQL_PASSWORD:      "skillhub_test_password"
        MYSQL_ROOT_PASSWORD: "root_test_password"

  script:
    - echo "=== Préparation de l'environnement de test ==="

    # Attendre que MySQL soit prêt (max 60 secondes)
    - >
      for i in $(seq 1 60); do
        mysqladmin ping -h mysql -u root -proot_test_password --silent 2>/dev/null && break
        echo "Attente de MySQL... ($i/60)"
        sleep 1
      done

    # Créer la base de données de test
    - php bin/console doctrine:database:create --env=test --if-not-exists

    # Appliquer les migrations
    - php bin/console doctrine:migrations:migrate --env=test --no-interaction

    - echo "=== Exécution des tests ==="
    # --coverage-cobertura : rapport de couverture de code (format GitLab)
    # --log-junit : rapport JUnit pour GitLab (affiche les tests dans l'interface)
    - php bin/phpunit
        --configuration=phpunit.xml.dist
        --log-junit=test-report.xml
        --coverage-cobertura=coverage.xml
        --colors=never

  # Rapports GitLab
  artifacts:
    reports:
      junit: test-report.xml         # Tests affichés dans l'onglet "Tests" de GitLab
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml           # Couverture de code affichée dans les MR
    when: always
    expire_in: 1 week

  # Regex pour extraire le % de couverture du code (affiché dans GitLab)
  coverage: '/^\s*Lines:\s*\d+.\d+\%/'

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# STAGE 4 : DEPLOY
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
deploiement_production:
  stage: deploy
  # Image légère avec SSH disponible
  image: alpine:latest

  # Ce job dépend de TOUS les jobs précédents
  needs: ["tests_phpunit"]

  # before_script : exécuté avant script, dans chaque job
  before_script:
    # Installer SSH sur Alpine
    - apk add --no-cache openssh-client git

    # Configurer l'agent SSH
    - eval $(ssh-agent -s)

    # Ajouter la clé privée SSH (stockée dans les Variables GitLab, PAS ici !)
    # $SSH_PRIVATE_KEY est une variable secrète définie dans GitLab CI/CD → Variables
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -

    # Créer le dossier SSH et désactiver la vérification stricte
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh

    # Ajouter le serveur à known_hosts (évite la question interactive "yes/no")
    # $DEPLOY_HOST = IP ou domaine du serveur (Variable GitLab)
    - ssh-keyscan -H $DEPLOY_HOST >> ~/.ssh/known_hosts

  script:
    - echo "=== Déploiement sur $DEPLOY_HOST ==="

    # Se connecter au serveur via SSH et exécuter les commandes de déploiement
    # $DEPLOY_USER = nom d'utilisateur sur le serveur (Variable GitLab)
    # $DEPLOY_PATH = chemin du projet sur le serveur (Variable GitLab)
    - ssh $DEPLOY_USER@$DEPLOY_HOST "
        cd $DEPLOY_PATH &&

        echo '>>> Récupération du code...' &&
        git fetch origin &&
        git checkout main &&
        git pull origin main &&

        echo '>>> Mise à jour des dépendances...' &&
        composer install --no-dev --optimize-autoloader --no-interaction &&

        echo '>>> Mise en maintenance...' &&
        php bin/console maintenance:enable --env=prod 2>/dev/null || true &&

        echo '>>> Migrations BDD...' &&
        php bin/console doctrine:migrations:migrate --env=prod --no-interaction &&

        echo '>>> Vider le cache...' &&
        php bin/console cache:clear --env=prod &&

        echo '>>> Redémarrage des conteneurs Docker...' &&
        docker compose down &&
        docker compose up -d --build &&

        echo '>>> Fin de maintenance...' &&
        php bin/console maintenance:disable --env=prod 2>/dev/null || true &&

        echo '=== Déploiement terminé avec succès ! ==='
      "

  # environment : lie ce job à un environnement GitLab
  # Permet de voir l'historique des déploiements dans GitLab → Deployments
  environment:
    name: production
    url: https://skillhub.fr

  # rules : conditions pour exécuter ce job
  rules:
    # Ce job ne tourne QUE sur la branche main (pas sur les branches de feature)
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: on_success  # Seulement si tous les stages précédents ont réussi
    - when: never       # Sinon : ne jamais exécuter
```

---

## 13. Variables GitLab et données sensibles

### Pourquoi ne pas mettre les secrets dans le code ?

```
❌ JAMAIS dans le code (même dans .gitlab-ci.yml) :
  SSH_PRIVATE_KEY: "-----BEGIN RSA PRIVATE KEY-----..."
  DB_PASSWORD: "mon_super_mot_de_passe"
  API_TOKEN: "sk-abc123..."

Ces valeurs se retrouveraient dans l'historique Git → Fuite de sécurité !
```

### Configurer les Variables dans GitLab

```
Aller dans : Projet GitLab → Settings → CI/CD → Variables → Expand → Add variable
```

| Variable | Type | Description |
|----------|------|-------------|
| `SSH_PRIVATE_KEY` | File / Protected | Clé privée SSH pour se connecter au serveur |
| `DEPLOY_HOST` | Variable | IP ou domaine du serveur (ex: `192.168.1.100`) |
| `DEPLOY_USER` | Variable | Utilisateur SSH (ex: `deploy`) |
| `DEPLOY_PATH` | Variable | Chemin du projet (ex: `/var/www/skillhub`) |
| `APP_SECRET` | Protected/Masked | Secret Symfony (généré avec `php bin/console secret:generate`) |
| `DATABASE_URL` | Protected | URL de connexion BDD en production |

### Générer et configurer les clés SSH

```bash
# Sur ta machine locale : générer une paire de clés SSH dédiée au déploiement
ssh-keygen -t ed25519 -C "gitlab-deploy@skillhub" -f ~/.ssh/skillhub_deploy

# Cela crée :
# ~/.ssh/skillhub_deploy     = clé PRIVÉE (→ GitLab Variable SSH_PRIVATE_KEY)
# ~/.ssh/skillhub_deploy.pub = clé PUBLIQUE (→ serveur ~/.ssh/authorized_keys)

# Sur le serveur Ubuntu : ajouter la clé publique
cat ~/.ssh/skillhub_deploy.pub | ssh utilisateur@serveur "cat >> ~/.ssh/authorized_keys"
# OU
ssh-copy-id -i ~/.ssh/skillhub_deploy.pub utilisateur@serveur

# Dans GitLab Variables :
# SSH_PRIVATE_KEY = contenu de ~/.ssh/skillhub_deploy (la clé PRIVÉE)
cat ~/.ssh/skillhub_deploy  # Copier ce contenu dans GitLab
```

### Options des Variables GitLab

| Option | Effet |
|--------|-------|
| **Protected** | Disponible seulement dans les branches/tags protégés (main, tags) |
| **Masked** | La valeur est masquée dans les logs (`[masked]`) |
| **Expand variable reference** | Permet d'utiliser `$AUTRE_VAR` dans la valeur |

---

## 14. Déploiement SSH vers Ubuntu

### Préparer le serveur Ubuntu

```bash
# Sur le serveur Ubuntu (une seule fois)

# 1. Installer Docker et Docker Compose
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker $USER  # Ajouter l'utilisateur au groupe docker

# 2. Créer l'utilisateur de déploiement
sudo useradd -m -s /bin/bash deploy
sudo usermod -aG docker deploy

# 3. Configurer SSH pour l'utilisateur deploy
sudo mkdir -p /home/deploy/.ssh
# Ajouter la clé publique (la même que dans GitLab)
sudo nano /home/deploy/.ssh/authorized_keys
# Coller la clé publique ici
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
sudo chown -R deploy:deploy /home/deploy/.ssh

# 4. Cloner le dépôt GitLab sur le serveur
sudo mkdir -p /var/www/skillhub
sudo chown deploy:deploy /var/www/skillhub
su - deploy
git clone https://gitlab.com/mon-groupe/skillhub-tickets.git /var/www/skillhub

# 5. Configurer le .env de production
cp /var/www/skillhub/.env /var/www/skillhub/.env.local
nano /var/www/skillhub/.env.local
# → Mettre les vraies valeurs (BDD, APP_SECRET, etc.)
```

### Script de déploiement complet (sur le serveur)

```bash
#!/bin/bash
# deploy.sh — script exécuté par la CI/CD sur le serveur

set -e  # Arrêter si une commande échoue
set -x  # Afficher les commandes (pour le debug)

CHEMIN_PROJET="/var/www/skillhub"
cd "$CHEMIN_PROJET"

echo "=== [1/6] Récupération du code ==="
git fetch origin
git reset --hard origin/main

echo "=== [2/6] Installation des dépendances ==="
docker compose run --rm app composer install \
    --no-dev \
    --optimize-autoloader \
    --no-interaction

echo "=== [3/6] Migrations base de données ==="
docker compose run --rm app php bin/console doctrine:migrations:migrate \
    --env=prod \
    --no-interaction

echo "=== [4/6] Vider le cache ==="
docker compose run --rm app php bin/console cache:clear --env=prod
docker compose run --rm app php bin/console cache:warmup --env=prod

echo "=== [5/6] Redémarrage des services ==="
docker compose down
docker compose up -d --build

echo "=== [6/6] Vérification santé ==="
sleep 5  # Attendre que les services démarrent
curl -f http://localhost:8080/health || echo "Warning: health check failed"

echo "=== Déploiement terminé ! ==="
```

---

## 15. Pipeline complète : vue d'ensemble

### Configuration composer.json finale

```json
{
    "scripts": {
        "cs-check":  "php-cs-fixer fix --dry-run --diff --config=.php-cs-fixer.php",
        "cs-fix":    "php-cs-fixer fix --config=.php-cs-fixer.php",
        "phpcs":     "phpcs --standard=phpcs.xml",
        "phpcbf":    "phpcbf --standard=phpcs.xml",
        "phpstan":   "phpstan analyse --configuration=phpstan.neon",
        "psalm":     "psalm --config=psalm.xml",
        "test":      "php bin/phpunit",
        "test-cov":  "php bin/phpunit --coverage-html=var/coverage",
        "quality":   ["@cs-check", "@phpcs", "@phpstan", "@psalm"],
        "ci":        ["@quality", "@test"]
    }
}
```

### Utilisation locale avant de pousser

```bash
# Avant chaque git push, lancer en local :
composer cs-fix     # 1. Corriger le style automatiquement
composer quality    # 2. Vérifier tout (cs-check + phpcs + phpstan + psalm)
composer test       # 3. Lancer les tests

# Si tout passe → git push → la CI devrait passer aussi
git add -A
git commit -m "feat: ajouter la création de ticket via API"
git push origin feature/ma-feature
```

### Résumé des fichiers créés

```
skillhub-tickets/
├── .php-cs-fixer.php           ← Configuration PHP-CS-Fixer
├── phpcs.xml                   ← Configuration PHPCS
├── phpstan.neon                ← Configuration PHPStan
├── psalm.xml                   ← Configuration Psalm
├── phpunit.xml.dist            ← Configuration PHPUnit
├── .gitlab-ci.yml              ← Pipeline GitLab CI/CD
├── Dockerfile                  ← Image Docker de l'application
├── docker-compose.yml          ← Orchestration des conteneurs
│
├── docker/
│   ├── nginx/
│   │   └── conf.d/
│   │       └── skillhub.conf  ← Configuration Nginx
│   ├── php/
│   │   ├── php.ini            ← Configuration PHP
│   │   └── opcache.ini        ← Configuration OPcache
│   └── mysql/
│       └── init.sql           ← Script d'initialisation MySQL
│
└── .dockerignore               ← Fichiers exclus de l'image Docker
```

```
# .dockerignore — exclut des fichiers du contexte de build Docker
# Rend le build plus rapide et l'image plus petite
.git
.gitignore
.gitlab-ci.yml
var/cache
var/log
vendor        # Reconstruit dans l'image
node_modules
tests
.php-cs-fixer.php
phpstan.neon
psalm.xml
phpcs.xml
*.md
docker
```

### Cheatsheet des commandes Docker Compose

```bash
docker compose up -d              # Démarrer tout
docker compose up -d --build      # Démarrer + reconstruire les images
docker compose down               # Arrêter tout
docker compose down -v            # Arrêter + supprimer les volumes
docker compose ps                 # État des services
docker compose logs -f            # Logs en temps réel (tous les services)
docker compose logs -f app        # Logs du service PHP uniquement
docker compose exec app bash      # Ouvrir un shell dans le conteneur PHP
docker compose exec app php bin/console ...  # Lancer une commande Symfony
docker compose exec mysql mysql -u root -p   # Se connecter à MySQL
docker compose build app          # Reconstruire seulement l'image app
docker compose restart nginx      # Redémarrer Nginx
```

---

## 📌 Récapitulatif — Ce qu'il faut retenir

```
1. CI/CD = automatiser les vérifications et déploiements à chaque git push

2. Qualité de code :
   - PHP-CS-Fixer → formatage automatique du style (.php-cs-fixer.php)
   - PHPCS         → vérification PSR-12 (phpcs.xml)
   - PHPStan       → analyse statique des types (phpstan.neon) — niveau 6 recommandé
   - Psalm         → analyse statique approfondie (psalm.xml) — complémentaire à PHPStan

3. Docker :
   - Dockerfile  → instructions pour construire l'image (FROM, RUN, COPY, CMD, EXPOSE...)
   - docker-compose.yml → orchestre plusieurs services (app, nginx, mysql, redis)
   - Volume nommé → données persistantes entre les redémarrages

4. GitLab CI (.gitlab-ci.yml) :
   - stages: [install, quality, test, deploy]
   - image: → image Docker utilisée pour le job
   - script: → commandes exécutées
   - services: → services annexes (mysql pour les tests)
   - artifacts: → fichiers partagés entre jobs (vendor/, rapports)
   - cache: → dossiers mis en cache entre pipelines (vendor/)
   - rules: → conditions d'exécution (seulement sur main pour le deploy)
   - needs: → dépendances entre jobs (parallélisme)

5. Secrets → JAMAIS dans le code. Toujours dans les Variables GitLab CI/CD.

6. SSH → clé privée dans GitLab Variable, clé publique dans ~/.ssh/authorized_keys du serveur

7. Symfony 7.4 LTS = PHP 8.2+ minimum, compatible avec tous ces outils
```

---

> **Tu as maintenant les 3 cours complets :**
> - `cours_01_backend_symfony.md` → Backend, entités, relations, services, tests
> - `cours_02_api_rest.md` → API REST, Swagger, JWT, versioning
> - `cours_03_cicd_docker.md` → Qualité de code, Docker, GitLab CI/CD
