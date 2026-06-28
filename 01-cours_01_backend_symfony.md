# 🎓 Cours 01 – Backend Symfony 7.4 LTS
## Projet fil rouge : SkillHub Tickets

> **Symfony 7.4 LTS** = Long Term Support → Sortie en **novembre 2025**, supportée jusqu'en **novembre 2028**.
> C'est la version LTS actuelle recommandée pour tous les projets professionnels.
> Nécessite **PHP 8.2 minimum**. LTS signifie : corrections de bugs et de sécurité garanties sur la durée.
>
> ⚠️ Compatibilité : Tous les exemples de ce cours sont compatibles Symfony 6.4 LTS (PHP 8.1+) et 7.4 LTS (PHP 8.2+).
> La syntaxe est identique entre les deux versions pour 95% du code.

---

## 📋 Table des matières

1. [Philosophie et architecture MVC](#1-philosophie-et-architecture-mvc)
2. [Installation de l'environnement](#2-installation-de-lenvironnement)
3. [Créer le projet Symfony](#3-créer-le-projet-symfony)
4. [Architecture DDD + MVC — structure des dossiers](#4-architecture-ddd--mvc)
5. [Principes SOLID et DRY](#5-principes-solid-et-dry)
6. [Les entités Doctrine](#6-les-entités-doctrine)
7. [Toutes les relations entre entités](#7-toutes-les-relations-entre-entités)
8. [Les Callbacks (Lifecycle Callbacks)](#8-les-callbacks-lifecycle-callbacks)
9. [EntityManager et Repository](#9-entitymanager-et-repository)
10. [Les migrations Doctrine](#10-les-migrations-doctrine)
11. [Le CRUD Symfony](#11-le-crud-symfony)
12. [Les formulaires Symfony](#12-les-formulaires-symfony)
13. [Les DTO (Data Transfer Object)](#13-les-dto-data-transfer-object)
14. [Les Services et l'injection de dépendances](#14-les-services-et-linjection-de-dépendances)
15. [Les Fixtures](#15-les-fixtures)
16. [La sécurité et l'authentification](#16-la-sécurité-et-lauthentification)
17. [Les tests unitaires et fonctionnels](#17-les-tests-unitaires-et-fonctionnels)
18. [SQL vs NoSQL — MongoDB](#18-sql-vs-nosql--mongodb)
19. [Tableau complet des commandes Symfony](#19-tableau-complet-des-commandes-symfony)

---

## 1. Philosophie et architecture MVC

### Qu'est-ce que Symfony ?

Symfony est un **framework PHP** open-source qui impose une structure claire et professionnelle à tes projets web. Il te fournit des outils prêts à l'emploi pour ne pas réinventer la roue à chaque projet.

### Le patron MVC — Modèle Vue Contrôleur

| Couche | Rôle | En Symfony |
|--------|------|------------|
| **Modèle** | Représente les données et la logique métier | `Entity/`, `Repository/`, `Service/` |
| **Vue** | L'interface affichée à l'utilisateur | `templates/` (moteur Twig) |
| **Contrôleur** | Reçoit la requête, appelle les services, renvoie la réponse | `Controller/` |

> 🔑 **Règle d'or** : Le contrôleur est le plus mince possible. Il délègue tout le travail aux Services. Il ne contient **jamais** de logique métier directement.

### Flux d'une requête Symfony

```
Navigateur
    ↓ Requête HTTP
Kernel Symfony
    ↓
Routeur → identifie le Contrôleur
    ↓
Contrôleur → appelle les Services
    ↓
Service → interroge le Repository
    ↓
Repository → interroge la BDD via Doctrine
    ↓
Entité (données) remontées
    ↓
Contrôleur → passe les données à Twig
    ↓
Template Twig → génère le HTML
    ↓
Réponse HTTP → Navigateur
```

---

## 2. Installation de l'environnement

### Pré-requis : PHP via XAMPP (Windows 11 sans droits admin)

```powershell
# Étape 1 : Ajouter PHP au PATH utilisateur
# Ouvrir : Démarrer → "variables d'environnement" → Variables utilisateur → Path → Modifier
# Ajouter : C:\DEV26\Xampp\php

# Étape 2 : Vérifier que PHP fonctionne
php -v
# Résultat attendu : PHP 8.2.x (cli)
```

### Installer Composer

Composer est le **gestionnaire de dépendances** de PHP. Il lit le fichier `composer.json` et télécharge toutes les bibliothèques nécessaires.

```powershell
# Télécharger Composer-Setup.exe sur https://getcomposer.org/download/
# Lancer l'installateur, pointer sur : C:\DEV26\Xampp\php\php.exe
# Rouvrir PowerShell et vérifier :
composer -V
# Résultat attendu : Composer version 2.x.x
```

### Installer Symfony CLI

La CLI Symfony est un outil en ligne de commande qui facilite la création et la gestion des projets Symfony.

```powershell
# Télécharger depuis : https://symfony.com/download (version Windows AMD64)
# Décompresser dans : C:\Utilisateurs\cdwfsec03\tools
# Ajouter au PATH utilisateur : C:\Utilisateurs\cdwfsec03\tools

# Vérifier :
symfony -v

# Vérification finale de tout l'environnement :
php -v
composer -V
symfony -v
```

---

## 3. Créer le projet Symfony

### Commande de création

```bash
# Crée un projet Symfony 7.4 LTS avec toutes les dépendances web (Twig, Doctrine, etc.)
symfony new skillhub-tickets --version="7.4.*" --webapp

# Entrer dans le dossier du projet
cd skillhub-tickets

# Lancer le serveur de développement local
symfony serve
# L'application est accessible sur : https://127.0.0.1:8000
```

> **`--webapp`** installe automatiquement : Twig, Doctrine ORM, Maker Bundle, Form, Security, Validator, et bien d'autres.

### Vérifier l'installation

```bash
# Lister toutes les routes disponibles (vide au début)
php bin/console debug:router

# Vérifier la configuration de l'environnement
php bin/console about
```

### Configurer la base de données

Editer le fichier **`.env`** à la racine du projet :

```dotenv
# Pour MySQL (recommandé en production)
DATABASE_URL="mysql://root:@127.0.0.1:3306/skillhub_tickets?serverVersion=8.0&charset=utf8mb4"

# Pour SQLite (pratique pour développer sans serveur)
DATABASE_URL="sqlite:///%kernel.project_dir%/var/data.db"
```

```bash
# Créer la base de données
php bin/console doctrine:database:create
```

---

## 4. Architecture DDD + MVC

### DDD — Domain-Driven Design (Conception pilotée par le domaine)

Le DDD consiste à organiser le code autour du **métier** (le domaine), pas autour des technologies. L'idée centrale : ton code doit parler le même langage que les utilisateurs métier.

**Avantage concret** : Si ton chef de projet dit "créer un ticket", tu as une classe `Ticket` dans ton code. Tout le monde comprend.

### Structure des dossiers recommandée

```
skillhub-tickets/
├── src/
│   ├── Controller/           ← Couche présentation (HTTP)
│   │   └── TicketControleur.php
│   │
│   ├── Entity/               ← Couche domaine (tes données)
│   │   ├── Ticket.php
│   │   ├── Utilisateur.php
│   │   └── Etiquette.php
│   │
│   ├── Repository/           ← Couche accès aux données
│   │   ├── TicketRepository.php
│   │   └── UtilisateurRepository.php
│   │
│   ├── Service/              ← Couche logique métier
│   │   └── GestionnaireTicket.php
│   │
│   ├── DTO/                  ← Objets de transfert de données
│   │   ├── CreerTicketDTO.php
│   │   └── ModifierTicketDTO.php
│   │
│   ├── Form/                 ← Formulaires Symfony
│   │   └── TicketType.php
│   │
│   └── DataFixtures/         ← Données de test
│       └── TicketFixtures.php
│
├── templates/                ← Vues Twig (HTML)
│   └── ticket/
│       ├── index.html.twig
│       ├── show.html.twig
│       └── edit.html.twig
│
├── config/                   ← Configuration (routes, services, sécurité)
│   ├── packages/
│   └── routes/
│
├── migrations/               ← Fichiers SQL générés par Doctrine
│
├── tests/                    ← Tests unitaires et fonctionnels
│   ├── Unit/
│   └── Functional/
│
├── .env                      ← Variables d'environnement
├── composer.json             ← Dépendances PHP
└── symfony.lock              ← Versions exactes des dépendances
```

### Règle de séparation des responsabilités

```
❌ MAUVAIS — logique métier dans le contrôleur :
TicketControleur::creer() {
    // Valide les données ici
    // Envoie un email ici
    // Crée le ticket ici
    // Met à jour des statistiques ici
    // = contrôleur de 200 lignes, impossible à tester
}

✅ BON — le contrôleur délègue :
TicketControleur::creer() {
    $donnees = $requete->request->all();
    $ticket  = $this->gestionnaireTicket->creerDepuisTableau($donnees);
    return $this->redirectToRoute('ticket_voir', ['id' => $ticket->getIdentifiant()]);
}
// → GestionnaireTicket s'occupe de tout le reste
```

---

## 5. Principes SOLID et DRY

### SOLID — les 5 principes de conception orientée objet

#### S — Single Responsibility (Responsabilité unique)

> Une classe = une seule raison de changer.

```php
// ❌ MAUVAIS : une seule classe fait trop de choses
class Ticket {
    public function sauvegarder() { /* SQL ici */ }
    public function envoyerEmail() { /* SMTP ici */ }
    public function genererPDF() { /* PDF ici */ }
}

// ✅ BON : chaque classe a une seule responsabilité
class Ticket { /* seulement les données du ticket */ }
class TicketRepository { /* seulement la persistance */ }
class NotificateurEmail { /* seulement les emails */ }
class GenerateurPDF { /* seulement les PDF */ }
```

#### O — Open/Closed (Ouvert/Fermé)

> Ouvert à l'extension, fermé à la modification.

```php
// ❌ MAUVAIS : modifier la classe existante pour chaque nouveau cas
class CalculateurPriorite {
    public function calculer(Ticket $ticket): string {
        if ($ticket->getType() === 'bug') return 'haute';
        if ($ticket->getType() === 'feature') return 'normale';
        // → chaque nouveau type = modifier cette classe = risque de régression
    }
}

// ✅ BON : étendre sans modifier
interface StrategieCalculPriorite {
    public function calculer(Ticket $ticket): string;
}

class PrioriteBug implements StrategieCalculPriorite {
    public function calculer(Ticket $ticket): string { return 'haute'; }
}

class PrioriteFeature implements StrategieCalculPriorite {
    public function calculer(Ticket $ticket): string { return 'normale'; }
}
```

#### L — Liskov Substitution (Substitution de Liskov)

> Toute sous-classe doit pouvoir remplacer sa classe parente sans casser le programme.

```php
// ✅ BON : TicketUrgent peut remplacer Ticket partout
class Ticket {
    public function getStatut(): string { return $this->statut; }
}

class TicketUrgent extends Ticket {
    // Enrichit, ne casse pas le comportement parent
    public function estUrgent(): bool { return true; }
}
```

#### I — Interface Segregation (Ségrégation des interfaces)

> Plusieurs petites interfaces valent mieux qu'une grosse interface.

```php
// ❌ MAUVAIS : une interface géante
interface GestionTicket {
    public function creer(): void;
    public function supprimer(): void;
    public function exporterCSV(): void;
    public function envoyerNotification(): void;
}

// ✅ BON : interfaces ciblées
interface CreateurTicket { public function creer(): void; }
interface SuppresseurTicket { public function supprimer(): void; }
interface ExportateurTicket { public function exporterCSV(): void; }
```

#### D — Dependency Inversion (Inversion des dépendances)

> Dépendre des abstractions (interfaces), pas des implémentations concrètes.

```php
// ❌ MAUVAIS : dépend d'une implémentation concrète
class GestionnaireTicket {
    private TicketRepository $depot; // Couplage fort
    public function __construct() {
        $this->depot = new TicketRepository(); // Impossible à tester
    }
}

// ✅ BON : Symfony injecte automatiquement la dépendance
class GestionnaireTicket {
    public function __construct(
        private readonly TicketRepository $depot // Symfony injecte ici
    ) {}
}
```

### DRY — Don't Repeat Yourself (Ne te répète pas)

> Chaque logique doit exister en un seul endroit.

```php
// ❌ MAUVAIS : même validation copiée dans 3 contrôleurs
class TicketControleur {
    public function creer(): Response {
        if (strlen($titre) < 3 || strlen($titre) > 255) { /* erreur */ }
    }
    public function modifier(): Response {
        if (strlen($titre) < 3 || strlen($titre) > 255) { /* erreur */ } // copié-collé
    }
}

// ✅ BON : validation centralisée dans l'entité via contraintes Symfony
class Ticket {
    #[Assert\NotBlank(message: 'Le titre est obligatoire')]
    #[Assert\Length(min: 3, max: 255, minMessage: 'Titre trop court', maxMessage: 'Titre trop long')]
    private ?string $titre = null;
}
```

---

## 6. Les entités Doctrine

### Qu'est-ce qu'une entité ?

Une **entité** est une classe PHP qui représente une table dans ta base de données. Chaque propriété de la classe correspond à une colonne. Doctrine ORM (Object-Relational Mapper) fait la traduction entre PHP et SQL.

> **ORM** = traducteur entre le monde PHP (objets) et le monde SQL (tables/lignes).

### Créer l'entité Ticket avec la commande

```bash
php bin/console make:entity Ticket
```

La commande pose des questions interactives :
- Nom du champ ? `titre`
- Type ? `string`
- Longueur ? `255`
- Peut être null ? `no`
- (répéter pour chaque champ)

### L'entité Ticket complète — code avec variables en français

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use App\Repository\TicketRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\DBAL\Types\Types;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

/**
 * Ticket — représente une demande interne dans SkillHub.
 *
 * #[ORM\Entity]  → dit à Doctrine que cette classe est une entité (= une table)
 * #[ORM\HasLifecycleCallbacks] → active les méthodes appelées automatiquement
 *                                 (PrePersist, PreUpdate, etc.)
 */
#[ORM\Entity(repositoryClass: TicketRepository::class)]
#[ORM\Table(name: 'ticket')]
#[ORM\HasLifecycleCallbacks]
class Ticket
{
    // ─── Constantes de statut ────────────────────────────────────────────────
    // Bonne pratique : toujours utiliser des constantes, jamais des chaînes "magiques"
    public const STATUT_OUVERT   = 'ouvert';
    public const STATUT_FERME    = 'ferme';
    public const STATUT_EN_COURS = 'en_cours';

    public const STATUTS_VALIDES = [
        self::STATUT_OUVERT,
        self::STATUT_FERME,
        self::STATUT_EN_COURS,
    ];

    // ─── Champs de la table ──────────────────────────────────────────────────

    /**
     * Identifiant unique auto-incrémenté.
     * #[ORM\Id]            → clé primaire
     * #[ORM\GeneratedValue] → AUTO_INCREMENT en SQL
     * #[ORM\Column]        → colonne dans la table
     */
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: Types::INTEGER)]
    private ?int $identifiant = null;

    /**
     * Titre du ticket — obligatoire, entre 3 et 255 caractères.
     * Types::STRING → VARCHAR en SQL
     */
    #[ORM\Column(type: Types::STRING, length: 255)]
    #[Assert\NotBlank(message: 'Le titre ne peut pas être vide.')]
    #[Assert\Length(
        min: 3,
        max: 255,
        minMessage: 'Le titre doit contenir au moins {{ limit }} caractères.',
        maxMessage: 'Le titre ne peut pas dépasser {{ limit }} caractères.',
    )]
    private ?string $titre = null;

    /**
     * Statut du ticket — 'ouvert', 'ferme', 'en_cours'.
     * Valeur par défaut : 'ouvert' (défini dans le constructeur via PrePersist)
     */
    #[ORM\Column(type: Types::STRING, length: 50)]
    #[Assert\Choice(choices: Ticket::STATUTS_VALIDES, message: 'Statut invalide.')]
    private string $statut = self::STATUT_OUVERT;

    /**
     * Description détaillée — facultative.
     * Types::TEXT → TEXT en SQL (illimité contrairement à VARCHAR)
     */
    #[ORM\Column(type: Types::TEXT, nullable: true)]
    private ?string $description = null;

    /**
     * Date et heure de création — remplie automatiquement par PrePersist.
     * Types::DATETIME_MUTABLE → DATETIME en SQL
     * nullable: true car null avant la première sauvegarde en BDD
     */
    #[ORM\Column(type: Types::DATETIME_MUTABLE, nullable: true)]
    private ?\DateTimeInterface $creeLe = null;

    /**
     * Date et heure de dernière modification — remplie par PreUpdate.
     */
    #[ORM\Column(type: Types::DATETIME_MUTABLE, nullable: true)]
    private ?\DateTimeInterface $modifieLe = null;

    // ─── Relations (expliquées dans la section suivante) ─────────────────────

    /**
     * ManyToOne : Plusieurs tickets → Un auteur (Utilisateur)
     */
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'tickets')]
    #[ORM\JoinColumn(nullable: true)]
    private ?Utilisateur $auteur = null;

    /**
     * ManyToMany : Plusieurs tickets ↔ Plusieurs étiquettes
     */
    #[ORM\ManyToMany(targetEntity: Etiquette::class, inversedBy: 'tickets')]
    #[ORM\JoinTable(name: 'ticket_etiquette')]
    private Collection $etiquettes;

    /**
     * OneToOne : Un ticket ↔ Un rapport d'analyse
     */
    #[ORM\OneToOne(targetEntity: RapportAnalyse::class, mappedBy: 'ticket', cascade: ['persist', 'remove'])]
    private ?RapportAnalyse $rapport = null;

    // ─── Constructeur ────────────────────────────────────────────────────────

    public function __construct()
    {
        // Les Collection Doctrine doivent être initialisées dans le constructeur
        $this->etiquettes = new ArrayCollection();
    }

    // ─── Lifecycle Callbacks (expliqués section 8) ───────────────────────────

    #[ORM\PrePersist]
    public function auMomentDeLaCreation(): void
    {
        $this->creeLe = new \DateTime();
    }

    #[ORM\PreUpdate]
    public function auMomentDeLaModification(): void
    {
        $this->modifieLe = new \DateTime();
    }

    // ─── Getters & Setters ───────────────────────────────────────────────────
    // Convention Symfony : les setters retournent `static` pour le chaînage
    // Exemple : $ticket->setTitre('Bug')->setStatut('ouvert');

    public function getIdentifiant(): ?int
    {
        return $this->identifiant;
    }

    public function getTitre(): ?string
    {
        return $this->titre;
    }

    public function setTitre(string $titre): static
    {
        $this->titre = $titre;
        return $this;
    }

    public function getStatut(): string
    {
        return $this->statut;
    }

    public function setStatut(string $statut): static
    {
        $this->statut = $statut;
        return $this;
    }

    public function getDescription(): ?string
    {
        return $this->description;
    }

    public function setDescription(?string $description): static
    {
        $this->description = $description;
        return $this;
    }

    public function getCreeLe(): ?\DateTimeInterface
    {
        return $this->creeLe;
    }

    public function getModifieLe(): ?\DateTimeInterface
    {
        return $this->modifieLe;
    }

    public function getAuteur(): ?Utilisateur
    {
        return $this->auteur;
    }

    public function setAuteur(?Utilisateur $auteur): static
    {
        $this->auteur = $auteur;
        return $this;
    }

    /**
     * @return Collection<int, Etiquette>
     */
    public function getEtiquettes(): Collection
    {
        return $this->etiquettes;
    }

    public function ajouterEtiquette(Etiquette $etiquette): static
    {
        if (!$this->etiquettes->contains($etiquette)) {
            $this->etiquettes->add($etiquette);
        }
        return $this;
    }

    public function supprimerEtiquette(Etiquette $etiquette): static
    {
        $this->etiquettes->removeElement($etiquette);
        return $this;
    }

    public function getRapport(): ?RapportAnalyse
    {
        return $this->rapport;
    }

    public function setRapport(?RapportAnalyse $rapport): static
    {
        // Synchronisation bidirectionnelle de la relation OneToOne
        if ($rapport !== null && $rapport->getTicket() !== $this) {
            $rapport->setTicket($this);
        }
        $this->rapport = $rapport;
        return $this;
    }

    // ─── Méthodes métier ─────────────────────────────────────────────────────
    // Encapsuler la logique dans l'entité = principe d'encapsulation POO

    public function estOuvert(): bool
    {
        return $this->statut === self::STATUT_OUVERT;
    }

    public function ouvrir(): void
    {
        $this->statut = self::STATUT_OUVERT;
    }

    public function fermer(): void
    {
        $this->statut = self::STATUT_FERME;
    }

    public function prendrEnCharge(): void
    {
        $this->statut = self::STATUT_EN_COURS;
    }
}
```

### Types de colonnes Doctrine les plus courants

| Type Doctrine | Type SQL | Utilisation |
|---------------|----------|-------------|
| `Types::INTEGER` | INT | Entier (id, compteur) |
| `Types::STRING` | VARCHAR(n) | Texte court (max 255) |
| `Types::TEXT` | TEXT | Texte long |
| `Types::BOOLEAN` | TINYINT(1) | Vrai/Faux |
| `Types::DATETIME_MUTABLE` | DATETIME | Date + heure |
| `Types::DATE_MUTABLE` | DATE | Date seule |
| `Types::FLOAT` | DOUBLE | Nombre décimal |
| `Types::DECIMAL` | DECIMAL(p,s) | Décimal précis (prix) |
| `Types::JSON` | JSON | Tableau/objet JSON |
| `Types::ARRAY` | LONGTEXT | Tableau PHP sérialisé |

---

## 7. Toutes les relations entre entités

### Pourquoi les relations ?

En base de données relationnelle, les tables sont liées entre elles. Doctrine permet d'exprimer ces liens directement dans le code PHP, sans écrire de SQL de jointure manuellement.

### Vue d'ensemble des 4 types de relations

| Relation | En français | Exemple concret |
|----------|-------------|-----------------|
| `ManyToOne` | **Plusieurs → Un** | Plusieurs tickets → un auteur |
| `OneToMany` | **Un → Plusieurs** | Un auteur → plusieurs tickets |
| `ManyToMany` | **Plusieurs ↔ Plusieurs** | Tickets ↔ Étiquettes |
| `OneToOne` | **Un ↔ Un** | Un ticket ↔ un rapport |

---

### 7.1 ManyToOne (Plusieurs vers Un) — le plus courant

**Définition** : Plusieurs entités A pointent vers **une seule** entité B.

**En français** : Plusieurs commandes appartiennent à un seul client. Plusieurs tickets ont un seul auteur.

**En SQL** : Une clé étrangère (`auteur_id`) dans la table `ticket` qui pointe vers `utilisateur.id`.

```
ticket (table)            utilisateur (table)
─────────────────         ──────────────────
id = 1                    id = 42
titre = "Bug login"  ──→  nom = "Alice"
auteur_id = 42

id = 2
titre = "Crash export" ─→ (même utilisateur id=42)
auteur_id = 42
```

```php
// ─── Dans l'entité Ticket (côté "Plusieurs") ──────────────────────────────
// C'est ici que vit la clé étrangère en BDD

#[ORM\ManyToOne(
    targetEntity: Utilisateur::class,  // vers quelle entité pointe cette relation ?
    inversedBy: 'tickets',             // nom de la propriété DANS Utilisateur (côté inverse)
    fetch: 'LAZY'                      // LAZY = chargé seulement quand on y accède (défaut)
                                       // EAGER = chargé immédiatement avec la requête principale
)]
#[ORM\JoinColumn(
    name: 'auteur_id',    // nom de la colonne FK dans la table ticket
    referencedColumnName: 'id',  // colonne référencée dans la table utilisateur
    nullable: true        // true = le ticket peut ne pas avoir d'auteur
)]
private ?Utilisateur $auteur = null;
```

```php
// ─── Dans l'entité Utilisateur (côté "Un" = côté inverse) ─────────────────
// Le côté inverse ne génère PAS de colonne en BDD, c'est juste pour naviguer

use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;

#[ORM\OneToMany(
    mappedBy: 'auteur',           // correspond au nom de la propriété DANS Ticket
    targetEntity: Ticket::class,
    cascade: ['persist'],         // persist cascade : si on sauvegarde l'utilisateur,
                                  // ses tickets sont aussi sauvegardés
    orphanRemoval: true           // si un ticket est retiré de la collection,
                                  // il est supprimé de la BDD automatiquement
)]
private Collection $tickets;

public function __construct()
{
    $this->tickets = new ArrayCollection();
}

/** @return Collection<int, Ticket> */
public function getTickets(): Collection
{
    return $this->tickets;
}

public function ajouterTicket(Ticket $ticket): static
{
    if (!$this->tickets->contains($ticket)) {
        $this->tickets->add($ticket);
        $ticket->setAuteur($this); // Synchronisation bidirectionnelle !
    }
    return $this;
}

public function retirerTicket(Ticket $ticket): static
{
    if ($this->tickets->removeElement($ticket)) {
        if ($ticket->getAuteur() === $this) {
            $ticket->setAuteur(null);
        }
    }
    return $this;
}
```

```php
// ─── Utilisation dans un service ──────────────────────────────────────────
$utilisateur = $this->utilisateurDepot->find(42);

// Accéder aux tickets de cet utilisateur (requête SQL déclenchée ici si LAZY)
foreach ($utilisateur->getTickets() as $ticket) {
    echo $ticket->getTitre();
}

// Associer un ticket à un utilisateur
$ticket->setAuteur($utilisateur);
$this->entityManager->flush();
```

---

### 7.2 ManyToMany (Plusieurs vers Plusieurs)

**Définition** : Plusieurs entités A sont liées à plusieurs entités B, et vice versa.

**En français** : Plusieurs tickets peuvent avoir plusieurs étiquettes. Une étiquette peut être appliquée à plusieurs tickets.

**En SQL** : Une **table de jointure** intermédiaire est créée automatiquement par Doctrine.

```
ticket                ticket_etiquette           etiquette
──────────────        ────────────────────       ──────────
id = 1          ──→   ticket_id=1, etiquette_id=10   id = 10, nom = "urgent"
                  ┐   ticket_id=1, etiquette_id=11
id = 2          ──┘   ticket_id=2, etiquette_id=10   id = 11, nom = "bug"
```

```php
// ─── Dans l'entité Ticket (côté propriétaire = owning side) ───────────────
// Le côté propriétaire est celui qui a @JoinTable

#[ORM\ManyToMany(
    targetEntity: Etiquette::class,
    inversedBy: 'tickets'   // nom de la propriété dans Etiquette
)]
#[ORM\JoinTable(
    name: 'ticket_etiquette',       // nom de la table de jointure
    joinColumns: [
        new ORM\JoinColumn(name: 'ticket_id', referencedColumnName: 'id')
    ],
    inverseJoinColumns: [
        new ORM\JoinColumn(name: 'etiquette_id', referencedColumnName: 'id')
    ]
)]
private Collection $etiquettes;

public function __construct()
{
    $this->etiquettes = new ArrayCollection();
}

/** @return Collection<int, Etiquette> */
public function getEtiquettes(): Collection
{
    return $this->etiquettes;
}

public function ajouterEtiquette(Etiquette $etiquette): static
{
    if (!$this->etiquettes->contains($etiquette)) {
        $this->etiquettes->add($etiquette);
    }
    return $this;
}

public function supprimerEtiquette(Etiquette $etiquette): static
{
    $this->etiquettes->removeElement($etiquette);
    return $this;
}
```

```php
// ─── Dans l'entité Etiquette (côté inverse) ───────────────────────────────

#[ORM\Entity]
class Etiquette
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 100)]
    private ?string $nom = null;

    // Côté inverse de la relation ManyToMany
    #[ORM\ManyToMany(
        targetEntity: Ticket::class,
        mappedBy: 'etiquettes'   // correspond à la propriété dans Ticket
    )]
    private Collection $tickets;

    public function __construct()
    {
        $this->tickets = new ArrayCollection();
    }

    // getters/setters classiques...
}
```

```php
// ─── Utilisation ──────────────────────────────────────────────────────────
$ticket   = $this->ticketDepot->find(1);
$urgente  = $this->etiquetteDepot->findOneBy(['nom' => 'urgent']);
$bugLabel = $this->etiquetteDepot->findOneBy(['nom' => 'bug']);

