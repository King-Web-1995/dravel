# Cours 01 - Backend Symfony 7.4 LTS
## Projet fil rouge : SkillHub Tickets

> **Symfony 7.4 LTS** = Long Term Support. C'est la version stable recommandée pour tous les projets professionnels.
> LTS signifie : corrections de bugs et de sécurité garanties sur la durée.

## Table des matières

1. [Philosophie et architecture MVC](#1-philosophie-et-architecture-mvc)
2. [Installation de l'environnement](#2-installation-de-lenvironnement)
3. [Créer le projet Symfony](#3-créer-le-projet-symfony)
4. [Architecture DDD et MVC](#4-architecture-ddd-et-mvc)
5. [Principes SOLID et DRY](#5-principes-solid-et-dry)
6. [Les entités Doctrine](#6-les-entités-doctrine)
7. [Toutes les relations entre entités](#7-toutes-les-relations-entre-entités)
8. [Les Callbacks Lifecycle](#8-les-callbacks-lifecycle)
9. [EntityManager et Repository](#9-entitymanager-et-repository)
10. [Les migrations Doctrine](#10-les-migrations-doctrine)
11. [Le CRUD Symfony](#11-le-crud-symfony)
12. [Les formulaires Symfony](#12-les-formulaires-symfony)
13. [Les DTO - Data Transfer Object](#13-les-dto---data-transfer-object)
14. [Les Services et l'injection de dépendances](#14-les-services-et-linjection-de-dépendances)
15. [Les Fixtures](#15-les-fixtures)
16. [La sécurité et l'authentification](#16-la-sécurité-et-lauthentification)
17. [Les tests unitaires et fonctionnels](#17-les-tests-unitaires-et-fonctionnels)
18. [SQL vs NoSQL et MongoDB](#18-sql-vs-nosql-et-mongodb)
19. [Tableau complet des commandes Symfony](#19-tableau-complet-des-commandes-symfony)

---

## 1. Philosophie et architecture MVC

### Qu'est-ce que Symfony ?

Symfony est un **framework PHP** open-source qui impose une structure claire et professionnelle. Il fournit des outils prêts à l'emploi pour ne pas réinventer la roue à chaque projet.

### Le patron MVC - Modèle Vue Contrôleur

| Couche | Rôle | En Symfony |
|--------|------|------------|
| **Modèle** | Représente les données et la logique métier | `Entity/`, `Repository/`, `Service/` |
| **Vue** | L'interface affichée à l'utilisateur | `templates/` (moteur Twig) |
| **Contrôleur** | Reçoit la requête, appelle les services, renvoie la réponse | `Controller/` |

> **Règle d'or** : Le contrôleur est le plus mince possible. Il délègue tout le travail aux Services. Il ne contient **jamais** de logique métier directement.

### Flux d'une requête Symfony

```
Navigateur
    ↓ Requête HTTP
Kernel Symfony
    ↓
Routeur - identifie le Contrôleur
    ↓
Contrôleur - appelle les Services
    ↓
Service - interroge le Repository
    ↓
Repository - interroge la BDD via Doctrine
    ↓
Entité (données) remontées
    ↓
Contrôleur - passe les données à Twig
    ↓
Template Twig - génère le HTML
    ↓
Réponse HTTP - Navigateur
```

---

## 2. Installation de l'environnement

### Pré-requis

```bash
# Vérifier PHP (minimum 8.2 pour Symfony 7.4)
php -v

# Vérifier Composer
composer -V

# Installer Symfony CLI (outil de ligne de commande officiel)
curl -sS https://get.symfony.com/cli/installer | bash

# Vérifier que tout est prêt
symfony check:requirements
```

### Pourquoi PHP 8.2 minimum ?

Symfony 7.4 requiert **PHP 8.2 au minimum**. Les nouvelles fonctionnalités utilisées :
- **Attributs PHP** (remplacent les annotations) : `#[Route(...)]`, `#[ORM\Entity]`
- **Types stricts** : meilleure fiabilité du code
- **Readonly properties** : propriétés immuables

---

## 3. Créer le projet Symfony

### Commandes de création

```bash
# Créer un projet web complet (avec toutes les dépendances)
symfony new skillhub-tickets --version="7.4.*" --webapp

# OU créer un projet minimal (API uniquement)
symfony new skillhub-tickets --version="7.4.*"

# Se déplacer dans le projet
cd skillhub-tickets

# Lancer le serveur de développement local
symfony serve -d

# Accéder à l'application
# http://localhost:8000
```

### Explication des commandes

| Commande | Explication |
|----------|-------------|
| `symfony new nom` | Crée un nouveau projet Symfony |
| `--version="7.4.*"` | Fixe la version à Symfony 7.4 (LTS) |
| `--webapp` | Installe le pack complet (Twig, Doctrine, Security, Form...) |
| `symfony serve -d` | Lance le serveur en arrière-plan (`-d` = daemon) |
| `symfony serve --stop` | Arrête le serveur |

### Structure du projet créé

```
skillhub-tickets/
├── config/             # Configuration de l'application
│   ├── packages/       # Configuration de chaque bundle
│   ├── routes/         # Définition des routes
│   └── services.yaml   # Injection de dépendances
├── migrations/         # Scripts de migration BDD
├── public/             # Seul dossier accessible depuis le web
│   └── index.php       # Point d'entrée unique (Front Controller)
├── src/                # Tout le code PHP de l'application
│   ├── Controller/     # Contrôleurs (réception des requêtes)
│   ├── Entity/         # Entités Doctrine (tables BDD)
│   ├── Form/           # Formulaires Symfony
│   ├── Repository/     # Requêtes BDD personnalisées
│   └── Service/        # Logique métier
├── templates/          # Vues Twig (HTML)
├── tests/              # Tests unitaires et fonctionnels
├── .env                # Variables d'environnement (ne pas versionner les secrets)
├── composer.json       # Dépendances PHP
└── symfony.lock        # Versions exactes des dépendances
```

---

## 4. Architecture DDD et MVC

### DDD - Domain Driven Design - Conception pilotée par le domaine

Le **DDD** est une approche qui place la **logique métier** au centre de l'architecture. Au lieu de penser "comment stocker les données", on pense d'abord "qu'est-ce que le métier a besoin ?".

#### Les couches du DDD

```
Couche Présentation (Controller, Template)
        ↓
Couche Application (Service, DTO)
        ↓
Couche Domaine (Entity, Value Object, Repository Interface)
        ↓
Couche Infrastructure (Repository Doctrine, BDD)
```

#### Structure de dossiers recommandée

```
src/
├── Controller/
│   └── TicketController.php        # Couche présentation
├── Entity/
│   └── Ticket.php                  # Couche domaine
├── Repository/
│   └── TicketRepository.php        # Couche infrastructure
├── Service/
│   └── TicketService.php           # Couche application (logique métier)
├── DTO/
│   ├── CreerTicketDTO.php          # Données d'entrée (formulaire/API)
│   └── TicketReponseDTO.php        # Données de sortie (API)
└── Form/
    └── TicketType.php              # Formulaire Symfony
```

### Séparation des responsabilités

**Mauvaise pratique (tout dans le contrôleur) :**

```php
// MAUVAIS - Logique métier dans le contrôleur
class TicketController extends AbstractController
{
    #[Route('/tickets', name: 'ticket_creer', methods: ['POST'])]
    public function creer(Request $requete, EntityManagerInterface $gestionnaire): Response
    {
        $ticket = new Ticket();
        $ticket->setTitre($requete->request->get('titre'));
        $ticket->setStatut('ouvert');
        $ticket->setDateCreation(new \DateTime());

        // Validation manuelle dans le contrôleur = MAUVAIS
        if (empty($ticket->getTitre())) {
            throw new \Exception('Titre obligatoire');
        }

        $gestionnaire->persist($ticket);
        $gestionnaire->flush();

        return $this->redirectToRoute('ticket_liste');
    }
}
```

**Bonne pratique (séparation des couches) :**

```php
// BON - Contrôleur mince, délègue au service
class TicketController extends AbstractController
{
    public function __construct(
        private readonly TicketService $serviceTicket
    ) {}

    #[Route('/tickets', name: 'ticket_creer', methods: ['POST'])]
    public function creer(Request $requete): Response
    {
        $formulaire = $this->createForm(TicketType::class);
        $formulaire->handleRequest($requete);

        if ($formulaire->isSubmitted() && $formulaire->isValid()) {
            $this->serviceTicket->creerTicket($formulaire->getData());
            return $this->redirectToRoute('ticket_liste');
        }

        return $this->render('ticket/creer.html.twig', [
            'formulaire' => $formulaire,
        ]);
    }
}
```

```php
// Le service contient la logique métier
class TicketService
{
    public function __construct(
        private readonly TicketRepository $depotTicket
    ) {}

    public function creerTicket(TicketType $donnees): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($donnees->getTitre());
        $ticket->setStatut('ouvert');

        $this->depotTicket->sauvegarder($ticket, viderCache: true);

        return $ticket;
    }
}
```

---

## 5. Principes SOLID et DRY

### SOLID - Les 5 principes fondamentaux

#### S - Single Responsibility Principle (Responsabilité unique)

**Chaque classe ne fait qu'une seule chose.**

```php
// MAUVAIS : une classe qui fait tout
class GestionnaireTicket
{
    public function creer(array $donnees): Ticket { /* ... */ }
    public function envoyerEmailNotification(Ticket $ticket): void { /* ... */ }
    public function exporterEnPdf(Ticket $ticket): string { /* ... */ }
    public function calculerStatistiques(): array { /* ... */ }
}

// BON : chaque classe a une seule responsabilité
class TicketService
{
    public function creer(array $donnees): Ticket { /* ... */ }
}

class NotificationService
{
    public function envoyerEmailCreation(Ticket $ticket): void { /* ... */ }
}

class ExportService
{
    public function exporterTicketEnPdf(Ticket $ticket): string { /* ... */ }
}

class StatistiqueService
{
    public function calculerStatistiques(): array { /* ... */ }
}
```

#### O - Open/Closed Principle (Ouvert/Fermé)

**Une classe est ouverte à l'extension mais fermée à la modification.**

```php
// Interface définissant le contrat
interface NotificateurInterface
{
    public function notifier(Ticket $ticket): void;
}

// Implémentation par email
class NotificateurEmail implements NotificateurInterface
{
    public function notifier(Ticket $ticket): void
    {
        // Envoie un email
    }
}

// Nouvelle implémentation sans modifier le code existant
class NotificateurSms implements NotificateurInterface
{
    public function notifier(Ticket $ticket): void
    {
        // Envoie un SMS
    }
}

// Le service n'a pas besoin d'être modifié
class TicketService
{
    public function __construct(
        private readonly NotificateurInterface $notificateur
    ) {}

    public function creer(array $donnees): Ticket
    {
        $ticket = new Ticket();
        // ... création
        $this->notificateur->notifier($ticket);
        return $ticket;
    }
}
```

#### L - Liskov Substitution Principle (Substitution de Liskov)

**Un objet peut être remplacé par une instance d'une de ses sous-classes.**

```php
interface DepotTicketInterface
{
    public function trouverParId(int $identifiant): ?Ticket;
    public function sauvegarder(Ticket $ticket): void;
}

// En test : on utilise un dépôt en mémoire
class DepotTicketEnMemoire implements DepotTicketInterface
{
    private array $tickets = [];

    public function trouverParId(int $identifiant): ?Ticket
    {
        return $this->tickets[$identifiant] ?? null;
    }

    public function sauvegarder(Ticket $ticket): void
    {
        $this->tickets[$ticket->getId()] = $ticket;
    }
}

// En production : on utilise Doctrine
class DepotTicketDoctrine extends ServiceEntityRepository implements DepotTicketInterface
{
    public function trouverParId(int $identifiant): ?Ticket
    {
        return $this->find($identifiant);
    }

    public function sauvegarder(Ticket $ticket): void
    {
        $this->getEntityManager()->persist($ticket);
        $this->getEntityManager()->flush();
    }
}
```

#### I - Interface Segregation Principle (Ségrégation des interfaces)

**Mieux vaut plusieurs petites interfaces qu'une grosse interface.**

```php
// MAUVAIS : une interface trop grosse
interface DepotInterface
{
    public function trouver(int $id): mixed;
    public function sauvegarder(mixed $entite): void;
    public function supprimer(mixed $entite): void;
    public function exporter(): string;       // Pas toujours nécessaire
    public function importer(string $csv): void; // Pas toujours nécessaire
}

// BON : interfaces spécialisées
interface LectureDepotInterface
{
    public function trouver(int $identifiant): mixed;
    public function trouverTous(): array;
}

interface EcritureDepotInterface
{
    public function sauvegarder(mixed $entite): void;
    public function supprimer(mixed $entite): void;
}
```

#### D - Dependency Inversion Principle (Inversion des dépendances)

**Les classes de haut niveau ne dépendent pas des classes de bas niveau. Les deux dépendent d'abstractions.**

```php
// BON : le service dépend de l'interface, pas de l'implémentation concrète
class TicketService
{
    public function __construct(
        private readonly DepotTicketInterface $depotTicket,  // Interface, pas la classe concrète
        private readonly NotificateurInterface $notificateur  // Interface, pas la classe concrète
    ) {}
}
```

### DRY - Don't Repeat Yourself (Ne te répète pas)

**Chaque connaissance ne doit exister qu'en un seul endroit.**

```php
// MAUVAIS : logique dupliquée
class TicketController
{
    public function liste(): Response
    {
        $tickets = $this->depot->findAll();
        // Tri et filtre dupliqués partout
        usort($tickets, fn($a, $b) => $b->getDateCreation() <=> $a->getDateCreation());
        $ticketsActifs = array_filter($tickets, fn($t) => $t->getStatut() !== 'supprime');
        return $this->render('ticket/liste.html.twig', ['tickets' => $ticketsActifs]);
    }

    public function archive(): Response
    {
        $tickets = $this->depot->findAll();
        // Même logique copiée-collée
        usort($tickets, fn($a, $b) => $b->getDateCreation() <=> $a->getDateCreation());
        $ticketsActifs = array_filter($tickets, fn($t) => $t->getStatut() !== 'supprime');
        return $this->render('ticket/archive.html.twig', ['tickets' => $ticketsActifs]);
    }
}

// BON : logique centralisée dans le Repository
class TicketRepository extends ServiceEntityRepository
{
    public function trouverTriesParDate(): array
    {
        return $this->createQueryBuilder('t')
            ->where('t.statut != :statut')
            ->setParameter('statut', 'supprime')
            ->orderBy('t.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }
}
```

---

## 6. Les entités Doctrine

### Qu'est-ce qu'une entité ?

Une **entité** est une classe PHP qui représente une table dans la base de données. Chaque instance de la classe = une ligne dans la table.

Doctrine est l'**ORM** (Object-Relational Mapping) de Symfony. Il fait le pont entre les objets PHP et la base de données.

### Créer une entité avec la commande

```bash
# Créer une nouvelle entité de manière interactive
php bin/console make:entity Ticket

# Symfony va demander :
# - Nom du champ
# - Type (string, integer, text, datetime, boolean...)
# - Nullable ou non

# Voir la liste des entités existantes
php bin/console debug:doctrine
```

### L'entité Ticket complète

```php
<?php

namespace App\Entity;

use App\Repository\TicketRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: TicketRepository::class)]
#[ORM\Table(name: 'ticket')]
#[ORM\HasLifecycleCallbacks]
class Ticket
{
    // Clé primaire auto-incrémentée
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $identifiant = null;

    // Titre du ticket - obligatoire, max 255 caractères
    #[ORM\Column(type: 'string', length: 255)]
    #[Assert\NotBlank(message: 'Le titre est obligatoire')]
    #[Assert\Length(
        min: 3,
        max: 255,
        minMessage: 'Le titre doit faire au moins {{ limit }} caractères',
        maxMessage: 'Le titre ne peut pas dépasser {{ limit }} caractères'
    )]
    private string $titre = '';

    // Statut : ouvert ou fermé
    #[ORM\Column(type: 'string', length: 50)]
    #[Assert\Choice(
        choices: ['ouvert', 'ferme', 'en_cours'],
        message: 'Le statut doit être ouvert, ferme ou en_cours'
    )]
    private string $statut = 'ouvert';

    // Description longue (optionnelle)
    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $description = null;

    // Date de création - remplie automatiquement
    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // Date de mise à jour - mise à jour automatiquement
    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTimeInterface $dateMiseAJour = null;

    // Getters et Setters

    public function getIdentifiant(): ?int
    {
        return $this->identifiant;
    }

    public function getTitre(): string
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

    public function getDateCreation(): \DateTimeInterface
    {
        return $this->dateCreation;
    }

    public function getDateMiseAJour(): ?\DateTimeInterface
    {
        return $this->dateMiseAJour;
    }

    // Méthodes utilitaires métier
    public function estOuvert(): bool
    {
        return $this->statut === 'ouvert';
    }

    public function fermer(): static
    {
        $this->statut = 'ferme';
        return $this;
    }
}
```

### Explication des attributs Doctrine

| Attribut | Explication |
|-----------|-------------|
| `#[ORM\Entity]` | Déclare que cette classe est une entité Doctrine (une table) |
| `#[ORM\Table(name: 'ticket')]` | Nom de la table dans la BDD |
| `#[ORM\Id]` | Déclare la clé primaire |
| `#[ORM\GeneratedValue]` | L'ID est généré automatiquement (auto-increment) |
| `#[ORM\Column]` | Déclare une colonne dans la table |
| `type: 'string'` | Type de la colonne : string, integer, text, boolean, datetime... |
| `nullable: true` | La colonne peut être NULL |
| `length: 255` | Taille maximale pour les strings |
| `#[ORM\HasLifecycleCallbacks]` | Active les callbacks du cycle de vie |

---

## 7. Toutes les relations entre entités

### Comprendre les relations

Une **relation** lie deux entités entre elles, comme dans une base de données relationnelle.

| Relation | En français | Exemple concret |
|----------|-------------|-----------------|
| `OneToMany` | Un pour plusieurs | Un utilisateur a plusieurs tickets |
| `ManyToOne` | Plusieurs pour un | Plusieurs tickets appartiennent à un utilisateur |
| `OneToOne` | Un pour un | Un ticket a un seul profil détaillé |
| `ManyToMany` | Plusieurs pour plusieurs | Un ticket peut avoir plusieurs étiquettes, une étiquette peut être sur plusieurs tickets |

### Relation ManyToOne / OneToMany (la plus courante)

**Traduction française :** "Plusieurs tickets appartiennent à un seul utilisateur" / "Un utilisateur possède plusieurs tickets"

```
Ticket (plusieurs) -----> Utilisateur (un seul)
   ManyToOne                  OneToMany
```

```php
// Entité Utilisateur - côté "Un"
#[ORM\Entity(repositoryClass: UtilisateurRepository::class)]
class Utilisateur
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 100)]
    private string $nom = '';

    // "Un utilisateur a plusieurs tickets" = OneToMany
    // mappedBy = le nom de la propriété dans Ticket qui pointe vers Utilisateur
    #[ORM\OneToMany(
        mappedBy: 'proprietaire',      // Nom de la propriété dans Ticket
        targetEntity: Ticket::class,   // Entité cible
        cascade: ['persist', 'remove'] // Si on supprime l'utilisateur, ses tickets sont supprimés
    )]
    private Collection $tickets;

    public function __construct()
    {
        // Collection doit être initialisée dans le constructeur
        $this->tickets = new ArrayCollection();
    }

    public function getTickets(): Collection
    {
        return $this->tickets;
    }

    public function ajouterTicket(Ticket $ticket): static
    {
        if (!$this->tickets->contains($ticket)) {
            $this->tickets->add($ticket);
            $ticket->setProprietaire($this); // Maintient la cohérence des deux côtés
        }
        return $this;
    }

    public function retirerTicket(Ticket $ticket): static
    {
        if ($this->tickets->removeElement($ticket)) {
            if ($ticket->getProprietaire() === $this) {
                $ticket->setProprietaire(null);
            }
        }
        return $this;
    }
}
```

```php
// Entité Ticket - côté "Plusieurs"
#[ORM\Entity(repositoryClass: TicketRepository::class)]
class Ticket
{
    // ... autres propriétés ...

    // "Plusieurs tickets appartiennent à un utilisateur" = ManyToOne
    // inversedBy = le nom de la propriété dans Utilisateur qui pointe vers les Tickets
    #[ORM\ManyToOne(
        targetEntity: Utilisateur::class,  // Entité cible
        inversedBy: 'tickets'              // Nom de la Collection dans Utilisateur
    )]
    #[ORM\JoinColumn(nullable: false)] // La clé étrangère ne peut pas être NULL
    private ?Utilisateur $proprietaire = null;

    public function getProprietaire(): ?Utilisateur
    {
        return $this->proprietaire;
    }

    public function setProprietaire(?Utilisateur $proprietaire): static
    {
        $this->proprietaire = $proprietaire;
        return $this;
    }
}
```

**Comment ça marche dans la BDD :**
```sql
-- La table ticket aura une colonne proprietaire_id (clé étrangère)
CREATE TABLE ticket (
    id INT AUTO_INCREMENT,
    proprietaire_id INT NOT NULL,
    titre VARCHAR(255),
    statut VARCHAR(50),
    FOREIGN KEY (proprietaire_id) REFERENCES utilisateur(id)
);
```

### Relation OneToOne (Un pour un)

**Traduction française :** "Un ticket a exactement un profil détaillé, et un profil appartient à exactement un ticket"

```
Ticket (un) <-----> ProfilTicket (un)
   OneToOne           OneToOne
```

```php
// Entité Ticket - côté propriétaire de la relation
#[ORM\Entity]
class Ticket
{
    // ...

    // "Un ticket a un seul détail" = OneToOne
    #[ORM\OneToOne(
        cascade: ['persist', 'remove']  // Si on supprime le ticket, son détail est supprimé
    )]
    #[ORM\JoinColumn(nullable: true)]
    private ?DetailTicket $detail = null;

    public function getDetail(): ?DetailTicket
    {
        return $this->detail;
    }

    public function setDetail(?DetailTicket $detail): static
    {
        $this->detail = $detail;
        return $this;
    }
}
```

```php
// Entité DetailTicket - côté inverse
#[ORM\Entity]
class DetailTicket
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    // "Un détail appartient à un seul ticket" = OneToOne inversé
    #[ORM\OneToOne(
        mappedBy: 'detail',        // Nom de la propriété dans Ticket
        targetEntity: Ticket::class
    )]
    private ?Ticket $ticket = null;

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $descriptionComplete = null;

    #[ORM\Column(type: 'integer', nullable: true)]
    private ?int $priorite = null;

    public function getTicket(): ?Ticket
    {
        return $this->ticket;
    }

    public function setTicket(?Ticket $ticket): static
    {
        if ($ticket === null && $this->ticket !== null) {
            $this->ticket->setDetail(null);
        }

        if ($ticket !== null && $ticket->getDetail() !== $this) {
            $ticket->setDetail($this);
        }

        $this->ticket = $ticket;
        return $this;
    }
}
```

### Relation ManyToMany (Plusieurs pour plusieurs)

**Traduction française :** "Un ticket peut avoir plusieurs étiquettes. Une étiquette peut être associée à plusieurs tickets."

```
Ticket (plusieurs) <-----> Etiquette (plusieurs)
    ManyToMany                ManyToMany
```

```php
// Entité Ticket - côté propriétaire (celui qui définit la table de jonction)
#[ORM\Entity]
class Ticket
{
    // ...

    // "Un ticket a plusieurs étiquettes" = ManyToMany
    #[ORM\ManyToMany(
        targetEntity: Etiquette::class,  // Entité cible
        inversedBy: 'tickets'            // Nom de la propriété dans Etiquette
    )]
    #[ORM\JoinTable(name: 'ticket_etiquette')] // Nom de la table de jonction
    private Collection $etiquettes;

    public function __construct()
    {
        $this->etiquettes = new ArrayCollection();
    }

    public function getEtiquettes(): Collection
    {
        return $this->etiquettes;
    }

    public function ajouterEtiquette(Etiquette $etiquette): static
    {
        if (!$this->etiquettes->contains($etiquette)) {
            $this->etiquettes->add($etiquette);
            $etiquette->ajouterTicket($this); // Maintient les deux côtés
        }
        return $this;
    }

    public function retirerEtiquette(Etiquette $etiquette): static
    {
        if ($this->etiquettes->removeElement($etiquette)) {
            $etiquette->retirerTicket($this);
        }
        return $this;
    }
}
```

```php
// Entité Etiquette - côté inverse
#[ORM\Entity]
class Etiquette
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 50)]
    private string $libelle = '';

    // "Une étiquette appartient à plusieurs tickets" = ManyToMany inversé
    #[ORM\ManyToMany(
        targetEntity: Ticket::class,
        mappedBy: 'etiquettes'  // Nom de la propriété dans Ticket
    )]
    private Collection $tickets;

    public function __construct()
    {
        $this->tickets = new ArrayCollection();
    }

    public function getTickets(): Collection
    {
        return $this->tickets;
    }

    public function ajouterTicket(Ticket $ticket): static
    {
        if (!$this->tickets->contains($ticket)) {
            $this->tickets->add($ticket);
        }
        return $this;
    }

    public function retirerTicket(Ticket $ticket): static
    {
        $this->tickets->removeElement($ticket);
        return $this;
    }
}
```

**Ce que Doctrine crée dans la BDD :**
```sql
-- Table de jonction créée automatiquement
CREATE TABLE ticket_etiquette (
    ticket_id INT NOT NULL,
    etiquette_id INT NOT NULL,
    PRIMARY KEY (ticket_id, etiquette_id),
    FOREIGN KEY (ticket_id) REFERENCES ticket(id),
    FOREIGN KEY (etiquette_id) REFERENCES etiquette(id)
);
```

### Tableau récapitulatif des relations

| Relation | Côté propriétaire | Côté inverse | Table créée |
|----------|------------------|--------------|-------------|
| ManyToOne | `#[ORM\ManyToOne]` + `inversedBy` | `#[ORM\OneToMany]` + `mappedBy` | Clé étrangère dans la table propriétaire |
| OneToOne | `#[ORM\OneToOne]` + `JoinColumn` | `#[ORM\OneToOne]` + `mappedBy` | Clé étrangère dans la table propriétaire |
| ManyToMany | `#[ORM\ManyToMany]` + `inversedBy` + `JoinTable` | `#[ORM\ManyToMany]` + `mappedBy` | Table de jonction séparée |

### Mots clés expliqués

| Mot clé | Explication |
|---------|-------------|
| `mappedBy` | "Je suis du côté inverse. La propriété qui me référence dans l'autre entité s'appelle..." |
| `inversedBy` | "Je suis du côté propriétaire. Ma Collection dans l'autre entité s'appelle..." |
| `cascade: ['persist']` | Si je sauvegarde l'entité parent, Doctrine sauvegarde aussi les entités liées |
| `cascade: ['remove']` | Si je supprime l'entité parent, Doctrine supprime aussi les entités liées |
| `orphanRemoval: true` | Supprime les entités enfants qui ne sont plus rattachées à un parent |
| `fetch: 'LAZY'` | Les données liées sont chargées seulement quand on y accède (par défaut) |
| `fetch: 'EAGER'` | Les données liées sont chargées immédiatement avec la requête principale |

---

## 8. Les Callbacks Lifecycle

### Qu'est-ce qu'un Lifecycle Callback ?

Un **Lifecycle Callback** (rappel du cycle de vie) est une méthode qui s'exécute **automatiquement** à un moment précis de la vie d'une entité : avant la création, après la mise à jour, avant la suppression, etc.

**Cas d'usage typiques :**
- Remplir automatiquement `dateCreation` à la création
- Mettre à jour `dateMiseAJour` à chaque modification
- Hasher un mot de passe avant la sauvegarde
- Nettoyer des données avant la suppression

### Les événements disponibles

| Événement | Quand il se déclenche |
|-----------|----------------------|
| `#[ORM\PrePersist]` | Juste avant la première sauvegarde (`INSERT`) |
| `#[ORM\PostPersist]` | Juste après la première sauvegarde |
| `#[ORM\PreUpdate]` | Juste avant une mise à jour (`UPDATE`) |
| `#[ORM\PostUpdate]` | Juste après une mise à jour |
| `#[ORM\PreRemove]` | Juste avant une suppression (`DELETE`) |
| `#[ORM\PostRemove]` | Juste après une suppression |
| `#[ORM\PostLoad]` | Juste après le chargement depuis la BDD |

### Implémentation dans l'entité Ticket

```php
#[ORM\Entity(repositoryClass: TicketRepository::class)]
#[ORM\HasLifecycleCallbacks] // OBLIGATOIRE pour activer les callbacks
class Ticket
{
    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTimeInterface $dateMiseAJour = null;

    #[ORM\Column(type: 'string', nullable: true)]
    private ?string $reference = null;

    // S'exécute automatiquement AVANT la première sauvegarde
    #[ORM\PrePersist]
    public function initialiserDates(): void
    {
        $this->dateCreation = new \DateTime();
        // Génère une référence unique automatiquement
        $this->reference = 'TKT-' . strtoupper(uniqid());
    }

    // S'exécute automatiquement AVANT chaque mise à jour
    #[ORM\PreUpdate]
    public function mettreAJourDate(): void
    {
        $this->dateMiseAJour = new \DateTime();
    }

    // S'exécute automatiquement AVANT la suppression
    #[ORM\PreRemove]
    public function avantSuppression(): void
    {
        // Log ou nettoyage avant suppression
        // Par exemple, archiver le ticket
    }

    // Getters
    public function getDateCreation(): \DateTimeInterface
    {
        return $this->dateCreation;
    }

    public function getDateMiseAJour(): ?\DateTimeInterface
    {
        return $this->dateMiseAJour;
    }

    public function getReference(): ?string
    {
        return $this->reference;
    }
}
```

### Comment les Callbacks fonctionnent en pratique

```php
// Dans le service
$ticket = new Ticket();
$ticket->setTitre('Problème de connexion');
$ticket->setStatut('ouvert');

// Ici, dateCreation et reference ne sont pas encore définis

$this->gestionnaire->persist($ticket);
// PrePersist se déclenche ICI -> dateCreation et reference sont automatiquement remplis

$this->gestionnaire->flush();
// PostPersist se déclenche ICI
```

---

## 9. EntityManager et Repository

### L'EntityManager - Le gestionnaire d'entités

L'**EntityManager** (Gestionnaire d'entités) est le service central de Doctrine. C'est lui qui gère toutes les opérations sur la base de données.

**Méthodes principales :**

| Méthode | Explication |
|---------|-------------|
| `persist($entite)` | Prépare l'entité pour être sauvegardée (ne fait pas encore de requête SQL) |
| `flush()` | Exécute toutes les requêtes SQL en attente |
| `remove($entite)` | Prépare l'entité pour être supprimée |
| `find($classe, $id)` | Recherche une entité par son ID |
| `refresh($entite)` | Recharge l'entité depuis la BDD |
| `clear()` | Vide le cache de l'EntityManager |
| `detach($entite)` | Détache l'entité de l'EntityManager |

```php
// Utilisation dans un service
class TicketService
{
    public function __construct(
        private readonly EntityManagerInterface $gestionnaire
    ) {}

    public function creer(string $titre, string $statut): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($titre);
        $ticket->setStatut($statut);

        $this->gestionnaire->persist($ticket); // Prépare l'INSERT
        $this->gestionnaire->flush();           // Exécute l'INSERT

        return $ticket;
    }

    public function supprimer(Ticket $ticket): void
    {
        $this->gestionnaire->remove($ticket); // Prépare le DELETE
        $this->gestionnaire->flush();          // Exécute le DELETE
    }
}
```

### Le Repository - Le dépôt de données

Un **Repository** (Dépôt) est une classe qui regroupe toutes les requêtes BDD pour une entité. C'est le seul endroit où on écrit des requêtes Doctrine.

**Méthodes héritées de ServiceEntityRepository :**

| Méthode | Explication |
|---------|-------------|
| `find($id)` | Trouve une entité par son ID |
| `findAll()` | Retourne toutes les entités |
| `findBy($criteres)` | Filtre par critères |
| `findOneBy($criteres)` | Trouve une entité par critères |
| `count($criteres)` | Compte les entités |

```php
<?php

namespace App\Repository;

use App\Entity\Ticket;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;
use Doctrine\ORM\Tools\Pagination\Paginator;

class TicketRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registre)
    {
        parent::__construct($registre, Ticket::class);
    }

    // Méthode de sauvegarde réutilisable
    public function sauvegarder(Ticket $ticket, bool $viderCache = false): void
    {
        $this->getEntityManager()->persist($ticket);

        if ($viderCache) {
            $this->getEntityManager()->flush();
        }
    }

    // Méthode de suppression réutilisable
    public function supprimer(Ticket $ticket, bool $viderCache = false): void
    {
        $this->getEntityManager()->remove($ticket);

        if ($viderCache) {
            $this->getEntityManager()->flush();
        }
    }

    // Requête personnalisée avec QueryBuilder
    public function trouverParStatut(string $statut): array
    {
        return $this->createQueryBuilder('t')    // 't' = alias pour l'entité Ticket
            ->andWhere('t.statut = :statut')     // Condition WHERE
            ->setParameter('statut', $statut)    // Valeur du paramètre (protégé contre SQL injection)
            ->orderBy('t.dateCreation', 'DESC')  // Tri
            ->getQuery()
            ->getResult();                        // Retourne un tableau d'entités
    }

    // Recherche avec plusieurs critères
    public function rechercher(string $terme, ?string $statut = null): array
    {
        $constructeur = $this->createQueryBuilder('t')
            ->andWhere('t.titre LIKE :terme OR t.description LIKE :terme')
            ->setParameter('terme', '%' . $terme . '%');

        if ($statut !== null) {
            $constructeur
                ->andWhere('t.statut = :statut')
                ->setParameter('statut', $statut);
        }

        return $constructeur
            ->orderBy('t.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }

    // Pagination pour les listes
    public function trouverAvecPagination(int $page = 1, int $parPage = 10): Paginator
    {
        $constructeur = $this->createQueryBuilder('t')
            ->orderBy('t.dateCreation', 'DESC')
            ->setFirstResult(($page - 1) * $parPage)  // OFFSET
            ->setMaxResults($parPage);                 // LIMIT

        return new Paginator($constructeur);
    }

    // Trouver avec les relations chargées (évite le problème N+1)
    public function trouverAvecProprietaire(): array
    {
        return $this->createQueryBuilder('t')
            ->leftJoin('t.proprietaire', 'u')  // JOIN avec l'utilisateur
            ->addSelect('u')                    // Charge les données de l'utilisateur
            ->getQuery()
            ->getResult();
    }

    // Compter par statut
    public function compterParStatut(): array
    {
        return $this->createQueryBuilder('t')
            ->select('t.statut, COUNT(t.identifiant) as nombre')
            ->groupBy('t.statut')
            ->getQuery()
            ->getResult();
    }

    // DQL - Doctrine Query Language (syntaxe orientée objet)
    public function trouverRecents(int $nombreJours = 7): array
    {
        $dateDebut = new \DateTime('-' . $nombreJours . ' days');

        return $this->createQueryBuilder('t')
            ->where('t.dateCreation >= :dateDebut')
            ->setParameter('dateDebut', $dateDebut)
            ->orderBy('t.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }
}
```

---

## 10. Les migrations Doctrine

### Qu'est-ce qu'une migration ?

Une **migration** est un fichier PHP qui décrit un changement de la structure de la base de données. Elle permet de :
- Versionner les modifications de la BDD
- Appliquer les changements de manière contrôlée
- Revenir en arrière si nécessaire

### Workflow complet avec Doctrine

```bash
# 1. Configurer la base de données dans .env
DATABASE_URL="mysql://utilisateur:motdepasse@127.0.0.1:3306/skillhub_tickets"

# 2. Créer la base de données
php bin/console doctrine:database:create

# 3. Après avoir créé/modifié des entités, générer la migration
php bin/console make:migration

# 4. Vérifier le fichier de migration généré
# (dans migrations/VersionXXXXXXXXXXXXXX.php)

# 5. Appliquer la migration
php bin/console doctrine:migrations:migrate

# 6. Voir l'état des migrations
php bin/console doctrine:migrations:status

# 7. Revenir en arrière (si nécessaire)
php bin/console doctrine:migrations:migrate prev

# Pour le développement : recréer la BDD depuis zéro
php bin/console doctrine:schema:drop --force
php bin/console doctrine:migrations:migrate

# Valider que le schéma correspond aux entités
php bin/console doctrine:schema:validate
```

### Exemple de fichier de migration

```php
<?php

declare(strict_types=1);

namespace DoctrineMigrations;

use Doctrine\DBAL\Schema\Schema;
use Doctrine\Migrations\AbstractMigration;

final class Version20240101120000 extends AbstractMigration
{
    public function getDescription(): string
    {
        return 'Création de la table ticket';
    }

    // Applique la migration (aller)
    public function up(Schema $schema): void
    {
        $this->addSql('CREATE TABLE ticket (
            id INT AUTO_INCREMENT NOT NULL,
            proprietaire_id INT NOT NULL,
            titre VARCHAR(255) NOT NULL,
            statut VARCHAR(50) NOT NULL,
            description LONGTEXT DEFAULT NULL,
            date_creation DATETIME NOT NULL,
            date_mise_a_jour DATETIME DEFAULT NULL,
            PRIMARY KEY(id),
            CONSTRAINT FK_ticket_proprietaire FOREIGN KEY (proprietaire_id) REFERENCES utilisateur(id)
        ) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci ENGINE = InnoDB');
    }

    // Annule la migration (retour arrière)
    public function down(Schema $schema): void
    {
        $this->addSql('DROP TABLE ticket');
    }
}
```

---

## 11. Le CRUD Symfony

### CRUD - Create Read Update Delete

Le **CRUD** regroupe les 4 opérations de base sur les données.

### Générer le CRUD automatiquement

```bash
# Générer tout le CRUD pour une entité
php bin/console make:crud Ticket

# Cela génère :
# - TicketController.php (avec les 5 actions : liste, voir, créer, modifier, supprimer)
# - TicketType.php (formulaire)
# - templates/ticket/ (toutes les vues Twig)
```

### Le contrôleur CRUD complet

```php
<?php

namespace App\Controller;

use App\Entity\Ticket;
use App\Form\TicketType;
use App\Service\TicketService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

#[Route('/tickets', name: 'ticket_')]
class TicketController extends AbstractController
{
    public function __construct(
        private readonly TicketService $serviceTicket
    ) {}

    // Liste tous les tickets
    #[Route('', name: 'liste', methods: ['GET'])]
    public function liste(): Response
    {
        $tickets = $this->serviceTicket->listerTous();

        return $this->render('ticket/liste.html.twig', [
            'tickets' => $tickets,
        ]);
    }

    // Affiche un ticket
    #[Route('/{identifiant}', name: 'voir', methods: ['GET'])]
    public function voir(Ticket $ticket): Response
    {
        return $this->render('ticket/voir.html.twig', [
            'ticket' => $ticket,
        ]);
    }

    // Crée un nouveau ticket
    #[Route('/nouveau', name: 'nouveau', methods: ['GET', 'POST'])]
    public function nouveau(Request $requete): Response
    {
        $formulaire = $this->createForm(TicketType::class);
        $formulaire->handleRequest($requete);

        if ($formulaire->isSubmitted() && $formulaire->isValid()) {
            $ticket = $this->serviceTicket->creer($formulaire->getData());

            $this->addFlash('succes', 'Ticket créé avec succès !');
            return $this->redirectToRoute('ticket_voir', ['identifiant' => $ticket->getIdentifiant()]);
        }

        return $this->render('ticket/nouveau.html.twig', [
            'formulaire' => $formulaire,
        ]);
    }

    // Modifie un ticket existant
    #[Route('/{identifiant}/modifier', name: 'modifier', methods: ['GET', 'POST'])]
    public function modifier(Request $requete, Ticket $ticket): Response
    {
        $formulaire = $this->createForm(TicketType::class, $ticket);
        $formulaire->handleRequest($requete);

        if ($formulaire->isSubmitted() && $formulaire->isValid()) {
            $this->serviceTicket->modifier($ticket);

            $this->addFlash('succes', 'Ticket modifié avec succès !');
            return $this->redirectToRoute('ticket_voir', ['identifiant' => $ticket->getIdentifiant()]);
        }

        return $this->render('ticket/modifier.html.twig', [
            'ticket' => $ticket,
            'formulaire' => $formulaire,
        ]);
    }

    // Supprime un ticket
    #[Route('/{identifiant}/supprimer', name: 'supprimer', methods: ['POST'])]
    public function supprimer(Request $requete, Ticket $ticket): Response
    {
        // Vérification du token CSRF pour éviter les attaques
        if ($this->isCsrfTokenValid('supprimer' . $ticket->getIdentifiant(), $requete->getPayload()->getString('_token'))) {
            $this->serviceTicket->supprimer($ticket);
            $this->addFlash('succes', 'Ticket supprimé.');
        }

        return $this->redirectToRoute('ticket_liste');
    }
}
```

### Routes générées

| URL | Méthode HTTP | Action |
|-----|-------------|--------|
| `/tickets` | GET | Liste des tickets |
| `/tickets/nouveau` | GET | Affiche le formulaire de création |
| `/tickets/nouveau` | POST | Traite le formulaire de création |
| `/tickets/{id}` | GET | Affiche un ticket |
| `/tickets/{id}/modifier` | GET | Affiche le formulaire de modification |
| `/tickets/{id}/modifier` | POST | Traite la modification |
| `/tickets/{id}/supprimer` | POST | Supprime le ticket |

```bash
# Voir toutes les routes de l'application
php bin/console debug:router

# Voir une route spécifique
php bin/console debug:router ticket_liste
```

---

## 12. Les formulaires Symfony

### Qu'est-ce qu'un formulaire Symfony ?

Les formulaires Symfony gèrent :
- L'affichage du formulaire HTML
- La réception et la validation des données
- La transformation des données (string vers DateTime, etc.)

### Créer un formulaire

```bash
# Créer un type de formulaire
php bin/console make:form TicketType Ticket
```

### Le formulaire TicketType

```php
<?php

namespace App\Form;

use App\Entity\Ticket;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\ChoiceType;
use Symfony\Component\Form\Extension\Core\Type\TextareaType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;
use Symfony\Component\Validator\Constraints\Length;
use Symfony\Component\Validator\Constraints\NotBlank;

class TicketType extends AbstractType
{
    public function buildForm(FormBuilderInterface $constructeur, array $options): void
    {
        $constructeur
            ->add('titre', TextType::class, [
                'label' => 'Titre du ticket',
                'attr' => ['placeholder' => 'Décrivez votre problème en quelques mots'],
                'constraints' => [
                    new NotBlank(['message' => 'Le titre est obligatoire']),
                    new Length(['min' => 3, 'max' => 255]),
                ],
            ])
            ->add('statut', ChoiceType::class, [
                'label' => 'Statut',
                'choices' => [
                    'Ouvert'    => 'ouvert',
                    'En cours'  => 'en_cours',
                    'Fermé'     => 'ferme',
                ],
            ])
            ->add('description', TextareaType::class, [
                'label' => 'Description détaillée',
                'required' => false,
                'attr' => ['rows' => 5],
            ]);
    }

    public function configureOptions(OptionsResolver $resolveur): void
    {
        $resolveur->setDefaults([
            'data_class' => Ticket::class,  // Lie le formulaire à l'entité Ticket
        ]);
    }
}
```

### Afficher le formulaire dans Twig

```twig
{# templates/ticket/nouveau.html.twig #}
{% extends 'base.html.twig' %}

{% block title %}Nouveau ticket{% endblock %}

{% block body %}
    <h1>Créer un ticket</h1>

    {{ form_start(formulaire) }}

        {{ form_row(formulaire.titre) }}
        {{ form_row(formulaire.statut) }}
        {{ form_row(formulaire.description) }}

        <button type="submit" class="btn btn-primary">Créer le ticket</button>

    {{ form_end(formulaire) }}
{% endblock %}
```

---

## 13. Les DTO - Data Transfer Object

### Qu'est-ce qu'un DTO ?

Un **DTO** (Data Transfer Object = Objet de transfert de données) est un objet simple qui transporte des données d'une couche à une autre.

**Pourquoi utiliser des DTO ?**
- Éviter d'exposer directement l'entité (sécurité)
- Contrôler exactement quelles données entrent et sortent
- Permettre des validations spécifiques à chaque cas d'usage
- Séparer les données API des données BDD

### DTO d'entrée (création)

```php
<?php

namespace App\DTO;

use Symfony\Component\Validator\Constraints as Assert;

class CreerTicketDTO
{
    public function __construct(
        #[Assert\NotBlank(message: 'Le titre est obligatoire')]
        #[Assert\Length(min: 3, max: 255)]
        public readonly string $titre = '',

        #[Assert\Choice(choices: ['ouvert', 'ferme', 'en_cours'])]
        public readonly string $statut = 'ouvert',

        public readonly ?string $description = null,
    ) {}
}
```

### DTO de sortie (réponse API)

```php
<?php

namespace App\DTO;

use App\Entity\Ticket;

class TicketReponseDTO
{
    public int $identifiant;
    public string $titre;
    public string $statut;
    public ?string $description;
    public string $dateCreation;
    public ?string $dateMiseAJour;

    // Fabrique un DTO depuis une entité
    public static function depuisEntite(Ticket $ticket): self
    {
        $dto = new self();
        $dto->identifiant    = $ticket->getIdentifiant();
        $dto->titre          = $ticket->getTitre();
        $dto->statut         = $ticket->getStatut();
        $dto->description    = $ticket->getDescription();
        $dto->dateCreation   = $ticket->getDateCreation()->format('Y-m-d H:i:s');
        $dto->dateMiseAJour  = $ticket->getDateMiseAJour()?->format('Y-m-d H:i:s');

        return $dto;
    }
}
```

### Utilisation dans le service

```php
class TicketService
{
    public function creerDepuisDTO(CreerTicketDTO $dto): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($dto->titre);
        $ticket->setStatut($dto->statut);
        $ticket->setDescription($dto->description);

        $this->depotTicket->sauvegarder($ticket, viderCache: true);

        return $ticket;
    }
}
```

---

## 14. Les Services et l'injection de dépendances

### Qu'est-ce que l'injection de dépendances ?

L'**injection de dépendances** est un patron de conception où les objets dont une classe a besoin (ses dépendances) sont fournis de l'extérieur plutôt que créés à l'intérieur.

**Sans injection :**
```php
// MAUVAIS : la classe crée elle-même ses dépendances
class TicketService
{
    private TicketRepository $depot;

    public function __construct()
    {
        $this->depot = new TicketRepository(); // Couplage fort, difficile à tester
    }
}
```

**Avec injection :**
```php
// BON : les dépendances sont injectées par le constructeur
class TicketService
{
    public function __construct(
        private readonly TicketRepository $depot,      // Injecté automatiquement par Symfony
        private readonly LoggerInterface $journaliser  // Injecté automatiquement
    ) {}
}
```

Symfony gère automatiquement l'injection grâce au **conteneur de services**.

### Service complet

```php
<?php

namespace App\Service;

use App\DTO\CreerTicketDTO;
use App\Entity\Ticket;
use App\Repository\TicketRepository;
use Psr\Log\LoggerInterface;

class TicketService
{
    public function __construct(
        private readonly TicketRepository $depotTicket,
        private readonly LoggerInterface  $journaliser
    ) {}

    public function listerTous(): array
    {
        return $this->depotTicket->findAll();
    }

    public function trouverParId(int $identifiant): Ticket
    {
        $ticket = $this->depotTicket->find($identifiant);

        if ($ticket === null) {
            throw new \InvalidArgumentException('Ticket introuvable : ' . $identifiant);
        }

        return $ticket;
    }

    public function creer(CreerTicketDTO $dto): Ticket
    {
        $ticket = new Ticket();
        $ticket->setTitre($dto->titre);
        $ticket->setStatut($dto->statut);
        $ticket->setDescription($dto->description);

        $this->depotTicket->sauvegarder($ticket, viderCache: true);

        $this->journaliser->info('Ticket créé', [
            'identifiant' => $ticket->getIdentifiant(),
            'titre'       => $ticket->getTitre(),
        ]);

        return $ticket;
    }

    public function modifier(Ticket $ticket): void
    {
        $this->depotTicket->sauvegarder($ticket, viderCache: true);
    }

    public function supprimer(Ticket $ticket): void
    {
        $this->depotTicket->supprimer($ticket, viderCache: true);

        $this->journaliser->info('Ticket supprimé', [
            'identifiant' => $ticket->getIdentifiant(),
        ]);
    }
}
```

### Configuration des services (config/services.yaml)

```yaml
# config/services.yaml
services:
    # Configuration par défaut : autowiring = injection automatique
    _defaults:
        autowire: true      # Symfony détecte automatiquement les dépendances
        autoconfigure: true # Configure automatiquement les tags (EventListener, etc.)

    # Charge tous les services du dossier src/ automatiquement
    App\:
        resource: '../src/'
        exclude:
            - '../src/DependencyInjection/'
            - '../src/Entity/'
            - '../src/Kernel.php'

    # Configuration manuelle d'un service (si nécessaire)
    App\Service\TicketService:
        arguments:
            $depotTicket: '@App\Repository\TicketRepository'
```

---

## 15. Les Fixtures

### Qu'est-ce que les Fixtures ?

Les **Fixtures** (données de test) permettent de remplir la base de données avec des données de test cohérentes. Utile pour :
- Le développement (avoir des données sans saisie manuelle)
- Les tests (partir d'un état connu)
- La démonstration

### Installation

```bash
composer require --dev doctrine/doctrine-fixtures-bundle
```

### Créer des Fixtures

```php
<?php

namespace App\DataFixtures;

use App\Entity\Ticket;
use App\Entity\Utilisateur;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;
use Faker\Factory;

class TicketFixtures extends Fixture
{
    // Constantes pour référencer les fixtures entre elles
    public const REFERENCE_TICKET_OUVERT = 'ticket-ouvert';
    public const REFERENCE_TICKET_FERME  = 'ticket-ferme';

    public function load(ObjectManager $gestionnaire): void
    {
        $faker = Factory::create('fr_FR'); // Données réalistes en français

        // Créer des utilisateurs de test
        $utilisateur = new Utilisateur();
        $utilisateur->setNom('Jean Dupont');
        $utilisateur->setEmail('jean.dupont@example.com');
        $gestionnaire->persist($utilisateur);

        // Créer des tickets de test
        $titresTickets = [
            'Impossible de se connecter',
            'Page d\'accueil lente',
            'Erreur 500 sur le profil',
            'Formulaire de contact bloqué',
            'PDF non téléchargeable',
        ];

        foreach ($titresTickets as $index => $titre) {
            $ticket = new Ticket();
            $ticket->setTitre($titre);
            $ticket->setStatut($faker->randomElement(['ouvert', 'ferme', 'en_cours']));
            $ticket->setDescription($faker->paragraph());
            $ticket->setProprietaire($utilisateur);

            $gestionnaire->persist($ticket);

            // Stocker une référence pour l'utiliser dans d'autres fixtures
            if ($index === 0) {
                $this->addReference(self::REFERENCE_TICKET_OUVERT, $ticket);
            }
        }

        $gestionnaire->flush();
    }
}
```

### Charger les Fixtures

```bash
# Installer Faker pour des données réalistes
composer require --dev fakerphp/faker

# Charger les fixtures (ATTENTION : purge la BDD)
php bin/console doctrine:fixtures:load

# Charger sans confirmation
php bin/console doctrine:fixtures:load --no-interaction

# Ajouter sans purger la BDD
php bin/console doctrine:fixtures:load --append
```

---

## 16. La sécurité et l'authentification

### Installer les composants de sécurité

```bash
# Installer le bundle de sécurité
composer require symfony/security-bundle

# Créer le système d'authentification
php bin/console make:user         # Crée l'entité Utilisateur
php bin/console make:auth         # Crée le formulaire de connexion
php bin/console make:registration-form  # Crée le formulaire d'inscription
```

### Configuration security.yaml

```yaml
# config/packages/security.yaml
security:
    # Définit comment les mots de passe sont hashés
    password_hashers:
        App\Entity\Utilisateur:
            algorithm: auto  # bcrypt par défaut (très sécurisé)

    # Fournisseurs d'utilisateurs
    providers:
        fournisseur_app:
            entity:
                class: App\Entity\Utilisateur
                property: email  # Champ utilisé pour identifier l'utilisateur

    # Pare-feux (zones de l'application)
    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false  # Pas de sécurité sur les outils de dev

        main:
            lazy: true
            provider: fournisseur_app
            form_login:
                login_path: app_connexion      # Route du formulaire de connexion
                check_path: app_connexion      # Route de vérification
                default_target_path: ticket_liste  # Redirection après connexion
            logout:
                path: app_deconnexion          # Route de déconnexion

    # Contrôle d'accès par URL
    access_control:
        - { path: ^/connexion, roles: PUBLIC_ACCESS }    # Page de connexion accessible à tous
        - { path: ^/inscription, roles: PUBLIC_ACCESS }  # Inscription accessible à tous
        - { path: ^/admin, roles: ROLE_ADMIN }           # Zone admin réservée
        - { path: ^/, roles: ROLE_USER }                 # Tout le reste nécessite d'être connecté
```

### L'entité Utilisateur

```php
<?php

namespace App\Entity;

use App\Repository\UtilisateurRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;

#[ORM\Entity(repositoryClass: UtilisateurRepository::class)]
#[ORM\Table(name: 'utilisateur')]
class Utilisateur implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 180, unique: true)]
    private string $email = '';

    // Rôles de l'utilisateur (ex: ['ROLE_USER', 'ROLE_ADMIN'])
    #[ORM\Column(type: 'json')]
    private array $roles = [];

    // Mot de passe hashé (jamais le mot de passe en clair)
    #[ORM\Column]
    private string $motDePasseHash = '';

    public function getUserIdentifier(): string
    {
        return $this->email;  // Identifiant unique = email
    }

    public function getRoles(): array
    {
        $roles = $this->roles;
        $roles[] = 'ROLE_USER';  // Tout utilisateur a au moins ROLE_USER
        return array_unique($roles);
    }

    public function setRoles(array $roles): static
    {
        $this->roles = $roles;
        return $this;
    }

    public function getPassword(): string
    {
        return $this->motDePasseHash;
    }

    public function setPassword(string $motDePasseHash): static
    {
        $this->motDePasseHash = $motDePasseHash;
        return $this;
    }

    public function eraseCredentials(): void
    {
        // Efface les données sensibles temporaires
    }

    public function getEmail(): string { return $this->email; }
    public function setEmail(string $email): static { $this->email = $email; return $this; }
    public function getIdentifiant(): ?int { return $this->identifiant; }
}
```

### Protéger des routes dans le contrôleur

```php
use Symfony\Component\Security\Http\Attribute\IsGranted;

// Protéger toute une classe contrôleur
#[IsGranted('ROLE_USER')]
class TicketController extends AbstractController
{
    // Protéger une seule méthode
    #[IsGranted('ROLE_ADMIN')]
    #[Route('/tickets/{id}/supprimer', name: 'ticket_supprimer', methods: ['POST'])]
    public function supprimer(Ticket $ticket): Response
    {
        // Seulement les admins peuvent supprimer
    }

    // Vérification manuelle dans le code
    public function modifier(Ticket $ticket): Response
    {
        // Vérifier que l'utilisateur connecté est le propriétaire
        if ($ticket->getProprietaire() !== $this->getUser()) {
            throw $this->createAccessDeniedException('Vous ne pouvez pas modifier ce ticket.');
        }
    }
}
```

### Hasher un mot de passe dans un service

```php
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

class InscriptionService
{
    public function __construct(
        private readonly UserPasswordHasherInterface $hacheurMotDePasse
    ) {}

    public function inscrire(Utilisateur $utilisateur, string $motDePasseBrut): void
    {
        $motDePasseHash = $this->hacheurMotDePasse->hashPassword(
            $utilisateur,
            $motDePasseBrut  // Le mot de passe en clair (jamais stocké)
        );

        $utilisateur->setPassword($motDePasseHash);
        // Maintenant le mot de passe hashé est stocké en BDD
    }
}
```

---

## 17. Les tests unitaires et fonctionnels

### Installation

```bash
# PHPUnit est inclus avec Symfony
composer require --dev symfony/test-pack

# Lancer tous les tests
php bin/phpunit

# Lancer avec verbose
php bin/phpunit --verbose

# Lancer un fichier de test spécifique
php bin/phpunit tests/Unit/TicketTest.php

# Lancer une méthode de test spécifique
php bin/phpunit --filter testCreerTicket
```

### Test unitaire - Tester l'entité

```php
<?php

namespace App\Tests\Unit;

use App\Entity\Ticket;
use PHPUnit\Framework\TestCase;

class TicketTest extends TestCase
{
    // Chaque méthode commençant par "test" est un test
    public function testCreationTicketAvecValeursParDefaut(): void
    {
        $ticket = new Ticket();

        // assertEqual : vérifie que les deux valeurs sont égales
        $this->assertEquals('ouvert', $ticket->getStatut());
        $this->assertEquals('', $ticket->getTitre());
        $this->assertNull($ticket->getDescription());
    }

    public function testSetterTitre(): void
    {
        $ticket = new Ticket();
        $ticket->setTitre('Problème de connexion');

        $this->assertEquals('Problème de connexion', $ticket->getTitre());
    }

    public function testFermerTicket(): void
    {
        $ticket = new Ticket();
        $ticket->setStatut('ouvert');

        $this->assertTrue($ticket->estOuvert());

        $ticket->fermer();

        $this->assertEquals('ferme', $ticket->getStatut());
        $this->assertFalse($ticket->estOuvert());
    }

    public function testFluentInterface(): void
    {
        $ticket = new Ticket();

        // Le retour de static permet le chaînage
        $resultat = $ticket->setTitre('Test')->setStatut('ouvert');

        $this->assertSame($ticket, $resultat);
    }
}
```

### Test fonctionnel - Tester une route

```php
<?php

namespace App\Tests\Functional;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class TicketControllerTest extends WebTestCase
{
    public function testListeTicketsRepondOk(): void
    {
        // Crée un client HTTP de test
        $client = static::createClient();

        // Envoie une requête GET
        $client->request('GET', '/tickets');

        // Vérifie le code HTTP
        $this->assertResponseIsSuccessful(); // Code 200

        // Vérifie le contenu de la réponse
        $this->assertSelectorExists('table');
        $this->assertSelectorTextContains('h1', 'Liste des tickets');
    }

    public function testCreerTicketGet(): void
    {
        $client = static::createClient();
        $client->request('GET', '/tickets/nouveau');

        $this->assertResponseIsSuccessful();
        $this->assertSelectorExists('form');
    }

    public function testCreerTicketPost(): void
    {
        $client = static::createClient();

        // Soumettre un formulaire
        $client->request('POST', '/tickets/nouveau', [
            'ticket' => [
                'titre'  => 'Ticket de test',
                'statut' => 'ouvert',
            ],
        ]);

        // Après création, on est redirigé
        $this->assertResponseRedirects();
    }

    public function testTicketInexistant(): void
    {
        $client = static::createClient();
        $client->request('GET', '/tickets/99999');

        $this->assertResponseStatusCodeSame(404);
    }
}
```

---

## 18. SQL vs NoSQL et MongoDB

### SQL - Base de données relationnelle

**SQL** (Structured Query Language) stocke les données dans des **tables** avec des **relations** strictes.

**Exemples :** MySQL, PostgreSQL, MariaDB, SQLite

**Quand utiliser SQL :**
- Données structurées et cohérentes
- Relations complexes entre les données
- Besoin de transactions
- Intégrité des données critique (finance, e-commerce)

```sql
-- Exemple SQL
SELECT t.titre, t.statut, u.nom
FROM ticket t
JOIN utilisateur u ON t.proprietaire_id = u.id
WHERE t.statut = 'ouvert'
ORDER BY t.date_creation DESC;
```

### NoSQL - Base de données non relationnelle

**NoSQL** (Not Only SQL) stocke les données sous forme de **documents**, **paires clé-valeur**, ou **graphes**.

**Exemples :** MongoDB (documents), Redis (clé-valeur), Neo4j (graphes)

**Quand utiliser NoSQL :**
- Données non structurées ou changeantes
- Besoins de performance et scalabilité élevée
- Structure de données flexible
- Logs, sessions, cache

### MongoDB avec Symfony (Doctrine ODM)

```bash
# Installer le bundle MongoDB pour Symfony
composer require doctrine/mongodb-odm-bundle

# Configuration dans config/packages/doctrine_mongodb.yaml
```

```php
<?php

namespace App\Document;

use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

// Avec MongoDB, on utilise "Document" au lieu de "Entity"
#[ODM\Document(collection: 'journaux')]
class JournalActivite
{
    #[ODM\Id]
    private ?string $identifiant = null;

    #[ODM\Field(type: 'string')]
    private string $action = '';

    #[ODM\Field(type: 'int')]
    private int $ticketId = 0;

    #[ODM\Field(type: 'date')]
    private \DateTime $date;

    // MongoDB stocke des documents flexibles (pas de schéma fixe)
    #[ODM\Field(type: 'hash')]
    private array $donnees = [];

    public function __construct()
    {
        $this->date = new \DateTime();
    }

    // Getters et setters
    public function getIdentifiant(): ?string { return $this->identifiant; }
    public function getAction(): string { return $this->action; }
    public function setAction(string $action): static { $this->action = $action; return $this; }
    public function getDonnees(): array { return $this->donnees; }
    public function setDonnees(array $donnees): static { $this->donnees = $donnees; return $this; }
}
```

### Tableau comparatif

| Critère | SQL (MySQL) | NoSQL (MongoDB) |
|---------|-------------|-----------------|
| Structure | Tables avec colonnes fixes | Documents flexibles (JSON) |
| Relations | JOIN entre tables | Documents imbriqués |
| Schéma | Fixe (migrations obligatoires) | Flexible (pas de migrations) |
| Transactions | Oui | Oui (depuis v4) |
| Performance | Excellent pour les jointures | Excellent pour les lectures simples |
| Cas d'usage | Données structurées, relations | Logs, cache, données flexibles |

---

## 19. Tableau complet des commandes Symfony

### Commandes de base

```bash
# Créer un projet
symfony new mon-projet --version="7.4.*" --webapp

# Lancer le serveur
symfony serve -d
symfony serve --stop

# Voir les variables d'environnement
symfony var:export

# Ouvrir le projet dans le navigateur
symfony open:local
```

### Commandes make (génération de code)

```bash
php bin/console make:entity          # Créer/modifier une entité
php bin/console make:controller      # Créer un contrôleur
php bin/console make:crud            # Générer le CRUD complet
php bin/console make:form            # Créer un formulaire
php bin/console make:repository      # Créer un repository
php bin/console make:service         # Créer un service
php bin/console make:user            # Créer l'entité Utilisateur
php bin/console make:auth            # Créer l'authentification
php bin/console make:registration-form # Formulaire d'inscription
php bin/console make:test            # Créer un fichier de test
php bin/console make:fixture         # Créer des fixtures
php bin/console make:migration       # Générer une migration
```

### Commandes Doctrine

```bash
php bin/console doctrine:database:create          # Créer la BDD
php bin/console doctrine:database:drop --force    # Supprimer la BDD
php bin/console make:migration                    # Générer une migration
php bin/console doctrine:migrations:migrate       # Appliquer les migrations
php bin/console doctrine:migrations:status        # État des migrations
php bin/console doctrine:migrations:migrate prev  # Annuler la dernière migration
php bin/console doctrine:schema:validate          # Valider le schéma
php bin/console doctrine:schema:update --force    # Mettre à jour sans migration
php bin/console doctrine:fixtures:load            # Charger les fixtures
php bin/console doctrine:query:sql "SELECT * FROM ticket" # Requête SQL directe
```

### Commandes de debug

```bash
php bin/console debug:router          # Lister toutes les routes
php bin/console debug:container       # Lister tous les services
php bin/console debug:autowiring      # Voir l'autowiring disponible
php bin/console debug:config          # Voir la configuration
php bin/console debug:event-dispatcher # Lister les événements
php bin/console debug:twig            # Informations Twig
```

### Commandes de cache

```bash
php bin/console cache:clear           # Vider le cache
php bin/console cache:warmup          # Préchauffer le cache
```

### Commandes de sécurité

```bash
php bin/console security:check        # Vérifier les vulnérabilités
php bin/console debug:firewall        # Voir la configuration du pare-feu
```

### Commandes de test

```bash
php bin/phpunit                       # Lancer tous les tests
php bin/phpunit --verbose             # Mode verbeux
php bin/phpunit --filter nomTest      # Lancer un test spécifique
php bin/phpunit tests/Unit/           # Lancer un dossier de tests
```