$ticket->ajouterEtiquette($urgente);
$ticket->ajouterEtiquette($bugLabel);
$this->entityManager->flush();
// Doctrine insère les lignes dans ticket_etiquette automatiquement
```

---

### 7.3 OneToOne (Un vers Un)

**Définition** : Une entité A est liée à **exactement une** entité B, et inversement.

**En français** : Un utilisateur a un seul profil. Un ticket a un seul rapport d'analyse.

**En SQL** : Une clé étrangère UNIQUE dans l'une des deux tables.

```
ticket                     rapport_analyse
──────────────             ──────────────────────
id = 1               ──→   id = 5, ticket_id = 1 (UNIQUE)
titre = "Bug login"
```

```php
// ─── Dans l'entité RapportAnalyse (côté propriétaire = celui qui a la FK) ─

#[ORM\Entity]
class RapportAnalyse
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: Types::TEXT, nullable: true)]
    private ?string $contenu = null;

    // Côté propriétaire (owning side) : la FK `ticket_id` est ici
    #[ORM\OneToOne(
        targetEntity: Ticket::class,
        inversedBy: 'rapport'  // nom de la propriété dans Ticket
    )]
    #[ORM\JoinColumn(nullable: false)]
    private ?Ticket $ticket = null;

    public function getTicket(): ?Ticket { return $this->ticket; }
    public function setTicket(?Ticket $ticket): static
    {
        $this->ticket = $ticket;
        return $this;
    }

    public function getContenu(): ?string { return $this->contenu; }
    public function setContenu(?string $contenu): static
    {
        $this->contenu = $contenu;
        return $this;
    }
}
```

```php
// ─── Dans l'entité Ticket (côté inverse) ──────────────────────────────────

// mappedBy = nom de la propriété dans RapportAnalyse qui pointe vers Ticket
// cascade: ['persist', 'remove'] = si on sauvegarde/supprime le ticket, idem pour le rapport
#[ORM\OneToOne(
    targetEntity: RapportAnalyse::class,
    mappedBy: 'ticket',
    cascade: ['persist', 'remove']
)]
private ?RapportAnalyse $rapport = null;

public function getRapport(): ?RapportAnalyse { return $this->rapport; }
public function setRapport(?RapportAnalyse $rapport): static
{
    // Synchronisation : mettre à jour les deux côtés
    if ($rapport !== null && $rapport->getTicket() !== $this) {
        $rapport->setTicket($this);
    }
    $this->rapport = $rapport;
    return $this;
}
```

```php
// ─── Utilisation ──────────────────────────────────────────────────────────
$ticket  = $this->ticketDepot->find(1);
$rapport = new RapportAnalyse();
$rapport->setContenu('Analyse : problème identifié dans le module login.');

$ticket->setRapport($rapport); // Doctrine liera automatiquement ticket_id dans rapport_analyse
$this->entityManager->flush();
```

---

### 7.4 Résumé visuel des relations

```
                    Relation               FK en BDD
─────────────────────────────────────────────────────────────────────
Ticket → Utilisateur    ManyToOne        ticket.auteur_id
Utilisateur → Tickets   OneToMany        (inverse, pas de nouvelle colonne)
Ticket ↔ Etiquette      ManyToMany       table ticket_etiquette (créée auto)
Ticket ↔ Rapport        OneToOne         rapport_analyse.ticket_id
```

### 7.5 Cascade et Orphan Removal

```php
// cascade: ['persist']
// → Si on persiste le parent, les enfants sont aussi persistés

// cascade: ['remove']
// → Si on supprime le parent, les enfants sont aussi supprimés

// cascade: ['persist', 'remove'] = les deux

// orphanRemoval: true
// → Si un enfant est retiré de la collection, il est supprimé de la BDD
// Exemple : si tu fais $utilisateur->retirerTicket($t), le ticket est DELETE de la BDD

#[ORM\OneToMany(
    mappedBy: 'auteur',
    targetEntity: Ticket::class,
    cascade: ['persist', 'remove'],
    orphanRemoval: true
)]
private Collection $tickets;
```

### 7.6 LAZY vs EAGER Fetch

```php
// LAZY (par défaut) — requête SQL déclenchée SEULEMENT quand tu accèdes à la propriété
// Avantage : pas de requête inutile si tu n'as pas besoin de la relation
#[ORM\ManyToOne(fetch: 'LAZY')]
private ?Utilisateur $auteur = null;

// EAGER — la relation est chargée en même temps que l'entité principale (JOIN)
// Avantage : une seule requête SQL. Inconvénient : charge toujours tout.
#[ORM\ManyToOne(fetch: 'EAGER')]
private ?Utilisateur $auteur = null;

// Recommandation : garder LAZY (défaut) et utiliser des JOIN explicites
// dans le Repository quand tu en as besoin (QueryBuilder)
```

---

## 8. Les Callbacks (Lifecycle Callbacks)

### Qu'est-ce qu'un Lifecycle Callback ?

Un **Lifecycle Callback** est une méthode de l'entité appelée **automatiquement** par Doctrine à un moment précis du cycle de vie de l'objet (création, modification, suppression).

**Pré-requis** : la classe doit avoir l'attribut `#[ORM\HasLifecycleCallbacks]`.

### Tous les Callbacks disponibles

| Callback | Moment d'exécution | Cas d'usage |
|----------|-------------------|-------------|
| `#[ORM\PrePersist]` | Avant l'INSERT SQL | Initialiser `creeLe` |
| `#[ORM\PostPersist]` | Après l'INSERT SQL | Envoyer un email de confirmation |
| `#[ORM\PreUpdate]` | Avant l'UPDATE SQL | Mettre à jour `modifieLe` |
| `#[ORM\PostUpdate]` | Après l'UPDATE SQL | Logger la modification |
| `#[ORM\PreRemove]` | Avant le DELETE SQL | Nettoyage, archivage |
| `#[ORM\PostRemove]` | Après le DELETE SQL | Libérer des ressources |
| `#[ORM\PostLoad]` | Après le chargement depuis BDD | Recalcul de valeurs dérivées |

### Exemple complet dans l'entité Ticket

```php
#[ORM\Entity(repositoryClass: TicketRepository::class)]
#[ORM\HasLifecycleCallbacks] // ← OBLIGATOIRE pour activer les callbacks
class Ticket
{
    #[ORM\Column(type: Types::DATETIME_MUTABLE, nullable: true)]
    private ?\DateTimeInterface $creeLe = null;

    #[ORM\Column(type: Types::DATETIME_MUTABLE, nullable: true)]
    private ?\DateTimeInterface $modifieLe = null;

    #[ORM\Column(type: Types::INTEGER)]
    private int $nombreModifications = 0;

    /**
     * PrePersist : appelé juste AVANT l'INSERT SQL.
     * Attention : $this->identifiant est encore null ici.
     */
    #[ORM\PrePersist]
    public function auMomentDeLaCreation(): void
    {
        $this->creeLe = new \DateTime();
        // Initialiser le statut si non défini
        if ($this->statut === '') {
            $this->statut = self::STATUT_OUVERT;
        }
    }

    /**
     * PostPersist : appelé APRÈS l'INSERT SQL.
     * $this->identifiant est maintenant disponible.
     */
    #[ORM\PostPersist]
    public function apresLaCreation(): void
    {
        // Ici : envoyer une notification, logger l'ID, etc.
        // Attention : ne pas appeler flush() ici (boucle infinie possible)
    }

    /**
     * PreUpdate : appelé juste AVANT l'UPDATE SQL.
     */
    #[ORM\PreUpdate]
    public function auMomentDeLaModification(): void
    {
        $this->modifieLe    = new \DateTime();
        $this->nombreModifications++;
    }

    /**
     * PostLoad : appelé après que Doctrine a chargé l'entité depuis la BDD.
     * Utile pour recalculer des valeurs dérivées.
     */
    #[ORM\PostLoad]
    public function apresLeChargement(): void
    {
        // Exemple : recalculer un résumé, décoder des données, etc.
    }

    /**
     * PreRemove : appelé avant la suppression.
     * Utile pour archiver les données avant de les supprimer.
     */
    #[ORM\PreRemove]
    public function avantLaSuppression(): void
    {
        // Exemple : sauvegarder dans une table d'archives
    }
}
```

> ⚠️ **Attention** : Dans un Lifecycle Callback, ne pas injecter de services. Si tu as besoin d'un service (EmailService, LoggerService), utilise plutôt un **Event Listener** Doctrine (`prePersist`, etc.) ou un **Event Subscriber**.

---

## 9. EntityManager et Repository

### L'EntityManager

L'**EntityManager** est le cœur de Doctrine. C'est lui qui gère toutes les interactions avec la base de données.

**Analogie** : L'EntityManager est comme un chef d'orchestre. Il sait quelles entités ont été modifiées, lesquelles doivent être insérées, lesquelles supprimées, et exécute tout en une seule transaction quand tu appelles `flush()`.

```php
// Injection via le constructeur (bonne pratique Symfony)
class GestionnaireTicket
{
    public function __construct(
        private readonly EntityManagerInterface $entityManager,
        private readonly TicketRepository $ticketDepot
    ) {}

    // ─── Créer et sauvegarder un ticket ───────────────────────────────────
    public function creer(string $titre, string $statut = Ticket::STATUT_OUVERT): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($titre);
        $ticket->setStatut($statut);

        // persist() : Doctrine commence à "suivre" cet objet
        // Aucune requête SQL n'est exécutée ici !
        $this->entityManager->persist($ticket);

        // flush() : Doctrine exécute TOUTES les requêtes SQL en attente
        // (INSERT, UPDATE, DELETE) dans une transaction
        $this->entityManager->flush();

        // Maintenant $ticket->getIdentifiant() retourne l'ID inséré en BDD
        return $ticket;
    }

    // ─── Modifier un ticket ────────────────────────────────────────────────
    public function changerStatut(int $identifiant, string $nouveauStatut): void
    {
        $ticket = $this->ticketDepot->find($identifiant);

        if ($ticket === null) {
            throw new \InvalidArgumentException("Ticket #{$identifiant} introuvable.");
        }

        $ticket->setStatut($nouveauStatut);
        // Pas besoin de persist() pour une entité déjà en BDD !
        // Doctrine détecte automatiquement les changements (Unit of Work)
        $this->entityManager->flush(); // → exécute UPDATE ticket SET statut=? WHERE id=?
    }

    // ─── Supprimer un ticket ───────────────────────────────────────────────
    public function supprimer(Ticket $ticket): void
    {
        $this->entityManager->remove($ticket); // marque pour suppression
        $this->entityManager->flush();          // exécute DELETE
    }

    // ─── Opérations groupées (batch) ──────────────────────────────────────
    public function fermerTousLesTicketsOuverts(): void
    {
        $ticketsOuverts = $this->ticketDepot->trouverParStatut(Ticket::STATUT_OUVERT);

        foreach ($ticketsOuverts as $ticket) {
            $ticket->fermer();
            // PAS de flush dans la boucle ! (→ N requêtes SQL = très lent)
        }

        $this->entityManager->flush(); // → Une seule transaction pour tout
    }
}
```

### Le Repository

Un **Repository** est une classe dédiée à la **récupération des données**. Il centralise toutes tes requêtes pour une entité donnée.

**Principe** : Si tu veux interroger la BDD pour récupérer des tickets, tu passes TOUJOURS par le `TicketRepository`, jamais directement par l'EntityManager dans un contrôleur ou service.

```php
<?php

declare(strict_types=1);

namespace App\Repository;

use App\Entity\Ticket;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

/**
 * ServiceEntityRepository<Ticket> fournit les méthodes de base :
 * - find($id)           : trouve par ID
 * - findAll()           : tous les enregistrements
 * - findBy([...])       : filtre par critères
 * - findOneBy([...])    : un seul résultat par critères
 * - count([...])        : compte les résultats
 *
 * @extends ServiceEntityRepository<Ticket>
 */
class TicketRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registre)
    {
        parent::__construct($registre, Ticket::class);
    }

    // ─── Méthodes de base héritées (exemples d'utilisation) ───────────────

    // $depot->find(5)                                    → SELECT * WHERE id=5
    // $depot->findAll()                                  → SELECT * FROM ticket
    // $depot->findBy(['statut' => 'ouvert'])             → SELECT * WHERE statut='ouvert'
    // $depot->findOneBy(['titre' => 'Bug login'])        → SELECT * WHERE titre='Bug login' LIMIT 1
    // $depot->count(['statut' => 'ouvert'])              → SELECT COUNT(*) WHERE statut='ouvert'

    // ─── Méthodes personnalisées (QueryBuilder) ────────────────────────────

    /**
     * Trouve tous les tickets ouverts, triés par date de création (plus récent d'abord).
     *
     * @return Ticket[]
     */
    public function trouverLesTicketsOuverts(): array
    {
        return $this->createQueryBuilder('t')  // 't' = alias pour "ticket"
            ->where('t.statut = :statut')
            ->setParameter('statut', Ticket::STATUT_OUVERT)
            ->orderBy('t.creeLe', 'DESC')
            ->getQuery()
            ->getResult();
    }

    /**
     * Trouve les tickets d'un auteur spécifique.
     *
     * @return Ticket[]
     */
    public function trouverParAuteur(int $auteurIdentifiant): array
    {
        return $this->createQueryBuilder('t')
            ->innerJoin('t.auteur', 'a')         // JOIN sur la relation
            ->addSelect('a')                      // inclure l'auteur dans le résultat (optimisation)
            ->where('a.identifiant = :auteurId')
            ->setParameter('auteurId', $auteurIdentifiant)
            ->orderBy('t.creeLe', 'DESC')
            ->getQuery()
            ->getResult();
    }

    /**
     * Recherche textuelle dans le titre et la description.
     *
     * @return Ticket[]
     */
    public function rechercherParMotCle(string $motCle): array
    {
        $terme = '%' . $motCle . '%'; // % = wildcard SQL pour LIKE

        return $this->createQueryBuilder('t')
            ->where('t.titre LIKE :terme')
            ->orWhere('t.description LIKE :terme')
            ->setParameter('terme', $terme)
            ->orderBy('t.creeLe', 'DESC')
            ->getQuery()
            ->getResult();
    }

    /**
     * Trouve un ticket par ID avec son auteur chargé (évite le problème N+1).
     */
    public function trouverAvecAuteur(int $identifiant): ?Ticket
    {
        return $this->createQueryBuilder('t')
            ->leftJoin('t.auteur', 'a')
            ->addSelect('a')
            ->where('t.identifiant = :id')
            ->setParameter('id', $identifiant)
            ->getQuery()
            ->getOneOrNullResult(); // null si non trouvé, exception si plusieurs résultats
    }

    /**
     * Requête DQL (Doctrine Query Language) — alternative au QueryBuilder.
     * DQL ressemble à SQL mais travaille sur des entités PHP, pas des tables.
     *
     * @return Ticket[]
     */
    public function trouverParStatutEnDQL(string $statut): array
    {
        return $this->getEntityManager()
            ->createQuery(
                'SELECT t FROM App\Entity\Ticket t
                 WHERE t.statut = :statut
                 ORDER BY t.creeLe DESC'
            )
            ->setParameter('statut', $statut)
            ->getResult();
    }

    /**
     * Pagination : récupérer une page de tickets.
     *
     * @return Ticket[]
     */
    public function trouverParPage(int $page = 1, int $parPage = 10): array
    {
        return $this->createQueryBuilder('t')
            ->orderBy('t.creeLe', 'DESC')
            ->setFirstResult(($page - 1) * $parPage) // OFFSET
            ->setMaxResults($parPage)                  // LIMIT
            ->getQuery()
            ->getResult();
    }
}
```

---

## 10. Les migrations Doctrine

### Qu'est-ce qu'une migration ?

Une **migration** est un fichier PHP généré automatiquement par Doctrine qui contient les instructions SQL pour faire évoluer ta base de données (créer des tables, ajouter des colonnes, etc.).

**Principe** : Tu modifies tes entités PHP → Doctrine génère le SQL → Tu exécutes les migrations.

```bash
# ─── 1. Générer une migration ──────────────────────────────────────────────
# Doctrine compare tes entités avec la BDD actuelle et génère les différences SQL
php bin/console make:migration

# ─── 2. Voir le SQL qui sera exécuté ──────────────────────────────────────
php bin/console doctrine:migrations:status

# ─── 3. Exécuter les migrations en attente ────────────────────────────────
php bin/console doctrine:migrations:migrate

# ─── 4. Revenir en arrière (rollback) ────────────────────────────────────
php bin/console doctrine:migrations:migrate prev

# ─── 5. Aller à une migration spécifique ──────────────────────────────────
php bin/console doctrine:migrations:migrate 'DoctrineMigrations\Version20250101000000'

# ─── Alternative : mettre à jour la BDD directement (développement seulement)
# JAMAIS en production ! Cela peut perdre des données.
php bin/console doctrine:schema:update --force
```

### Exemple de fichier de migration généré

```php
// migrations/Version20250626142000.php
declare(strict_types=1);

namespace DoctrineMigrations;

use Doctrine\DBAL\Schema\Schema;
use Doctrine\Migrations\AbstractMigration;

final class Version20250626142000 extends AbstractMigration
{
    public function getDescription(): string
    {
        return 'Création de la table ticket avec tous ses champs.';
    }

    // up() : ce qui est fait quand on applique la migration
    public function up(Schema $schema): void
    {
        $this->addSql('CREATE TABLE ticket (
            id INT AUTO_INCREMENT NOT NULL,
            auteur_id INT DEFAULT NULL,
            titre VARCHAR(255) NOT NULL,
            statut VARCHAR(50) NOT NULL,
            description LONGTEXT DEFAULT NULL,
            cree_le DATETIME DEFAULT NULL,
            modifie_le DATETIME DEFAULT NULL,
            PRIMARY KEY(id),
            INDEX IDX_97A0ADA360BB6FE6 (auteur_id),
            CONSTRAINT FK_ticket_auteur FOREIGN KEY (auteur_id) REFERENCES utilisateur (id) ON DELETE SET NULL
        ) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci ENGINE = InnoDB');
    }

    // down() : ce qui est fait quand on revient en arrière (rollback)
    public function down(Schema $schema): void
    {
        $this->addSql('DROP TABLE ticket');
    }
}
```

---

## 11. Le CRUD Symfony

### Générer un CRUD complet

```bash
# Génère automatiquement : contrôleur + templates + formulaire pour l'entité Ticket
php bin/console make:crud Ticket
```

Cela crée :
- `src/Controller/TicketController.php` (index, new, show, edit, delete)
- `src/Form/TicketType.php`
- `templates/ticket/index.html.twig`
- `templates/ticket/new.html.twig`
- `templates/ticket/edit.html.twig`
- `templates/ticket/show.html.twig`
- `templates/ticket/_delete_form.html.twig`

### Le contrôleur CRUD — adapté avec les bonnes pratiques

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\DTO\CreerTicketDTO;
use App\Entity\Ticket;
use App\Form\TicketType;
use App\Service\GestionnaireTicket;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

/**
 * TicketControleur — gère les routes liées aux tickets.
 *
 * AbstractController fournit des raccourcis utiles :
 *   $this->render()           → génère une réponse HTML via Twig
 *   $this->redirectToRoute()  → redirige vers une route nommée
 *   $this->addFlash()         → ajoute un message flash (succès, erreur)
 *   $this->denyAccessUnlessGranted() → vérifie les permissions
 *   $this->getUser()          → retourne l'utilisateur connecté
 */
#[Route('/ticket')]
class TicketControleur extends AbstractController
{
    public function __construct(
        private readonly GestionnaireTicket $gestionnaireTicket
    ) {}

    /**
     * Liste tous les tickets.
     * GET /ticket/
     */
    #[Route('/', name: 'ticket_liste', methods: ['GET'])]
    public function liste(): Response
    {
        $tickets = $this->gestionnaireTicket->obtenirTous();

        return $this->render('ticket/liste.html.twig', [
            'tickets' => $tickets,
        ]);
    }

    /**
     * Crée un nouveau ticket (affichage formulaire + traitement).
     * GET  /ticket/nouveau → affiche le formulaire
     * POST /ticket/nouveau → traite le formulaire
     */
    #[Route('/nouveau', name: 'ticket_nouveau', methods: ['GET', 'POST'])]
    public function nouveau(Request $requete): Response
    {
        $dto  = new CreerTicketDTO();
        $form = $this->createForm(TicketType::class, $dto);
        $form->handleRequest($requete); // analyse la requête POST

        if ($form->isSubmitted() && $form->isValid()) {
            $ticket = $this->gestionnaireTicket->creerDepuisDTO($dto);
            $this->addFlash('success', 'Ticket créé avec succès !');
            return $this->redirectToRoute('ticket_voir', [
                'id' => $ticket->getIdentifiant()
            ]);
        }

        return $this->render('ticket/nouveau.html.twig', [
            'form' => $form,
        ]);
    }

    /**
     * Affiche un ticket.
     * GET /ticket/{id}
     *
     * ParamConverter : Symfony convertit automatiquement l'ID en entité Ticket
     */
    #[Route('/{id}', name: 'ticket_voir', methods: ['GET'])]
    public function voir(Ticket $ticket): Response
    {
        return $this->render('ticket/voir.html.twig', [
            'ticket' => $ticket,
        ]);
    }

    /**
     * Modifie un ticket existant.
     * GET  /ticket/{id}/modifier → affiche le formulaire prérempli
     * POST /ticket/{id}/modifier → traite les modifications
     */
    #[Route('/{id}/modifier', name: 'ticket_modifier', methods: ['GET', 'POST'])]
    public function modifier(Request $requete, Ticket $ticket): Response
    {
        $form = $this->createForm(TicketType::class, $ticket);
        $form->handleRequest($requete);

        if ($form->isSubmitted() && $form->isValid()) {
            $this->gestionnaireTicket->sauvegarder($ticket);
            $this->addFlash('success', 'Ticket modifié avec succès !');
            return $this->redirectToRoute('ticket_voir', [
                'id' => $ticket->getIdentifiant()
            ]);
        }

        return $this->render('ticket/modifier.html.twig', [
            'ticket' => $ticket,
            'form'   => $form,
        ]);
    }

    /**
     * Supprime un ticket.
     * POST /ticket/{id}/supprimer (avec token CSRF)
     */
    #[Route('/{id}/supprimer', name: 'ticket_supprimer', methods: ['POST'])]
    public function supprimer(Request $requete, Ticket $ticket): Response
    {
        // Vérification du token CSRF pour éviter les suppressions malveillantes
        if ($this->isCsrfTokenValid('supprimer' . $ticket->getIdentifiant(), $requete->request->get('_token'))) {
            $this->gestionnaireTicket->supprimer($ticket);
            $this->addFlash('success', 'Ticket supprimé.');
        }

        return $this->redirectToRoute('ticket_liste');
    }
}
```

---

## 12. Les formulaires Symfony

### Qu'est-ce qu'un formulaire Symfony ?

Un formulaire Symfony est une classe PHP qui définit :
1. Quels champs afficher
2. Comment les valider
3. Vers quelle entité/DTO les données seront mappées

```bash
# Générer un formulaire
php bin/console make:form TicketType
```

```php
<?php

declare(strict_types=1);

namespace App\Form;

use App\Entity\Ticket;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\ChoiceType;
use Symfony\Component\Form\Extension\Core\Type\SubmitType;
use Symfony\Component\Form\Extension\Core\Type\TextareaType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;
use Symfony\Component\Validator\Constraints as Assert;

class TicketType extends AbstractType
{
    /**
     * buildForm() : construit la liste des champs du formulaire.
     */
    public function buildForm(FormBuilderInterface $constructeur, array $options): void
    {
        $constructeur
            ->add('titre', TextType::class, [
                'label'       => 'Titre du ticket',
                'required'    => true,
                'attr'        => ['placeholder' => 'Ex: Bug sur la page de connexion'],
                'constraints' => [
                    new Assert\NotBlank(['message' => 'Le titre est obligatoire.']),
                    new Assert\Length(['min' => 3, 'max' => 255]),
                ],
            ])
            ->add('description', TextareaType::class, [
                'label'    => 'Description détaillée',
                'required' => false,
                'attr'     => ['rows' => 5],
            ])
            ->add('statut', ChoiceType::class, [
                'label'   => 'Statut',
                'choices' => [
                    'Ouvert'    => Ticket::STATUT_OUVERT,
                    'En cours'  => Ticket::STATUT_EN_COURS,
                    'Fermé'     => Ticket::STATUT_FERME,
                ],
            ])
            ->add('valider', SubmitType::class, [
                'label' => 'Enregistrer',
                'attr'  => ['class' => 'btn btn-primary'],
            ]);
    }

    /**
     * configureOptions() : lie le formulaire à une entité ou un DTO.
     * data_class : Symfony mappe automatiquement les champs du formulaire
     *              sur les propriétés de cette classe.
     */
    public function configureOptions(OptionsResolver $resolveur): void
    {
        $resolveur->setDefaults([
            'data_class' => Ticket::class, // ou CreerTicketDTO::class
            'csrf_protection' => true,     // protection CSRF activée par défaut
        ]);
    }
}
```

### Rendu du formulaire dans Twig

```twig
{# templates/ticket/nouveau.html.twig #}
{% extends 'base.html.twig' %}

{% block title %}Nouveau ticket{% endblock %}

{% block body %}
    <h1>Créer un ticket</h1>

    {{ form_start(form) }}
        {{ form_errors(form) }}             {# Affiche les erreurs globales #}
        
        {{ form_row(form.titre) }}          {# label + champ + erreurs #}
        {{ form_row(form.description) }}
        {{ form_row(form.statut) }}
        
        {{ form_widget(form.valider) }}     {# bouton submit #}
    {{ form_end(form) }}
{% endblock %}
```

---

## 13. Les DTO (Data Transfer Object)

### Qu'est-ce qu'un DTO ?

Un **DTO** (Objet de Transfert de Données) est une classe simple qui sert de "conteneur" pour transporter des données d'une couche à une autre, sans la logique métier de l'entité.

**Pourquoi ?**
- Éviter d'exposer directement l'entité à l'extérieur (API, formulaire)
- Valider les données d'entrée indépendamment de l'entité
- Avoir des représentations différentes selon le contexte (création ≠ modification ≠ affichage)

```
Requête HTTP
    ↓
DTO (valide et transporte les données)
    ↓
Service (crée/modifie l'entité à partir du DTO)
    ↓
Entité (persistée en BDD)
```

### DTO de création

```php
<?php

declare(strict_types=1);

namespace App\DTO;

use Symfony\Component\Validator\Constraints as Assert;

/**
 * CreerTicketDTO — données nécessaires pour créer un nouveau ticket.
 *
 * Ce n'est PAS une entité Doctrine. Pas d'attribut ORM ici.
 * C'est un simple objet PHP avec des contraintes de validation.
 */
final class CreerTicketDTO
{
    #[Assert\NotBlank(message: 'Le titre est obligatoire.')]
    #[Assert\Length(min: 3, max: 255)]
    public string $titre = '';

    #[Assert\Length(max: 5000)]
    public ?string $description = null;

    // Pas de champ 'statut' ici : à la création, le statut est toujours 'ouvert'
    // Le service s'en charge → séparation des responsabilités
}
```

### DTO de modification

```php
<?php

declare(strict_types=1);

namespace App\DTO;

use App\Entity\Ticket;
use Symfony\Component\Validator\Constraints as Assert;

/**
 * ModifierTicketDTO — données autorisées pour modifier un ticket existant.
 *
 * Différent du DTO de création : on peut changer le statut ici.
 */
final class ModifierTicketDTO
{
    #[Assert\NotBlank]
    #[Assert\Length(min: 3, max: 255)]
    public string $titre = '';

    public ?string $description = null;

    #[Assert\Choice(choices: [Ticket::STATUT_OUVERT, Ticket::STATUT_EN_COURS, Ticket::STATUT_FERME])]
    public string $statut = Ticket::STATUT_OUVERT;

    /**
     * Méthode factory : crée un DTO à partir d'une entité existante.
     * Pratique pour préremplir un formulaire de modification.
     */
    public static function depuisEntite(Ticket $ticket): self
    {
        $dto              = new self();
        $dto->titre       = $ticket->getTitre() ?? '';
        $dto->description = $ticket->getDescription();
        $dto->statut      = $ticket->getStatut();
        return $dto;
    }
}
```

### Utilisation du DTO dans le Service

```php
class GestionnaireTicket
{
    public function creerDepuisDTO(CreerTicketDTO $dto): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($dto->titre);
        $ticket->setDescription($dto->description);
        // Le statut 'ouvert' est géré par le PrePersist callback

        $this->entityManager->persist($ticket);
        $this->entityManager->flush();

        return $ticket;
    }

    public function modifierDepuisDTO(Ticket $ticket, ModifierTicketDTO $dto): Ticket
    {
        $ticket->setTitre($dto->titre);
        $ticket->setDescription($dto->description);
        $ticket->setStatut($dto->statut);

        $this->entityManager->flush();
        return $ticket;
    }
}
```

---

## 14. Les Services et l'injection de dépendances

### Qu'est-ce qu'un Service ?

Un **Service** est une classe PHP qui encapsule de la **logique métier réutilisable**. Elle ne s'occupe pas d'affichage (HTML) ni de gestion des requêtes HTTP. C'est le "cerveau" de ton application.

**Exemples de services** : `GestionnaireTicket`, `NotificateurEmail`, `GenerateurRapport`

### Qu'est-ce que l'injection de dépendances ?

L'**injection de dépendances** (DI) est un principe qui consiste à fournir à une classe ses dépendances depuis l'extérieur, plutôt que de les créer elle-même.

Symfony possède un **conteneur de services** (Service Container) qui gère automatiquement la création et l'injection des dépendances.

```php
<?php

declare(strict_types=1);

namespace App\Service;

use App\DTO\CreerTicketDTO;
use App\DTO\ModifierTicketDTO;
use App\Entity\Ticket;
use App\Repository\TicketRepository;
use Doctrine\ORM\EntityManagerInterface;
use Psr\Log\LoggerInterface;

/**
 * GestionnaireTicket — service de gestion des tickets.
 *
 * Symfony injecte automatiquement les dépendances dans le constructeur
 * grâce au mécanisme d'autowiring (config/services.yaml : autowire: true).
 *
 * Tu n'as JAMAIS besoin d'instancier ce service toi-même avec `new`.
 */
final class GestionnaireTicket
{
    /**
     * Le constructeur utilise la promotion de propriétés PHP 8.
     * `private readonly` = propriété privée, non modifiable après injection.
     */
    public function __construct(
        private readonly EntityManagerInterface $entityManager,  // géré par Symfony
        private readonly TicketRepository $ticketDepot,           // géré par Symfony
        private readonly LoggerInterface $journal                 // géré par Symfony
    ) {}

    /**
     * Crée un ticket à partir d'un DTO validé.
     */
    public function creerDepuisDTO(CreerTicketDTO $dto): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($dto->titre);
        $ticket->setDescription($dto->description);

        $this->entityManager->persist($ticket);
        $this->entityManager->flush();

        $this->journal->info('Ticket créé', [
            'id'    => $ticket->getIdentifiant(),
            'titre' => $ticket->getTitre(),
        ]);

        return $ticket;
    }

    /**
     * Modifie un ticket à partir d'un DTO.
     */
    public function modifierDepuisDTO(Ticket $ticket, ModifierTicketDTO $dto): Ticket
    {
        $ticket->setTitre($dto->titre);
        $ticket->setDescription($dto->description);
        $ticket->setStatut($dto->statut);

        $this->entityManager->flush();
        return $ticket;
    }

    /**
     * Supprime un ticket.
     */
    public function supprimer(Ticket $ticket): void
    {
        $identifiant = $ticket->getIdentifiant();
        $this->entityManager->remove($ticket);
        $this->entityManager->flush();
        $this->journal->info("Ticket #{$identifiant} supprimé.");
    }

    /**
     * Récupère tous les tickets.
     *
     * @return Ticket[]
     */
    public function obtenirTous(): array
    {
        return $this->ticketDepot->findAll();
    }

    /**
     * Sauvegarder les modifications d'un ticket (déjà géré).
     */
    public function sauvegarder(Ticket $ticket): void
    {
        $this->entityManager->flush();
    }
}
```

### Configuration des services (config/services.yaml)

```yaml
# config/services.yaml
services:
    # Configuration par défaut : autowiring et autoconfiguration activés
    _defaults:
        autowire: true      # Symfony injecte automatiquement les dépendances
        autoconfigure: true # Symfony configure automatiquement les services (Event Listeners, etc.)

    # Charge toutes les classes dans src/ comme services
    App\:
        resource: '../src/'
        exclude:
            - '../src/DependencyInjection/'
            - '../src/Entity/'          # Les entités ne sont PAS des services
            - '../src/Kernel.php'

    # Exemple : définir une constante injectable
    # App\Service\GestionnaireTicket:
    #     arguments:
    #         $nombreMaxTickets: '%env(int:MAX_TICKETS)%'
```

---

## 15. Les Fixtures

### Qu'est-ce que les Fixtures ?

Les **Fixtures** sont des données de test insérées en base de données. Elles sont indispensables pour développer et tester sans avoir à créer les données manuellement.

```bash
# Installer le bundle de fixtures
composer require --dev doctrine/doctrine-fixtures-bundle

# Installer Faker pour générer des données réalistes
composer require --dev fakerphp/faker
```

```bash
# Charger les fixtures (efface et recrée les données)
php bin/console doctrine:fixtures:load

# Ajouter sans effacer les données existantes
php bin/console doctrine:fixtures:load --append
```

```php
<?php

declare(strict_types=1);

namespace App\DataFixtures;

use App\Entity\Ticket;
use App\Entity\Utilisateur;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;
use Faker\Factory as FakerFactory;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

/**
 * TicketFixtures — insère des données de test réalistes.
 *
 * La classe étend Fixture et implémente la méthode load().
 */
class TicketFixtures extends Fixture
{
    public function __construct(
        private readonly UserPasswordHasherInterface $hacheurMotDePasse
    ) {}

    public function load(ObjectManager $gestionnaire): void
    {
        $faker = FakerFactory::create('fr_FR'); // données en français

        // ─── Créer des utilisateurs ────────────────────────────────────────
        $utilisateurs = [];
        for ($i = 0; $i < 5; $i++) {
            $utilisateur = new Utilisateur();
            $utilisateur->setEmail($faker->unique()->safeEmail());
            $utilisateur->setNom($faker->lastName());
            $utilisateur->setPrenom($faker->firstName());

            // Hacher le mot de passe avant de le stocker
            $motDePasseHache = $this->hacheurMotDePasse->hashPassword(
                $utilisateur,
                'motdepasse123'
            );
            $utilisateur->setPassword($motDePasseHache);

            $gestionnaire->persist($utilisateur);
            $utilisateurs[] = $utilisateur;
        }

        // ─── Créer des tickets ─────────────────────────────────────────────
        $statuts = [Ticket::STATUT_OUVERT, Ticket::STATUT_EN_COURS, Ticket::STATUT_FERME];

        for ($i = 0; $i < 20; $i++) {
            $ticket = new Ticket();
            $ticket->setTitre($faker->sentence(rand(3, 8)));
            $ticket->setDescription($faker->optional(0.7)->paragraph(3)); // 70% de chance d'avoir une description
            $ticket->setStatut($statuts[array_rand($statuts)]);

            // Associer à un auteur aléatoire
            $auteurAleatoire = $utilisateurs[array_rand($utilisateurs)];
            $ticket->setAuteur($auteurAleatoire);

            $gestionnaire->persist($ticket);
        }

        // ─── Une seule requête SQL pour tout sauvegarder ───────────────────
        $gestionnaire->flush();
    }
}
```

---

## 16. La sécurité et l'authentification

### Concept général

Symfony gère la sécurité via **`config/packages/security.yaml`**. Le système repose sur :
- Un **Provider** : comment trouver l'utilisateur (en BDD)
- Un **Firewall** : quelles routes sont protégées et comment s'authentifier
- Des **Rôles** : ce que l'utilisateur peut faire (ROLE_USER, ROLE_ADMIN)

### Créer l'entité Utilisateur

```bash
php bin/console make:user
# → Nom de la classe : Utilisateur
# → Stockage en BDD ? oui
# → Propriété unique pour l'identifiant : email
# → Hacher le mot de passe ? oui
```

Cela génère l'entité `Utilisateur` qui implémente `UserInterface` et `PasswordAuthenticatedUserInterface`.

```php
<?php

namespace App\Entity;

use App\Repository\UtilisateurRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;

#[ORM\Entity(repositoryClass: UtilisateurRepository::class)]
#[ORM\Table(name: 'utilisateur')]
#[UniqueEntity(fields: ['email'], message: 'Cet email est déjà utilisé.')]
class Utilisateur implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 180, unique: true)]
    private ?string $email = null;

    #[ORM\Column]
    private array $roles = [];

    #[ORM\Column]
    private ?string $password = null;

    #[ORM\Column(length: 100)]
    private ?string $nom = null;

    #[ORM\Column(length: 100)]
    private ?string $prenom = null;

    // UserInterface oblige à implémenter :
    public function getRoles(): array
    {
        $roles   = $this->roles;
        $roles[] = 'ROLE_USER'; // Chaque utilisateur a au moins ROLE_USER
        return array_unique($roles);
    }

    public function getPassword(): string { return $this->password; }
    public function eraseCredentials(): void { /* Vider les données sensibles temporaires */ }
    public function getUserIdentifier(): string { return (string) $this->email; }

    // Getters/Setters classiques...
    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getEmail(): ?string { return $this->email; }
    public function setEmail(string $email): static { $this->email = $email; return $this; }
    public function setRoles(array $roles): static { $this->roles = $roles; return $this; }
    public function setPassword(string $password): static { $this->password = $password; return $this; }
    public function getNom(): ?string { return $this->nom; }
    public function setNom(string $nom): static { $this->nom = $nom; return $this; }
    public function getPrenom(): ?string { return $this->prenom; }
    public function setPrenom(string $prenom): static { $this->prenom = $prenom; return $this; }
}
```

### Configurer la sécurité

```yaml
# config/packages/security.yaml
security:
    # Algorithme de hachage des mots de passe
    password_hashers:
        App\Entity\Utilisateur:
            algorithm: auto  # bcrypt par défaut, recommandé

    # Provider : comment Symfony trouve l'utilisateur
    providers:
        utilisateurs_en_bdd:
            entity:
                class: App\Entity\Utilisateur
                property: email  # Connexion par email

    firewalls:
        # Zone publique : pas d'authentification requise
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false

        # Zone principale de l'application
        main:
            lazy: true
            provider: utilisateurs_en_bdd

            # Formulaire de connexion
            form_login:
                login_path: app_connexion   # route qui affiche le formulaire
                check_path: app_connexion    # route qui traite le formulaire (même URL)
                default_target_path: ticket_liste  # redirection après connexion réussie
                username_parameter: email    # nom du champ email dans le formulaire
                password_parameter: mot_de_passe  # nom du champ password

            # Déconnexion
            logout:
                path: app_deconnexion

    # Contrôle d'accès par URL
    access_control:
        - { path: ^/connexion, roles: PUBLIC_ACCESS }  # connexion accessible à tous
        - { path: ^/ticket, roles: ROLE_USER }          # tickets : utilisateurs connectés seulement
        - { path: ^/admin, roles: ROLE_ADMIN }          # admin : admins seulement
```

### Générer le formulaire de connexion

```bash
php bin/console make:auth
# → Choisir : Login form authenticator
# → Nom du contrôleur : ConnexionControleur
# → Route de déconnexion : /deconnexion
```

### Gérer les rôles dans le contrôleur

```php
// Dans un contrôleur
#[Route('/admin/tickets', name: 'admin_tickets')]
#[IsGranted('ROLE_ADMIN')] // ← Refus automatique si pas ROLE_ADMIN
public function adminTickets(): Response { ... }

// Ou dans la méthode :
public function gestion(): Response
{
    $this->denyAccessUnlessGranted('ROLE_ADMIN', null, 'Accès réservé aux administrateurs.');
    // ...
}

// Récupérer l'utilisateur connecté :
$utilisateurConnecte = $this->getUser(); // retourne l'objet Utilisateur ou null
```

---

## 17. Les tests unitaires et fonctionnels

### Installer PHPUnit

```bash
composer require --dev symfony/test-pack
# Installe : phpunit/phpunit, symfony/phpunit-bridge, etc.
```

### Test unitaire — tester l'entité Ticket

```php
<?php

declare(strict_types=1);

namespace App\Tests\Unit;

use App\Entity\Ticket;
use PHPUnit\Framework\TestCase;

/**
 * Test unitaire = teste une classe en isolation, sans BDD, sans serveur.
 */
class TicketTest extends TestCase
{
    public function testCreationTicketAvecStatutParDefaut(): void
    {
        $ticket = new Ticket();

        // Un ticket nouvellement créé doit être 'ouvert' (sans persist encore)
        // Note : le PrePersist met le statut, donc ici on teste la valeur par défaut de la propriété
        $this->assertSame(Ticket::STATUT_OUVERT, $ticket->getStatut());
    }

    public function testDefinirEtRecupererTitre(): void
    {
        $ticket = new Ticket();
        $ticket->setTitre('Bug sur la page de connexion');

        $this->assertSame('Bug sur la page de connexion', $ticket->getTitre());
    }

    public function testChangerStatutVersEnCours(): void
    {
        $ticket = new Ticket();
        $ticket->prendrEnCharge(); // méthode métier

        $this->assertSame(Ticket::STATUT_EN_COURS, $ticket->getStatut());
    }

    public function testFermerUnTicket(): void
    {
        $ticket = new Ticket();
        $ticket->fermer();

        $this->assertFalse($ticket->estOuvert());
        $this->assertSame(Ticket::STATUT_FERME, $ticket->getStatut());
    }

    public function testChainage(): void
    {
        $ticket = (new Ticket())
            ->setTitre('Test chaînage')
            ->setDescription('Description test')
            ->setStatut(Ticket::STATUT_EN_COURS);

        $this->assertSame('Test chaînage', $ticket->getTitre());
        $this->assertSame(Ticket::STATUT_EN_COURS, $ticket->getStatut());
    }
}
```

### Test fonctionnel — tester une route HTTP

```php
<?php

declare(strict_types=1);

namespace App\Tests\Functional;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

/**
 * Test fonctionnel = teste une vraie requête HTTP dans l'application.
 * Utilise une BDD de test (DATABASE_URL dans .env.test).
 */
class TicketControleurTest extends WebTestCase
{
    public function testPageListeTicketsRepond200(): void
    {
        $client = static::createClient(); // Simule un navigateur

        $crawler = $client->request('GET', '/ticket/'); // Fait une vraie requête GET

        $this->assertResponseIsSuccessful();         // Code 200
        $this->assertSelectorTextContains('h1', 'Tickets'); // H1 contient "Tickets"
    }

    public function testPageNouveauTicketAfficheFormulaire(): void
    {
        $client  = static::createClient();
        $crawler = $client->request('GET', '/ticket/nouveau');

        $this->assertResponseIsSuccessful();
        $this->assertSelectorExists('form');
        $this->assertSelectorExists('input[name="ticket[titre]"]');
    }

    public function testCreerUnTicketAvecLeFormulaire(): void
    {
        $client  = static::createClient();
        $crawler = $client->request('GET', '/ticket/nouveau');

        // Remplir et soumettre le formulaire
        $client->submitForm('Enregistrer', [
            'ticket[titre]'       => 'Mon ticket de test',
            'ticket[description]' => 'Description de test pour PHPUnit',
            'ticket[statut]'      => Ticket::STATUT_OUVERT,
        ]);

        // Après création, on doit être redirigé
        $this->assertResponseRedirects();
        $client->followRedirect();

        // La page suivante doit afficher le titre du ticket créé
        $this->assertSelectorTextContains('body', 'Mon ticket de test');
    }

    public function testRouteInexistanteRetourne404(): void
    {
        $client = static::createClient();
        $client->request('GET', '/ticket/99999');
        $this->assertResponseStatusCodeSame(404);
    }
}
```

```bash
# Exécuter tous les tests
php bin/phpunit

# Exécuter un fichier de test spécifique
php bin/phpunit tests/Unit/TicketTest.php

# Exécuter avec détail
php bin/phpunit --verbose
```

---

## 18. SQL vs NoSQL — MongoDB

### SQL (Relational Database)

Exemples : **MySQL, PostgreSQL, SQLite, MariaDB**

| Caractéristique | SQL |
|-----------------|-----|
| Structure | Tables avec colonnes fixes |
| Schéma | Défini à l'avance (strict) |
| Relations | Clés étrangères, JOIN |
| Cohérence | ACID (Atomicité, Cohérence, Isolation, Durabilité) |
| Cas d'usage | Données structurées, transactions financières, CRM |

### NoSQL — MongoDB (Document Store)

**MongoDB** stocke des **documents JSON/BSON** (Binary JSON) plutôt que des lignes dans des tables.

| Caractéristique | MongoDB |
|-----------------|---------|
| Structure | Collections de documents JSON |
| Schéma | Flexible (chaque document peut être différent) |
| Relations | Références ou documents imbriqués |
| Scalabilité | Horizontale (sharding) |
| Cas d'usage | Logs, catalogue produit, données temps réel, JSON variable |

### Intégrer MongoDB dans Symfony

```bash
# Installer les dépendances
composer require doctrine/mongodb-odm-bundle
```

```yaml
# config/packages/doctrine_mongodb.yaml
doctrine_mongodb:
    connections:
        default:
            server: '%env(MONGODB_URL)%'
    default_database: '%env(MONGODB_DB)%'
    document_managers:
        default:
            auto_mapping: true
```

```dotenv
# .env
MONGODB_URL=mongodb://localhost:27017
MONGODB_DB=skillhub_logs
```

```php
<?php

namespace App\Document; // Document, pas Entity !

use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

/**
 * JournalActivite — document MongoDB pour tracer les actions.
 * Pas de table SQL ici, c'est une collection MongoDB.
 */
#[ODM\Document(collection: 'journal_activite')]
class JournalActivite
{
    #[ODM\Id]
    private ?string $identifiant = null;

    #[ODM\Field(type: 'string')]
    private string $action;

    #[ODM\Field(type: 'int')]
    private int $ticketIdentifiant;

    #[ODM\Field(type: 'date')]
    private \DateTime $dateAction;

    // Champ flexible : peut contenir n'importe quelle donnée JSON
    #[ODM\Field(type: 'hash')]
    private array $contexte = [];

    public function __construct(string $action, int $ticketIdentifiant, array $contexte = [])
    {
        $this->action             = $action;
        $this->ticketIdentifiant  = $ticketIdentifiant;
        $this->dateAction         = new \DateTime();
        $this->contexte           = $contexte;
    }
}
```

```php
// Utilisation dans un service (DocumentManager ≈ EntityManager pour MongoDB)
use Doctrine\ODM\MongoDB\DocumentManager;

class JournaliseurActivite
{
    public function __construct(
        private readonly DocumentManager $documentManager
    ) {}

    public function journaliser(string $action, int $ticketId, array $contexte = []): void
    {
        $entree = new JournalActivite($action, $ticketId, $contexte);
        $this->documentManager->persist($entree);
        $this->documentManager->flush();
    }
}
```

### Quand choisir SQL vs NoSQL ?

| Critère | SQL (MySQL) | NoSQL (MongoDB) |
|---------|-------------|-----------------|
| Données très structurées | ✅ | ⚠️ |
| Relations complexes | ✅ | ❌ |
| Schéma qui change souvent | ❌ | ✅ |
| Volume de données massif | ⚠️ | ✅ |
| Requêtes transactionnelles | ✅ | ⚠️ |
| Logs, événements | ❌ | ✅ |

**Pour SkillHub Tickets** : SQL (MySQL) pour les tickets et utilisateurs + MongoDB pour les logs d'activité.

---

## 19. Tableau complet des commandes Symfony

### Commandes de base du projet

```bash
# Créer un projet Symfony
symfony new mon-projet --version="6.4.*" --webapp

# Lancer le serveur de développement
symfony serve
symfony serve -d          # Mode démon (tourne en arrière-plan)
symfony serve:stop        # Arrêter le serveur démon

# Afficher les informations de l'environnement
php bin/console about

# Lister toutes les commandes disponibles
php bin/console list

# Aide sur une commande
php bin/console help make:entity

# Vider le cache (important après changement de config)
php bin/console cache:clear
php bin/console cache:warmup  # Préchauffer le cache après clear
```

### Commandes Maker (génération de code)

```bash
php bin/console make:entity NomEntite      # Créer/modifier une entité
php bin/console make:controller NomCtrl    # Créer un contrôleur
php bin/console make:crud NomEntite        # Créer le CRUD complet
php bin/console make:form NomType          # Créer un formulaire
php bin/console make:user                  # Créer l'entité Utilisateur
php bin/console make:auth                  # Créer le formulaire d'authentification
php bin/console make:voter NomVoter        # Créer un voter (système de droits)
php bin/console make:command NomCommande   # Créer une commande console
php bin/console make:event-listener        # Créer un event listener
php bin/console make:test NomTest          # Créer un fichier de test
php bin/console make:migration             # Générer une migration
php bin/console make:fixtures NomFixture   # Créer un fichier de fixtures
```

### Commandes Doctrine

```bash
# Base de données
php bin/console doctrine:database:create     # Créer la BDD
php bin/console doctrine:database:drop       # Supprimer la BDD
php bin/console doctrine:database:drop --force  # Sans confirmation

# Schéma
php bin/console doctrine:schema:update --dump-sql  # Voir le SQL sans l'exécuter
php bin/console doctrine:schema:update --force     # Appliquer (dev seulement !)
php bin/console doctrine:schema:validate           # Vérifier la cohérence

# Migrations
php bin/console make:migration                           # Générer une migration
php bin/console doctrine:migrations:migrate              # Appliquer toutes les migrations
php bin/console doctrine:migrations:migrate prev         # Revenir en arrière
php bin/console doctrine:migrations:status               # État des migrations
php bin/console doctrine:migrations:list                 # Lister les migrations

# Fixtures
php bin/console doctrine:fixtures:load           # Charger les fixtures (efface d'abord)
php bin/console doctrine:fixtures:load --append  # Ajouter sans effacer

# Requêtes directes (debug)
php bin/console doctrine:query:sql "SELECT * FROM ticket LIMIT 5"
```

### Commandes de débogage

```bash
php bin/console debug:router                    # Lister toutes les routes
php bin/console debug:router ticket_liste       # Détail d'une route
php bin/console debug:container                 # Lister tous les services
php bin/console debug:container GestionnaireTicket  # Détail d'un service
php bin/console debug:config doctrine           # Config Doctrine
php bin/console debug:config security           # Config sécurité
php bin/console debug:autowiring                # Services auto-injectables
php bin/console debug:event-dispatcher          # Événements enregistrés

# Twig
php bin/console debug:twig                      # Fonctions/filtres Twig disponibles
```

### Commandes de sécurité

```bash
php bin/console security:hash-password          # Hacher un mot de passe
php bin/console security:check                  # Vérifier les failles connues dans composer.lock
```

### Commandes de tests

```bash
php bin/phpunit                                 # Tous les tests
php bin/phpunit tests/Unit/                     # Seulement les tests unitaires
php bin/phpunit tests/Functional/               # Seulement les tests fonctionnels
php bin/phpunit --filter testCreerUnTicket      # Un seul test par nom
php bin/phpunit --verbose                       # Avec détails
php bin/phpunit --coverage-html public/coverage # Rapport de couverture HTML
```

### Commandes Composer

```bash
composer require vendor/package                 # Installer une dépendance
composer require --dev vendor/package           # Installer en dev seulement
composer remove vendor/package                  # Supprimer une dépendance
composer update                                 # Mettre à jour les dépendances
composer install                                # Installer depuis composer.lock (production)
composer dump-autoload                          # Régénérer l'autoloader
composer show                                   # Lister les paquets installés
```

---

## 📌 Récapitulatif — Ce qu'il faut retenir

```
1. Symfony 6.4 LTS → version stable jusqu'en novembre 2027
2. Architecture MVC + DDD → contrôleur mince, logique dans les services
3. SOLID & DRY → principes de code propre et maintenable
4. Entité → classe PHP = table SQL, attributs PHP 8 #[ORM\...]
5. Relations → ManyToOne (clé étrangère), OneToMany (inverse), ManyToMany (table intermédiaire), OneToOne
6. Callbacks → #[ORM\PrePersist], #[ORM\PreUpdate], etc. (nécessite #[ORM\HasLifecycleCallbacks])
7. EntityManager → persist() + flush() = INSERT/UPDATE ; remove() + flush() = DELETE
8. Repository → tous tes findBy, findOneBy, et requêtes personnalisées (QueryBuilder)
9. Migrations → make:migration puis migrate (NE JAMAIS schema:update --force en prod)
10. DTO → objet simple pour transporter des données (pas d'annotation ORM)
11. Service → logique métier, injecté automatiquement (autowiring Symfony)
12. Fixtures → données de test (Faker pour données réalistes)
13. Sécurité → security.yaml, UserInterface, password_hashers, firewalls
14. Tests → TestCase (unitaire) et WebTestCase (fonctionnel)
```

---

> **Suite : Cours 02 — API REST Symfony** →
> Exposer les tickets via une API REST documentée avec Swagger/OpenAPI.
