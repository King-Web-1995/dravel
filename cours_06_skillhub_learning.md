# Cours 06 - SkillHub Learning : Guide d'implémentation complet
## Sujet d'examen EC03 - Gestion des formations

> Symfony 7.4 LTS | Architecture DDD | Principes SOLID et DRY | MySQL + MongoDB

---

## Table des matières

1. [Analyse du domaine métier](#1-analyse-du-domaine-métier)
2. [Architecture DDD en couches](#2-architecture-ddd-en-couches)
3. [C7 - Environnement de développement](#3-c7---environnement-de-développement)
4. [C10 - Schéma SQL normalisé](#4-c10---schéma-sql-normalisé)
5. [Couche Domaine - Entités riches et interfaces](#5-couche-domaine---entités-riches-et-interfaces)
6. [Couche Application - DTO et services](#6-couche-application---dto-et-services)
7. [Couche Infrastructure - Implémentations Doctrine](#7-couche-infrastructure---implémentations-doctrine)
8. [Couche Présentation - Contrôleurs API v1 et v2](#8-couche-présentation---contrôleurs-api-v1-et-v2)
9. [C9 - Authentification JWT complète](#9-c9---authentification-jwt-complète)
10. [C11 - MongoDB pour les journaux](#10-c11---mongodb-pour-les-journaux)
11. [C12 - Arbitrage SQL vs NoSQL](#11-c12---arbitrage-sql-vs-nosql)
12. [C13 - Stratégie de sauvegarde](#12-c13---stratégie-de-sauvegarde)
13. [Tests unitaires et fonctionnels](#13-tests-unitaires-et-fonctionnels)
14. [Checklist C7 à C13](#14-checklist-c7-à-c13)

---

## 1. Analyse du domaine métier

SkillHub Learning gère les **formations** au sein d'une organisation. Les acteurs sont :
- **Formateur** : crée et anime des formations
- **Apprenant** : s'inscrit et suit des formations
- **Administrateur** : gère la plateforme complète

### Entités du domaine

| Entité | Responsabilité | Relations |
|--------|---------------|-----------|
| `Formation` | Cours ou programme pédagogique | Appartient à une Categorie, animée par un Formateur |
| `Categorie` | Thème de regroupement | Regroupe plusieurs Formations |
| `Competence` | Savoir-faire acquis | Couverte par plusieurs Formations |
| `Module` | Partie d'une Formation | Appartient à une Formation |
| `Inscription` | Participation d'un Apprenant | Lie Apprenant et Formation |
| `Utilisateur` | Personne connectée | Peut être Formateur ou Apprenant |

---

## 2. Architecture DDD en couches

### Principe DDD (Domain-Driven Design)

DDD organise le code en 4 couches indépendantes :

```
┌─────────────────────────────────────┐
│  Présentation (Controller, Form)     │ ← Reçoit les requêtes HTTP
├─────────────────────────────────────┤
│  Application (Service, DTO)          │ ← Orchestre les cas d'utilisation
├─────────────────────────────────────┤
│  Domaine (Entity, Interface, VO)     │ ← Règles métier pures
├─────────────────────────────────────┤
│  Infrastructure (Repository, JWT)    │ ← Technique (BDD, email, JWT)
└─────────────────────────────────────┘
```

### Principes SOLID appliqués

| Principe | Signification | Application dans le projet |
|----------|--------------|---------------------------|
| **S** - Single Responsibility | Chaque classe a une seule responsabilité | `FormationService` gère les formations, `InscriptionService` gère les inscriptions |
| **O** - Open/Closed | Ouvert à l'extension, fermé à la modification | `DepotFormationInterface` permet de changer de BDD sans toucher aux services |
| **L** - Liskov Substitution | Les sous-classes remplacent les parents | `FormationRepository` implémente `DepotFormationInterface` et est interchangeable |
| **I** - Interface Segregation | Interfaces spécifiques plutôt que générales | `DepotFormationInterface` distinct de `DepotInscriptionInterface` |
| **D** - Dependency Inversion | Dépendre des abstractions, pas des implémentations | Les services reçoivent des interfaces, jamais des classes concrètes |

### Structure des dossiers

```
src/
├── Domain/
│   ├── Entity/
│   │   ├── Utilisateur.php
│   │   ├── Formation.php
│   │   ├── Categorie.php
│   │   ├── Competence.php
│   │   ├── Module.php
│   │   └── Inscription.php
│   ├── Repository/
│   │   ├── DepotFormationInterface.php
│   │   └── DepotInscriptionInterface.php
│   └── Exception/
│       ├── FormationCompleteException.php
│       └── InscriptionDejaPresenteException.php
├── Application/
│   ├── DTO/
│   │   ├── Entree/
│   │   │   ├── CreerFormationDTO.php
│   │   │   └── InscrireApprenantDTO.php
│   │   └── Sortie/
│   │       ├── FormationReponseDTO.php
│   │       └── PageResultatDTO.php
│   └── Service/
│       ├── FormationService.php
│       ├── InscriptionService.php
│       └── JournalService.php
├── Infrastructure/
│   ├── Repository/
│   │   ├── FormationRepository.php
│   │   └── InscriptionRepository.php
│   └── Document/
│       └── JournalActivite.php
└── Presentation/
    └── Controller/
        ├── Web/
        │   └── FormationController.php
        └── Api/
            ├── AbstractApiController.php
            ├── V1/
            │   └── FormationController.php
            └── V2/
                └── FormationController.php
```

### Principe DRY appliqué

DRY (Don't Repeat Yourself) : chaque logique n'est écrite qu'une seule fois.

```php
// ❌ MAUVAIS - code dupliqué dans chaque contrôleur
class FormationController {
    public function liste() {
        return new JsonResponse(['donnees' => ..., 'pagination' => ...]);
    }
}
class InscriptionController {
    public function liste() {
        return new JsonResponse(['donnees' => ..., 'pagination' => ...]); // répété !
    }
}

// ✅ BON - méthode partagée dans un contrôleur abstrait
abstract class AbstractApiController extends AbstractController {
    protected function reponsePagee(PageResultatDTO $page): JsonResponse {
        return $this->json($page->versTableau()); // une seule fois, réutilisé partout
    }
}
```

---

## 3. C7 - Environnement de développement

### Installation (Cr7.1 - installation exacte)

```bash
# Vérifier les prérequis
php -v          # PHP 8.2 minimum
composer -V     # Composer installé
symfony -V      # Symfony CLI installée

# Créer le projet Symfony 7.4 LTS
symfony new skillhub-learning --version="7.4.*" --webapp

cd skillhub-learning

# Vérifier la compatibilité
symfony check:requirements
```

### Dépendances (Cr7.2 - utilisation du terminal)

```bash
# Doctrine ORM (base de données relationnelle MySQL)
composer require doctrine/orm doctrine/doctrine-bundle

# Doctrine MongoDB ODM (base de données documents)
composer require doctrine/mongodb-odm-bundle

# Sécurité Symfony
composer require symfony/security-bundle

# JWT (JSON Web Token) pour l'API
composer require lexik/jwt-authentication-bundle

# Sérialiseur (transformation entité <-> JSON)
composer require symfony/serializer symfony/property-access

# Validateur
composer require symfony/validator

# Documentation Swagger / OpenAPI
composer require nelmio/api-doc-bundle

# Fixtures (données de test)
composer require --dev doctrine/doctrine-fixtures-bundle fakerphp/faker

# Tests PHPUnit
composer require --dev symfony/test-pack
```

### Variables d'environnement (.env)

```dotenv
# .env
APP_ENV=dev
APP_SECRET=remplacez_par_une_valeur_aleatoire_longue_en_production

# Base de données MySQL (SQL)
DATABASE_URL="mysql://root:@127.0.0.1:3306/skillhub_learning?serverVersion=8.0&charset=utf8mb4"

# Base de données MongoDB (NoSQL - pour les journaux)
MONGODB_URL=mongodb://127.0.0.1:27017
MONGODB_DB=skillhub_learning_logs

# JWT - Clés asymétriques RSA
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=choisir_une_phrase_secrete_robuste
JWT_TTL=3600
```

### Configuration IDE VS Code (Cr7.3)

```json
// .vscode/extensions.json
{
  "recommendations": [
    "bmewburn.vscode-intelephense-client",
    "neilbrayfield.php-docblocker",
    "eamodio.gitlens",
    "rangav.vscode-thunder-client",
    "redhat.vscode-yaml",
    "ms-azuretools.vscode-docker"
  ]
}
```

```json
// .vscode/settings.json
{
  "php.validate.executablePath": "/usr/bin/php",
  "editor.formatOnSave": true,
  "editor.tabSize": 4,
  "files.associations": { "*.yaml": "yaml" }
}
```

---

## 4. C10 - Schéma SQL normalisé

### Normalisation 3NF (Cr10.2)

Le schéma respecte la 3ème Forme Normale :
- **1NF** : chaque colonne contient une valeur atomique (pas de liste dans une cellule)
- **2NF** : chaque colonne dépend entièrement de la clé primaire
- **3NF** : pas de dépendance transitive (le nom du formateur n'est pas dans la table `formation`)

### Script SQL complet

```sql
-- Désactiver les vérifications de clés étrangères pendant la création
SET FOREIGN_KEY_CHECKS = 0;

CREATE TABLE utilisateur (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    email         VARCHAR(180)  NOT NULL UNIQUE,
    roles         JSON          NOT NULL DEFAULT ('["ROLE_USER"]'),
    mot_de_passe  VARCHAR(255)  NOT NULL,
    nom           VARCHAR(100)  NOT NULL,
    prenom        VARCHAR(100)  NOT NULL,
    date_creation DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE categorie (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    libelle     VARCHAR(100) NOT NULL UNIQUE,
    description TEXT         NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE competence (
    id      INT AUTO_INCREMENT PRIMARY KEY,
    libelle VARCHAR(150) NOT NULL UNIQUE,
    niveau  ENUM('debutant','intermediaire','avance') NOT NULL DEFAULT 'debutant'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE formation (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    titre         VARCHAR(255)      NOT NULL,
    description   TEXT              NULL,
    duree_heures  INT               NOT NULL DEFAULT 0,
    date_debut    DATE              NULL,
    date_fin      DATE              NULL,
    capacite_max  INT               NOT NULL DEFAULT 20,
    statut        ENUM('brouillon','publiee','archivee') NOT NULL DEFAULT 'brouillon',
    prix          DECIMAL(8,2)      NOT NULL DEFAULT 0.00,
    date_creation DATETIME          NOT NULL DEFAULT CURRENT_TIMESTAMP,
    date_maj      DATETIME          NULL,
    categorie_id  INT               NULL,
    formateur_id  INT               NOT NULL,
    FOREIGN KEY (categorie_id)  REFERENCES categorie(id)   ON DELETE SET NULL,
    FOREIGN KEY (formateur_id)  REFERENCES utilisateur(id) ON DELETE CASCADE,
    INDEX idx_statut    (statut),
    INDEX idx_formateur (formateur_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Table de jonction ManyToMany : formation <-> compétence
CREATE TABLE formation_competence (
    formation_id  INT NOT NULL,
    competence_id INT NOT NULL,
    PRIMARY KEY (formation_id, competence_id),
    FOREIGN KEY (formation_id)  REFERENCES formation(id)  ON DELETE CASCADE,
    FOREIGN KEY (competence_id) REFERENCES competence(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE module (
    id           INT AUTO_INCREMENT PRIMARY KEY,
    titre        VARCHAR(255) NOT NULL,
    contenu      TEXT         NULL,
    duree_min    INT          NOT NULL DEFAULT 60,
    ordre        INT          NOT NULL DEFAULT 1,
    formation_id INT          NOT NULL,
    FOREIGN KEY (formation_id) REFERENCES formation(id) ON DELETE CASCADE,
    INDEX idx_formation_ordre (formation_id, ordre)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE inscription (
    id               INT AUTO_INCREMENT PRIMARY KEY,
    date_inscription DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    statut           ENUM('en_attente','confirmee','annulee','terminee') NOT NULL DEFAULT 'en_attente',
    note             DECIMAL(4,2) NULL,
    commentaire      TEXT         NULL,
    apprenant_id     INT          NOT NULL,
    formation_id     INT          NOT NULL,
    -- Contrainte d'unicité : un apprenant ne peut s'inscrire qu'une fois par formation
    UNIQUE KEY uk_inscription_unique (apprenant_id, formation_id),
    FOREIGN KEY (apprenant_id) REFERENCES utilisateur(id) ON DELETE CASCADE,
    FOREIGN KEY (formation_id) REFERENCES formation(id)   ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

SET FOREIGN_KEY_CHECKS = 1;
```

---

## 5. Couche Domaine - Entités riches et interfaces

### Interface du dépôt (Principe D - Dependency Inversion)

```php
<?php
// src/Domain/Repository/DepotFormationInterface.php
namespace App\Domain\Repository;

use App\Domain\Entity\Formation;

interface DepotFormationInterface
{
    public function trouverParIdentifiant(int $identifiant): ?Formation;
    public function trouverToutes(): array;
    public function trouverPubliees(): array;
    public function trouverPaginees(int $page, int $parPage, ?string $statut = null): array;
    public function sauvegarder(Formation $formation): void;
    public function supprimer(Formation $formation): void;
}
```

```php
<?php
// src/Domain/Repository/DepotInscriptionInterface.php
namespace App\Domain\Repository;

use App\Domain\Entity\Formation;
use App\Domain\Entity\Inscription;
use App\Domain\Entity\Utilisateur;

interface DepotInscriptionInterface
{
    public function trouverParApprenantEtFormation(Utilisateur $apprenant, Formation $formation): ?Inscription;
    public function sauvegarder(Inscription $inscription): void;
}
```

### Exceptions du domaine (DDD)

```php
<?php
// src/Domain/Exception/FormationCompleteException.php
namespace App\Domain\Exception;

class FormationCompleteException extends \DomainException
{
    public function __construct(int $identifiantFormation)
    {
        parent::__construct(
            sprintf('La formation %d est complète. Aucune place disponible.', $identifiantFormation)
        );
    }
}
```

```php
<?php
// src/Domain/Exception/InscriptionDejaPresenteException.php
namespace App\Domain\Exception;

class InscriptionDejaPresenteException extends \DomainException
{
    public function __construct()
    {
        parent::__construct('Cet apprenant est déjà inscrit à cette formation.');
    }
}
```

### Entité Utilisateur

```php
<?php
// src/Domain/Entity/Utilisateur.php
namespace App\Domain\Entity;

use App\Infrastructure\Repository\UtilisateurRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: UtilisateurRepository::class)]
#[ORM\Table(name: 'utilisateur')]
#[ORM\HasLifecycleCallbacks]
class Utilisateur implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 180, unique: true)]
    #[Assert\NotBlank(message: 'L\'email est obligatoire')]
    #[Assert\Email(message: 'L\'email {{ value }} n\'est pas valide')]
    private string $email = '';

    #[ORM\Column(type: 'json')]
    private array $roles = [];

    #[ORM\Column]
    private string $motDePasseHash = '';

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank(message: 'Le nom est obligatoire')]
    private string $nom = '';

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank(message: 'Le prénom est obligatoire')]
    private string $prenom = '';

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // Relation OneToMany : un formateur anime plusieurs formations
    #[ORM\OneToMany(mappedBy: 'formateur', targetEntity: Formation::class)]
    private Collection $formationsAnimees;

    // Relation OneToMany : un apprenant a plusieurs inscriptions
    #[ORM\OneToMany(mappedBy: 'apprenant', targetEntity: Inscription::class, cascade: ['remove'])]
    private Collection $inscriptions;

    public function __construct()
    {
        $this->formationsAnimees = new ArrayCollection();
        $this->inscriptions      = new ArrayCollection();
    }

    #[ORM\PrePersist]
    public function initialiserDateCreation(): void
    {
        $this->dateCreation = new \DateTime();
    }

    // --- UserInterface ---
    public function getUserIdentifier(): string { return $this->email; }
    public function eraseCredentials(): void {}
    public function getPassword(): string { return $this->motDePasseHash; }

    // --- Méthodes métier ---
    public function estFormateur(): bool
    {
        return in_array('ROLE_FORMATEUR', $this->getRoles(), true);
    }

    public function nomComplet(): string
    {
        return trim($this->prenom . ' ' . $this->nom);
    }

    // --- Getters / Setters ---
    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getEmail(): string { return $this->email; }
    public function setEmail(string $email): static { $this->email = $email; return $this; }
    public function getRoles(): array { return array_unique(array_merge($this->roles, ['ROLE_USER'])); }
    public function setRoles(array $roles): static { $this->roles = $roles; return $this; }
    public function setMotDePasseHash(string $hash): static { $this->motDePasseHash = $hash; return $this; }
    public function getNom(): string { return $this->nom; }
    public function setNom(string $nom): static { $this->nom = $nom; return $this; }
    public function getPrenom(): string { return $this->prenom; }
    public function setPrenom(string $prenom): static { $this->prenom = $prenom; return $this; }
    public function getDateCreation(): \DateTimeInterface { return $this->dateCreation; }
    public function getFormationsAnimees(): Collection { return $this->formationsAnimees; }
    public function getInscriptions(): Collection { return $this->inscriptions; }
}
```

### Entité Formation (entité riche DDD)

```php
<?php
// src/Domain/Entity/Formation.php
namespace App\Domain\Entity;

use App\Domain\Exception\FormationCompleteException;
use App\Infrastructure\Repository\FormationRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: FormationRepository::class)]
#[ORM\Table(name: 'formation')]
#[ORM\HasLifecycleCallbacks]
class Formation
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 255)]
    #[Assert\NotBlank(message: 'Le titre est obligatoire')]
    #[Assert\Length(min: 5, max: 255, minMessage: 'Le titre doit faire au moins {{ limit }} caractères')]
    private string $titre = '';

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $description = null;

    #[ORM\Column(type: 'integer')]
    #[Assert\PositiveOrZero(message: 'La durée ne peut pas être négative')]
    private int $dureeHeures = 0;

    #[ORM\Column(type: 'date', nullable: true)]
    private ?\DateTimeInterface $dateDebut = null;

    #[ORM\Column(type: 'date', nullable: true)]
    private ?\DateTimeInterface $dateFin = null;

    #[ORM\Column(type: 'integer')]
    #[Assert\Positive(message: 'La capacité maximale doit être supérieure à 0')]
    private int $capaciteMax = 20;

    #[ORM\Column(length: 20)]
    private string $statut = 'brouillon';

    #[ORM\Column(type: 'decimal', precision: 8, scale: 2)]
    #[Assert\PositiveOrZero(message: 'Le prix ne peut pas être négatif')]
    private float $prix = 0.00;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTimeInterface $dateMiseAJour = null;

    // Relation ManyToOne : plusieurs formations -> une catégorie
    #[ORM\ManyToOne(targetEntity: Categorie::class, inversedBy: 'formations')]
    #[ORM\JoinColumn(nullable: true, onDelete: 'SET NULL')]
    private ?Categorie $categorie = null;

    // Relation ManyToOne : plusieurs formations -> un formateur
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'formationsAnimees')]
    #[ORM\JoinColumn(nullable: false, onDelete: 'CASCADE')]
    private ?Utilisateur $formateur = null;

    // Relation OneToMany : une formation -> plusieurs modules (ordonnés)
    #[ORM\OneToMany(
        mappedBy: 'formation',
        targetEntity: Module::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    #[ORM\OrderBy(['ordre' => 'ASC'])]
    private Collection $modules;

    // Relation OneToMany : une formation -> plusieurs inscriptions
    #[ORM\OneToMany(mappedBy: 'formation', targetEntity: Inscription::class, cascade: ['remove'])]
    private Collection $inscriptions;

    // Relation ManyToMany : une formation <-> plusieurs compétences
    #[ORM\ManyToMany(targetEntity: Competence::class, inversedBy: 'formations')]
    #[ORM\JoinTable(name: 'formation_competence')]
    private Collection $competences;

    public function __construct()
    {
        $this->modules      = new ArrayCollection();
        $this->inscriptions = new ArrayCollection();
        $this->competences  = new ArrayCollection();
    }

    // --- Lifecycle Callbacks ---
    #[ORM\PrePersist]
    public function initialiserDateCreation(): void
    {
        $this->dateCreation = new \DateTime();
    }

    #[ORM\PreUpdate]
    public function mettreAJourDate(): void
    {
        $this->dateMiseAJour = new \DateTime();
    }

    // --- Méthodes métier DDD (règles dans l'entité, pas dans le contrôleur) ---
    public function publier(): static
    {
        if ($this->statut === 'archivee') {
            throw new \DomainException('Une formation archivée ne peut pas être publiée.');
        }
        $this->statut = 'publiee';
        return $this;
    }

    public function archiver(): static
    {
        $this->statut = 'archivee';
        return $this;
    }

    public function verifierDisponibilite(): void
    {
        if ($this->estComplete()) {
            throw new FormationCompleteException($this->identifiant ?? 0);
        }
    }

    public function estComplete(): bool
    {
        return $this->inscriptions->count() >= $this->capaciteMax;
    }

    public function estPubliee(): bool
    {
        return $this->statut === 'publiee';
    }

    public function nombrePlacesDisponibles(): int
    {
        return max(0, $this->capaciteMax - $this->inscriptions->count());
    }

    public function ajouterModule(Module $module): static
    {
        if (!$this->modules->contains($module)) {
            $this->modules->add($module);
            $module->setFormation($this);
        }
        return $this;
    }

    public function ajouterCompetence(Competence $competence): static
    {
        if (!$this->competences->contains($competence)) {
            $this->competences->add($competence);
            $competence->ajouterFormation($this);
        }
        return $this;
    }

    // --- Getters / Setters ---
    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getTitre(): string { return $this->titre; }
    public function setTitre(string $titre): static { $this->titre = $titre; return $this; }
    public function getDescription(): ?string { return $this->description; }
    public function setDescription(?string $description): static { $this->description = $description; return $this; }
    public function getDureeHeures(): int { return $this->dureeHeures; }
    public function setDureeHeures(int $duree): static { $this->dureeHeures = $duree; return $this; }
    public function getDateDebut(): ?\DateTimeInterface { return $this->dateDebut; }
    public function setDateDebut(?\DateTimeInterface $date): static { $this->dateDebut = $date; return $this; }
    public function getDateFin(): ?\DateTimeInterface { return $this->dateFin; }
    public function setDateFin(?\DateTimeInterface $date): static { $this->dateFin = $date; return $this; }
    public function getCapaciteMax(): int { return $this->capaciteMax; }
    public function setCapaciteMax(int $capacite): static { $this->capaciteMax = $capacite; return $this; }
    public function getStatut(): string { return $this->statut; }
    public function getPrix(): float { return $this->prix; }
    public function setPrix(float $prix): static { $this->prix = $prix; return $this; }
    public function getDateCreation(): \DateTimeInterface { return $this->dateCreation; }
    public function getDateMiseAJour(): ?\DateTimeInterface { return $this->dateMiseAJour; }
    public function getCategorie(): ?Categorie { return $this->categorie; }
    public function setCategorie(?Categorie $categorie): static { $this->categorie = $categorie; return $this; }
    public function getFormateur(): ?Utilisateur { return $this->formateur; }
    public function setFormateur(?Utilisateur $formateur): static { $this->formateur = $formateur; return $this; }
    public function getModules(): Collection { return $this->modules; }
    public function getInscriptions(): Collection { return $this->inscriptions; }
    public function getCompetences(): Collection { return $this->competences; }
}
```

### Entité Inscription

```php
<?php
// src/Domain/Entity/Inscription.php
namespace App\Domain\Entity;

use App\Infrastructure\Repository\InscriptionRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: InscriptionRepository::class)]
#[ORM\Table(name: 'inscription')]
#[ORM\UniqueConstraint(name: 'uk_inscription_unique', columns: ['apprenant_id', 'formation_id'])]
#[ORM\HasLifecycleCallbacks]
class Inscription
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateInscription;

    #[ORM\Column(length: 20)]
    private string $statut = 'en_attente';

    #[ORM\Column(type: 'decimal', precision: 4, scale: 2, nullable: true)]
    #[Assert\Range(min: 0, max: 20, notInRangeMessage: 'La note doit être entre {{ min }} et {{ max }}')]
    private ?float $note = null;

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $commentaire = null;

    // Relation ManyToOne : plusieurs inscriptions -> un apprenant
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'inscriptions')]
    #[ORM\JoinColumn(nullable: false, onDelete: 'CASCADE')]
    private ?Utilisateur $apprenant = null;

    // Relation ManyToOne : plusieurs inscriptions -> une formation
    #[ORM\ManyToOne(targetEntity: Formation::class, inversedBy: 'inscriptions')]
    #[ORM\JoinColumn(nullable: false, onDelete: 'CASCADE')]
    private ?Formation $formation = null;

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateInscription = new \DateTime();
    }

    // --- Méthodes métier ---
    public function confirmer(): static { $this->statut = 'confirmee'; return $this; }
    public function annuler(): static { $this->statut = 'annulee'; return $this; }
    public function terminer(): static { $this->statut = 'terminee'; return $this; }
    public function estConfirmee(): bool { return $this->statut === 'confirmee'; }
    public function estTerminee(): bool { return $this->statut === 'terminee'; }

    public function noterApprenant(float $note, ?string $commentaire = null): static
    {
        if ($note < 0 || $note > 20) {
            throw new \InvalidArgumentException('La note doit être comprise entre 0 et 20.');
        }
        $this->note        = $note;
        $this->commentaire = $commentaire;
        return $this->terminer();
    }

    // --- Getters / Setters ---
    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getDateInscription(): \DateTimeInterface { return $this->dateInscription; }
    public function getStatut(): string { return $this->statut; }
    public function getNote(): ?float { return $this->note; }
    public function getCommentaire(): ?string { return $this->commentaire; }
    public function getApprenant(): ?Utilisateur { return $this->apprenant; }
    public function setApprenant(?Utilisateur $apprenant): static { $this->apprenant = $apprenant; return $this; }
    public function getFormation(): ?Formation { return $this->formation; }
    public function setFormation(?Formation $formation): static { $this->formation = $formation; return $this; }
}
```

### Générer et appliquer les migrations

```bash
# Générer la migration à partir des entités
php bin/console make:migration

# Vérifier le SQL généré avant d'appliquer
cat migrations/Version*.php

# Appliquer la migration
php bin/console doctrine:migrations:migrate --no-interaction

# Valider le schéma
php bin/console doctrine:schema:validate
```

---

## 6. Couche Application - DTO et services

### DTO d'entrée (Input DTO)

Les DTO d'entrée transportent les données reçues du client vers le service.

```php
<?php
// src/Application/DTO/Entree/CreerFormationDTO.php
namespace App\Application\DTO\Entree;

use Symfony\Component\Validator\Constraints as Assert;

class CreerFormationDTO
{
    #[Assert\NotBlank(message: 'Le titre est obligatoire')]
    #[Assert\Length(min: 5, max: 255)]
    public string $titre = '';

    #[Assert\Length(max: 5000)]
    public ?string $description = null;

    #[Assert\PositiveOrZero]
    public int $dureeHeures = 0;

    public ?string $dateDebut = null;
    public ?string $dateFin   = null;

    #[Assert\Positive]
    public int $capaciteMax = 20;

    #[Assert\PositiveOrZero]
    public float $prix = 0.00;

    public ?int $categorieId = null;
}
```

```php
<?php
// src/Application/DTO/Entree/InscrireApprenantDTO.php
namespace App\Application\DTO\Entree;

use Symfony\Component\Validator\Constraints as Assert;

class InscrireApprenantDTO
{
    #[Assert\NotNull(message: 'L\'identifiant de l\'apprenant est obligatoire')]
    #[Assert\Positive]
    public int $apprenantId;

    #[Assert\NotNull(message: 'L\'identifiant de la formation est obligatoire')]
    #[Assert\Positive]
    public int $formationId;
}
```

### DTO de sortie (Output DTO)

Les DTO de sortie transforment les entités en données JSON envoyées au client.

```php
<?php
// src/Application/DTO/Sortie/FormationReponseDTO.php
namespace App\Application\DTO\Sortie;

use App\Domain\Entity\Formation;

class FormationReponseDTO
{
    public int     $identifiant;
    public string  $titre;
    public ?string $description;
    public int     $dureeHeures;
    public string  $statut;
    public float   $prix;
    public int     $capaciteMax;
    public int     $placesDisponibles;
    public bool    $estComplete;
    public ?string $dateDebut;
    public ?string $dateFin;
    public ?string $nomFormateur;
    public ?string $categorieLibelle;
    public string  $dateCreation;
    public array   $competences;

    // Méthode factory statique : transforme une entité en DTO (Pattern Factory)
    public static function depuisEntite(Formation $formation): self
    {
        $dto = new self();
        $dto->identifiant       = $formation->getIdentifiant();
        $dto->titre             = $formation->getTitre();
        $dto->description       = $formation->getDescription();
        $dto->dureeHeures       = $formation->getDureeHeures();
        $dto->statut            = $formation->getStatut();
        $dto->prix              = $formation->getPrix();
        $dto->capaciteMax       = $formation->getCapaciteMax();
        $dto->placesDisponibles = $formation->nombrePlacesDisponibles();
        $dto->estComplete       = $formation->estComplete();
        $dto->dateDebut         = $formation->getDateDebut()?->format('Y-m-d');
        $dto->dateFin           = $formation->getDateFin()?->format('Y-m-d');
        $dto->nomFormateur      = $formation->getFormateur()?->nomComplet();
        $dto->categorieLibelle  = $formation->getCategorie()?->getLibelle();
        $dto->dateCreation      = $formation->getDateCreation()->format('Y-m-d H:i:s');
        $dto->competences       = $formation->getCompetences()
            ->map(fn($c) => ['identifiant' => $c->getIdentifiant(), 'libelle' => $c->getLibelle()])
            ->toArray();
        return $dto;
    }
}
```

```php
<?php
// src/Application/DTO/Sortie/PageResultatDTO.php
namespace App\Application\DTO\Sortie;

// DRY : ce DTO est utilisé par tous les contrôleurs API (formations, inscriptions, etc.)
class PageResultatDTO
{
    public array $donnees;
    public int   $pageActuelle;
    public int   $parPage;
    public int   $total;
    public int   $totalPages;

    public static function creer(array $donnees, int $page, int $parPage, int $total): self
    {
        $dto = new self();
        $dto->donnees      = $donnees;
        $dto->pageActuelle = $page;
        $dto->parPage      = $parPage;
        $dto->total        = $total;
        $dto->totalPages   = (int) ceil($total / max(1, $parPage));
        return $dto;
    }

    public function versTableau(): array
    {
        return [
            'donnees'    => $this->donnees,
            'pagination' => [
                'page_actuelle' => $this->pageActuelle,
                'par_page'      => $this->parPage,
                'total'         => $this->total,
                'total_pages'   => $this->totalPages,
            ],
        ];
    }
}
```

### FormationService (Application Service - Principe S)

```php
<?php
// src/Application/Service/FormationService.php
namespace App\Application\Service;

use App\Application\DTO\Entree\CreerFormationDTO;
use App\Application\DTO\Sortie\FormationReponseDTO;
use App\Application\DTO\Sortie\PageResultatDTO;
use App\Domain\Entity\Formation;
use App\Domain\Entity\Utilisateur;
use App\Domain\Repository\DepotFormationInterface;
use Psr\Log\LoggerInterface;

// Principe S : ce service ne gère QUE les formations
// Principe D : dépend de DepotFormationInterface, pas de FormationRepository directement
class FormationService
{
    public function __construct(
        private readonly DepotFormationInterface $depotFormation,   // interface, pas la classe concrète
        private readonly JournalService          $serviceJournal,
        private readonly LoggerInterface         $journalTechnique
    ) {}

    public function listerPagineesPourApi(int $page, int $parPage, ?string $statut = null): PageResultatDTO
    {
        $resultat = $this->depotFormation->trouverPaginees($page, $parPage, $statut);
        $dtoListe = array_map(
            fn(Formation $f) => FormationReponseDTO::depuisEntite($f),
            $resultat['formations']
        );

        return PageResultatDTO::creer($dtoListe, $page, $parPage, $resultat['total']);
    }

    public function trouverPourApi(int $identifiant): ?FormationReponseDTO
    {
        $formation = $this->depotFormation->trouverParIdentifiant($identifiant);
        return $formation !== null ? FormationReponseDTO::depuisEntite($formation) : null;
    }

    public function creer(CreerFormationDTO $dto, Utilisateur $formateur): FormationReponseDTO
    {
        if (!$formateur->estFormateur()) {
            throw new \LogicException('Seul un formateur peut créer une formation.');
        }

        $formation = new Formation();
        $formation
            ->setTitre($dto->titre)
            ->setDescription($dto->description)
            ->setDureeHeures($dto->dureeHeures)
            ->setCapaciteMax($dto->capaciteMax)
            ->setPrix($dto->prix)
            ->setFormateur($formateur);

        if ($dto->dateDebut !== null) {
            $formation->setDateDebut(new \DateTime($dto->dateDebut));
        }
        if ($dto->dateFin !== null) {
            $formation->setDateFin(new \DateTime($dto->dateFin));
        }

        $this->depotFormation->sauvegarder($formation);

        // Traçabilité dans MongoDB (C11)
        $this->serviceJournal->enregistrer('formation_creee', [
            'formation_id' => $formation->getIdentifiant(),
            'titre'        => $formation->getTitre(),
            'formateur_id' => $formateur->getIdentifiant(),
        ]);

        $this->journalTechnique->info(
            'Nouvelle formation créée',
            ['id' => $formation->getIdentifiant(), 'titre' => $formation->getTitre()]
        );

        return FormationReponseDTO::depuisEntite($formation);
    }

    public function publier(int $identifiant): FormationReponseDTO
    {
        $formation = $this->depotFormation->trouverParIdentifiant($identifiant);
        if ($formation === null) {
            throw new \RuntimeException(sprintf('Formation %d introuvable.', $identifiant));
        }

        $formation->publier(); // La règle métier est dans l'entité (DDD)
        $this->depotFormation->sauvegarder($formation);

        $this->serviceJournal->enregistrer('formation_publiee', [
            'formation_id' => $formation->getIdentifiant(),
        ]);

        return FormationReponseDTO::depuisEntite($formation);
    }

    public function supprimer(int $identifiant): void
    {
        $formation = $this->depotFormation->trouverParIdentifiant($identifiant);
        if ($formation === null) {
            throw new \RuntimeException(sprintf('Formation %d introuvable.', $identifiant));
        }
        $this->depotFormation->supprimer($formation);
    }
}
```

### InscriptionService (Principe S - responsabilité unique)

```php
<?php
// src/Application/Service/InscriptionService.php
namespace App\Application\Service;

use App\Domain\Entity\Inscription;
use App\Domain\Entity\Utilisateur;
use App\Domain\Exception\InscriptionDejaPresenteException;
use App\Domain\Repository\DepotFormationInterface;
use App\Domain\Repository\DepotInscriptionInterface;

// Principe S : ce service ne gère QUE les inscriptions
class InscriptionService
{
    public function __construct(
        private readonly DepotInscriptionInterface $depotInscription,
        private readonly DepotFormationInterface   $depotFormation,
        private readonly JournalService            $serviceJournal
    ) {}

    public function inscrireApprenant(int $formationId, Utilisateur $apprenant): Inscription
    {
        $formation = $this->depotFormation->trouverParIdentifiant($formationId);
        if ($formation === null) {
            throw new \RuntimeException(sprintf('Formation %d introuvable.', $formationId));
        }

        if (!$formation->estPubliee()) {
            throw new \DomainException('Cette formation n\'est pas ouverte aux inscriptions.');
        }

        // La règle "formation complète" est dans l'entité Formation (DDD)
        $formation->verifierDisponibilite();

        // Vérifier l'unicité de l'inscription
        $inscriptionExistante = $this->depotInscription->trouverParApprenantEtFormation($apprenant, $formation);
        if ($inscriptionExistante !== null) {
            throw new InscriptionDejaPresenteException();
        }

        $inscription = new Inscription();
        $inscription
            ->setApprenant($apprenant)
            ->setFormation($formation)
            ->confirmer();

        $this->depotInscription->sauvegarder($inscription);

        $this->serviceJournal->enregistrer('inscription_confirmee', [
            'apprenant_id' => $apprenant->getIdentifiant(),
            'formation_id' => $formationId,
        ]);

        return $inscription;
    }
}
```

### JournalService (Principe S - responsabilité unique)

```php
<?php
// src/Application/Service/JournalService.php
namespace App\Application\Service;

use App\Infrastructure\Document\JournalActivite;
use Doctrine\ODM\MongoDB\DocumentManager;
use Symfony\Bundle\SecurityBundle\Security;

// Principe S : responsabilité unique = journaliser dans MongoDB
class JournalService
{
    public function __construct(
        private readonly DocumentManager $documentManager,
        private readonly Security        $securite
    ) {}

    public function enregistrer(string $typeAction, array $donnees = []): void
    {
        $utilisateur            = $this->securite->getUser();
        $identifiantUtilisateur = $utilisateur?->getUserIdentifier() ?? 'anonyme';

        $journal = new JournalActivite($typeAction, $identifiantUtilisateur, $donnees);

        $this->documentManager->persist($journal);
        $this->documentManager->flush();
    }
}
```

---

## 7. Couche Infrastructure - Implémentations Doctrine

### FormationRepository (Principe L - Liskov + Principe O)

```php
<?php
// src/Infrastructure/Repository/FormationRepository.php
namespace App\Infrastructure\Repository;

use App\Domain\Entity\Formation;
use App\Domain\Repository\DepotFormationInterface;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\ORM\Tools\Pagination\Paginator;
use Doctrine\Persistence\ManagerRegistry;

// Implémente l'interface du domaine
// Principe O : on peut remplacer cette implémentation par une autre sans toucher aux services
class FormationRepository extends ServiceEntityRepository implements DepotFormationInterface
{
    public function __construct(ManagerRegistry $registre)
    {
        parent::__construct($registre, Formation::class);
    }

    public function trouverParIdentifiant(int $identifiant): ?Formation
    {
        return $this->createQueryBuilder('f')
            ->leftJoin('f.categorie', 'c')->addSelect('c')
            ->leftJoin('f.formateur', 'u')->addSelect('u')
            ->leftJoin('f.competences', 'co')->addSelect('co')
            ->where('f.identifiant = :id')
            ->setParameter('id', $identifiant)
            ->getQuery()
            ->getOneOrNullResult();
    }

    public function trouverToutes(): array
    {
        return $this->createQueryBuilder('f')
            ->leftJoin('f.categorie', 'c')->addSelect('c')
            ->leftJoin('f.formateur', 'u')->addSelect('u')
            ->orderBy('f.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }

    public function trouverPubliees(): array
    {
        return $this->createQueryBuilder('f')
            ->leftJoin('f.categorie', 'c')->addSelect('c')
            ->leftJoin('f.formateur', 'u')->addSelect('u')
            ->where('f.statut = :statut')
            ->setParameter('statut', 'publiee')
            ->orderBy('f.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }

    public function trouverPaginees(int $page, int $parPage, ?string $statut = null): array
    {
        $constructeur = $this->createQueryBuilder('f')
            ->leftJoin('f.categorie', 'c')->addSelect('c')
            ->leftJoin('f.formateur', 'u')->addSelect('u')
            ->orderBy('f.dateCreation', 'DESC');

        if ($statut !== null) {
            $constructeur
                ->andWhere('f.statut = :statut')
                ->setParameter('statut', $statut);
        }

        $constructeur
            ->setFirstResult(($page - 1) * $parPage)
            ->setMaxResults($parPage);

        $paginateur = new Paginator($constructeur, fetchJoinCollection: true);

        return [
            'formations' => iterator_to_array($paginateur),
            'total'      => count($paginateur),
        ];
    }

    public function sauvegarder(Formation $formation): void
    {
        $this->getEntityManager()->persist($formation);
        $this->getEntityManager()->flush();
    }

    public function supprimer(Formation $formation): void
    {
        $this->getEntityManager()->remove($formation);
        $this->getEntityManager()->flush();
    }
}
```

### Liaison interface -> implémentation (Principe D)

```yaml
# config/services.yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true

    App\:
        resource: '../src/'
        exclude:
            - '../src/Domain/Entity/'
            - '../src/Infrastructure/Document/'

    # Dependency Inversion : l'interface est résolue vers l'implémentation concrète
    App\Domain\Repository\DepotFormationInterface:
        alias: App\Infrastructure\Repository\FormationRepository

    App\Domain\Repository\DepotInscriptionInterface:
        alias: App\Infrastructure\Repository\InscriptionRepository
```

---

## 8. Couche Présentation - Contrôleurs API v1 et v2

### Contrôleur abstrait partagé (DRY)

```php
<?php
// src/Presentation/Controller/Api/AbstractApiController.php
namespace App\Presentation\Controller\Api;

use App\Application\DTO\Sortie\PageResultatDTO;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Validator\ConstraintViolationListInterface;

// DRY : toutes les méthodes communes sont ici, les contrôleurs V1 et V2 les héritent
abstract class AbstractApiController extends AbstractController
{
    protected function reponsePagee(PageResultatDTO $page): JsonResponse
    {
        return $this->json($page->versTableau());
    }

    protected function reponseCreee(mixed $donnees): JsonResponse
    {
        return $this->json($donnees, Response::HTTP_CREATED);
    }

    protected function reponseIntrouvable(string $message = 'Ressource introuvable'): JsonResponse
    {
        return $this->json(['message' => $message], Response::HTTP_NOT_FOUND);
    }

    protected function reponseErreurValidation(ConstraintViolationListInterface $erreurs): JsonResponse
    {
        $erreursFormatees = [];
        foreach ($erreurs as $erreur) {
            $erreursFormatees[$erreur->getPropertyPath()][] = $erreur->getMessage();
        }
        return $this->json(
            ['message' => 'Données invalides', 'erreurs' => $erreursFormatees],
            Response::HTTP_UNPROCESSABLE_ENTITY
        );
    }

    protected function reponseErreurMetier(string $message): JsonResponse
    {
        return $this->json(['message' => $message], Response::HTTP_CONFLICT);
    }
}
```

### Contrôleur API V1

```php
<?php
// src/Presentation/Controller/Api/V1/FormationController.php
namespace App\Presentation\Controller\Api\V1;

use App\Application\DTO\Entree\CreerFormationDTO;
use App\Application\Service\FormationService;
use App\Presentation\Controller\Api\AbstractApiController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Security\Http\Attribute\IsGranted;
use Symfony\Component\Serializer\SerializerInterface;
use Symfony\Component\Validator\Validator\ValidatorInterface;
use OpenApi\Attributes as OA;

#[Route('/api/v1/formations', name: 'api_v1_formation_')]
#[OA\Tag(name: 'v1 - Formations')]
class FormationController extends AbstractApiController
{
    public function __construct(
        private readonly FormationService    $serviceFormation,
        private readonly SerializerInterface $serialiseur,
        private readonly ValidatorInterface  $validateur
    ) {}

    #[Route('', name: 'liste', methods: ['GET'])]
    #[OA\Get(
        path: '/api/v1/formations',
        summary: 'Lister les formations avec pagination',
        parameters: [
            new OA\Parameter(name: 'page',     in: 'query', schema: new OA\Schema(type: 'integer', default: 1)),
            new OA\Parameter(name: 'par_page', in: 'query', schema: new OA\Schema(type: 'integer', default: 10)),
            new OA\Parameter(name: 'statut',   in: 'query', schema: new OA\Schema(type: 'string')),
        ]
    )]
    public function liste(Request $requete): JsonResponse
    {
        $page         = max(1, (int) $requete->query->get('page', 1));
        $parPage      = min(50, max(1, (int) $requete->query->get('par_page', 10)));
        $statut       = $requete->query->get('statut');
        $pageResultat = $this->serviceFormation->listerPagineesPourApi($page, $parPage, $statut);

        return $this->reponsePagee($pageResultat);
    }

    #[Route('/{identifiant}', name: 'voir', methods: ['GET'])]
    public function voir(int $identifiant): JsonResponse
    {
        $dto = $this->serviceFormation->trouverPourApi($identifiant);

        if ($dto === null) {
            return $this->reponseIntrouvable('Formation introuvable.');
        }

        return $this->json($dto);
    }

    #[Route('', name: 'creer', methods: ['POST'])]
    #[IsGranted('ROLE_FORMATEUR')]
    public function creer(Request $requete): JsonResponse
    {
        $dto     = $this->serialiseur->deserialize($requete->getContent(), CreerFormationDTO::class, 'json');
        $erreurs = $this->validateur->validate($dto);

        if (count($erreurs) > 0) {
            return $this->reponseErreurValidation($erreurs);
        }

        try {
            $reponse = $this->serviceFormation->creer($dto, $this->getUser());
            return $this->reponseCreee($reponse);
        } catch (\LogicException $e) {
            return $this->reponseErreurMetier($e->getMessage());
        }
    }

    #[Route('/{identifiant}/publier', name: 'publier', methods: ['POST'])]
    #[IsGranted('ROLE_FORMATEUR')]
    public function publier(int $identifiant): JsonResponse
    {
        try {
            $reponse = $this->serviceFormation->publier($identifiant);
            return $this->json($reponse);
        } catch (\RuntimeException $e) {
            return $this->reponseIntrouvable($e->getMessage());
        } catch (\DomainException $e) {
            return $this->reponseErreurMetier($e->getMessage());
        }
    }

    #[Route('/{identifiant}', name: 'supprimer', methods: ['DELETE'])]
    #[IsGranted('ROLE_ADMIN')]
    public function supprimer(int $identifiant): JsonResponse
    {
        try {
            $this->serviceFormation->supprimer($identifiant);
            return $this->json(null, 204);
        } catch (\RuntimeException $e) {
            return $this->reponseIntrouvable($e->getMessage());
        }
    }
}
```

### Contrôleur API V2 (format enrichi avec liens)

```php
<?php
// src/Presentation/Controller/Api/V2/FormationController.php
namespace App\Presentation\Controller\Api\V2;

use App\Application\Service\FormationService;
use App\Presentation\Controller\Api\AbstractApiController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Attribute\Route;
use OpenApi\Attributes as OA;

// V2 : même logique métier (service partagé = DRY), format de réponse enrichi
#[Route('/api/v2/formations', name: 'api_v2_formation_')]
#[OA\Tag(name: 'v2 - Formations')]
class FormationController extends AbstractApiController
{
    public function __construct(
        private readonly FormationService $serviceFormation
    ) {}

    #[Route('', name: 'liste', methods: ['GET'])]
    public function liste(Request $requete): JsonResponse
    {
        $page    = max(1, (int) $requete->query->get('page', 1));
        $parPage = min(50, max(1, (int) $requete->query->get('par_page', 10)));
        $pageDto = $this->serviceFormation->listerPagineesPourApi($page, $parPage);

        // V2 : format enrichi avec version, horodatage et liens de navigation (HATEOAS)
        return $this->json([
            'version'    => '2.0',
            'horodatage' => (new \DateTime())->format(\DateTime::ATOM),
            'donnees'    => $pageDto->donnees,
            'pagination' => [
                'page_actuelle' => $pageDto->pageActuelle,
                'par_page'      => $pageDto->parPage,
                'total'         => $pageDto->total,
                'total_pages'   => $pageDto->totalPages,
            ],
            'liens' => [
                'premier'   => '/api/v2/formations?page=1',
                'suivant'   => $pageDto->pageActuelle < $pageDto->totalPages
                    ? '/api/v2/formations?page=' . ($pageDto->pageActuelle + 1)
                    : null,
                'precedent' => $pageDto->pageActuelle > 1
                    ? '/api/v2/formations?page=' . ($pageDto->pageActuelle - 1)
                    : null,
            ],
        ]);
    }
}
```

---

## 9. C9 - Authentification JWT complète

### Générer les clés RSA

```bash
# Créer le dossier pour les clés
mkdir -p config/jwt

# Générer la clé privée RSA 4096 bits
openssl genpkey -algorithm RSA \
  -out config/jwt/private.pem \
  -pkeyopt rsa_keygen_bits:4096 \
  -pass pass:skillhub_jwt_passphrase

# Dériver la clé publique depuis la clé privée
openssl pkey \
  -in config/jwt/private.pem \
  -passin pass:skillhub_jwt_passphrase \
  -out config/jwt/public.pem \
  -pubout

# Vérifier la configuration JWT
php bin/console lexik:jwt:check-config
```

### Configuration security.yaml complète

```yaml
# config/packages/security.yaml
security:
    password_hashers:
        App\Domain\Entity\Utilisateur:
            algorithm: auto  # bcrypt adaptatif, sécurisé

    providers:
        fournisseur_utilisateurs:
            entity:
                class:    App\Domain\Entity\Utilisateur
                property: email

    firewalls:
        dev:
            pattern:  ^/(_(profiler|wdt)|css|images|js)/
            security: false

        # Firewall 1 : endpoint de connexion API (génère le token JWT)
        connexion_api:
            pattern:   ^/api/connexion
            stateless: true
            json_login:
                check_path:       /api/connexion
                username_path:    email
                password_path:    motDePasse
                success_handler:  lexik_jwt_authentication.handler.authentication_success
                failure_handler:  lexik_jwt_authentication.handler.authentication_failure

        # Firewall 2 : routes /api/* (validées par token JWT, sans session)
        api:
            pattern:   ^/api
            stateless: true
            jwt: ~

        # Firewall 3 : routes web classiques (avec session et cookie)
        main:
            lazy:     true
            provider: fournisseur_utilisateurs
            form_login:
                login_path:          /connexion
                check_path:          /connexion
                default_target_path: /formations
                username_parameter:  email
                password_parameter:  motDePasse
            logout:
                path: /deconnexion
            remember_me:
                secret:   '%kernel.secret%'
                lifetime: 604800  # 7 jours

    access_control:
        # Routes publiques
        - { path: ^/api/connexion, roles: PUBLIC_ACCESS }
        - { path: ^/api/doc,       roles: PUBLIC_ACCESS }
        - { path: ^/connexion,     roles: PUBLIC_ACCESS }
        # Routes API protégées par JWT
        - { path: ^/api/v1,        roles: IS_AUTHENTICATED_FULLY }
        - { path: ^/api/v2,        roles: IS_AUTHENTICATED_FULLY }
        # Routes web protégées par session
        - { path: ^/formations,    roles: ROLE_USER }
        - { path: ^/admin,         roles: ROLE_ADMIN }

    role_hierarchy:
        ROLE_FORMATEUR: [ROLE_USER]
        ROLE_ADMIN:     [ROLE_FORMATEUR]
```

### Configuration JWT (lexik_jwt_authentication.yaml)

```yaml
# config/packages/lexik_jwt_authentication.yaml
lexik_jwt_authentication:
    secret_key:  '%env(resolve:JWT_SECRET_KEY)%'
    public_key:  '%env(resolve:JWT_PUBLIC_KEY)%'
    pass_phrase: '%env(JWT_PASSPHRASE)%'
    token_ttl:   '%env(int:JWT_TTL)%'  # 3600 secondes = 1 heure
```

### Flux JWT complet

```
Client                              Serveur
  |                                   |
  |  POST /api/connexion              |
  |  { "email": "formateur@x.fr",    |
  |    "motDePasse": "secret" }       |
  |---------------------------------> |
  |                                   |  1. Vérifie email + mot de passe haché
  |  200 OK                           |  2. Génère le token JWT signé (clé privée RSA)
  |  { "token": "eyJhbGciO..." }      |
  | <---------------------------------|
  |                                   |
  |  GET /api/v1/formations           |
  |  Authorization: Bearer eyJhbGc.. |
  |---------------------------------> |
  |                                   |  3. Valide le token (clé publique RSA)
  |  200 OK                           |  4. Extrait l'utilisateur du token
  |  { "donnees": [...],              |  5. Exécute la requête
  |    "pagination": {...} }          |
  | <---------------------------------|
```

### Test de l'API avec curl

```bash
# Étape 1 : se connecter et récupérer le token JWT
TOKEN=$(curl -s -X POST http://localhost:8000/api/connexion \
  -H "Content-Type: application/json" \
  -d '{"email":"formateur@skillhub.fr","motDePasse":"motdepasse123"}' \
  | jq -r '.token')

echo "Token JWT : $TOKEN"

# Étape 2 : lister les formations (paginées)
curl -X GET "http://localhost:8000/api/v1/formations?page=1&par_page=5" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" | jq .

# Étape 3 : créer une formation
curl -X POST http://localhost:8000/api/v1/formations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "titre":       "Introduction à Symfony 7",
    "description": "Formation complète sur Symfony 7.4 LTS",
    "dureeHeures": 40,
    "capaciteMax": 15,
    "prix":        299.99
  }' | jq .

# Étape 4 : tester l'API v2 (format enrichi)
curl -X GET "http://localhost:8000/api/v2/formations?page=1" \
  -H "Authorization: Bearer $TOKEN" | jq .
```

---

## 10. C11 - MongoDB pour les journaux

### Document MongoDB

```php
<?php
// src/Infrastructure/Document/JournalActivite.php
namespace App\Infrastructure\Document;

use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

#[ODM\Document(collection: 'journaux_activite')]
class JournalActivite
{
    #[ODM\Id]
    private ?string $identifiant = null;

    #[ODM\Field(type: 'string')]
    private string $typeAction = '';

    #[ODM\Field(type: 'string')]
    private string $identifiantUtilisateur = '';

    #[ODM\Field(type: 'date')]
    private \DateTime $horodatage;

    // Schéma flexible : chaque type d'action peut avoir des données différentes
    #[ODM\Field(type: 'hash')]
    private array $donnees = [];

    #[ODM\Field(type: 'string')]
    private string $adresseIp = '';

    public function __construct(string $typeAction, string $identifiantUtilisateur, array $donnees = [])
    {
        $this->typeAction             = $typeAction;
        $this->identifiantUtilisateur = $identifiantUtilisateur;
        $this->donnees                = $donnees;
        $this->horodatage             = new \DateTime();
        $this->adresseIp              = $_SERVER['REMOTE_ADDR'] ?? 'inconnue';
    }

    public function getIdentifiant(): ?string { return $this->identifiant; }
    public function getTypeAction(): string { return $this->typeAction; }
    public function getIdentifiantUtilisateur(): string { return $this->identifiantUtilisateur; }
    public function getHorodatage(): \DateTime { return $this->horodatage; }
    public function getDonnees(): array { return $this->donnees; }
}
```

### Configuration doctrine_mongodb.yaml

```yaml
# config/packages/doctrine_mongodb.yaml
doctrine_mongodb:
    auto_generate_proxy_classes: true
    connections:
        default:
            server: '%env(MONGODB_URL)%'
    default_database: '%env(MONGODB_DB)%'
    document_managers:
        default:
            auto_mapping: true
            mappings:
                App:
                    type:   attribute
                    dir:    '%kernel.project_dir%/src/Infrastructure/Document'
                    prefix: 'App\Infrastructure\Document'
                    alias:  AppDocument
```

---

## 11. C12 - Arbitrage SQL vs NoSQL

### Tableau de décision (Cr12.1)

| Donnée | MySQL (SQL) | MongoDB (NoSQL) | Choix retenu | Raison |
|--------|-------------|-----------------|--------------|--------|
| Utilisateurs | Oui | Non | MySQL | Relations strictes, authentification Symfony |
| Formations | Oui | Non | MySQL | Relations complexes (catégorie, modules, compétences) |
| Inscriptions | Oui | Non | MySQL | Contrainte d'unicité (1 inscription/apprenant/formation) |
| Journaux d'activité | Non | Oui | MongoDB | Schéma variable par action, écriture intensive |
| Cache API | Non | Oui | MongoDB/Redis | Pas de relations, lecture rapide |

### Justification formelle

> **SQL (MySQL)** pour les données métier : les formations, inscriptions et utilisateurs ont des relations strictes (une inscription ne peut pas exister sans formation). L'intégrité référentielle des clés étrangères garantit la cohérence des données. Les requêtes SQL avec `JOIN` permettent de récupérer une formation avec sa catégorie, son formateur et ses compétences en une seule requête optimisée.

> **NoSQL (MongoDB)** pour les journaux : chaque action (création de formation, inscription, publication) génère un document dont la structure varie. MongoDB évite d'avoir à créer une colonne pour chaque type d'événement. Le volume de logs peut devenir très important, et MongoDB offre de meilleures performances en écriture intensive. De plus, les logs n'ont pas de relations avec d'autres données.

---

## 12. C13 - Stratégie de sauvegarde

### Script de sauvegarde complet

```bash
#!/bin/bash
# scripts/sauvegarde.sh

set -e  # Arrêter immédiatement en cas d'erreur

DATE=$(date +%Y%m%d_%H%M%S)
REPERTOIRE_BASE="/var/backups/skillhub-learning"
REPERTOIRE_MYSQL="$REPERTOIRE_BASE/mysql"
REPERTOIRE_MONGO="$REPERTOIRE_BASE/mongo"
RETENTION_JOURS=7

mkdir -p "$REPERTOIRE_MYSQL" "$REPERTOIRE_MONGO"

# --- Sauvegarde MySQL ---
echo "[$(date)] Début sauvegarde MySQL..."
mysqldump \
  --user="$MYSQL_USER" \
  --password="$MYSQL_PASSWORD" \
  --host="$MYSQL_HOST" \
  --single-transaction \
  --routines \
  --triggers \
  "$MYSQL_DATABASE" \
  | gzip > "$REPERTOIRE_MYSQL/dump_${DATE}.sql.gz"
echo "[$(date)] MySQL sauvegardé : dump_${DATE}.sql.gz"

# --- Sauvegarde MongoDB ---
echo "[$(date)] Début sauvegarde MongoDB..."
mongodump \
  --uri="$MONGODB_URL" \
  --db="$MONGODB_DB" \
  --out="$REPERTOIRE_MONGO/dump_${DATE}/"
echo "[$(date)] MongoDB sauvegardé dans dump_${DATE}/"

# --- Rotation automatique ---
find "$REPERTOIRE_MYSQL" -name "*.sql.gz"     -mtime "+$RETENTION_JOURS" -delete
find "$REPERTOIRE_MONGO" -maxdepth 1 -type d  -mtime "+$RETENTION_JOURS" -exec rm -rf {} +
echo "[$(date)] Rotation terminée. Sauvegardes de plus de $RETENTION_JOURS jours supprimées."
```

### Automatisation avec crontab

```bash
# Éditer la crontab de l'utilisateur www-data
crontab -u www-data -e

# Sauvegarde quotidienne à 2h du matin
0 2 * * * /var/www/skillhub-learning/scripts/sauvegarde.sh >> /var/log/skillhub/backup.log 2>&1

# Vérification à 3h : alerte si sauvegarde manquante
0 3 * * * ls /var/backups/skillhub-learning/mysql/dump_$(date +%Y%m%d)*.sql.gz \
  || echo "ALERTE : sauvegarde MySQL manquante" \
  | mail -s "[ALERTE] Backup échoué" admin@skillhub.fr
```

### Politique de rétention

| Type | Fréquence | Rétention locale | Rétention distante |
|------|-----------|-----------------|-------------------|
| MySQL complet | Quotidienne 2h | 7 jours | 30 jours (S3/FTP) |
| MongoDB logs | Hebdomadaire | 1 mois | Optionnel |

### Procédure de restauration

```bash
# Restaurer MySQL depuis une archive compressée
echo "Restauration MySQL en cours..."
gunzip < /var/backups/skillhub-learning/mysql/dump_20240115_020000.sql.gz \
  | mysql \
    --user="$MYSQL_USER" \
    --password="$MYSQL_PASSWORD" \
    --host="$MYSQL_HOST" \
    "$MYSQL_DATABASE"
echo "MySQL restauré avec succès."

# Restaurer MongoDB
echo "Restauration MongoDB en cours..."
mongorestore \
  --uri="$MONGODB_URL" \
  --db="$MONGODB_DB" \
  --drop \
  /var/backups/skillhub-learning/mongo/dump_20240115_020000/"$MONGODB_DB"/
echo "MongoDB restauré avec succès."
```

---

## 13. Tests unitaires et fonctionnels

### Test de l'entité Formation

```php
<?php
// tests/Unit/Domain/Entity/FormationTest.php
namespace App\Tests\Unit\Domain\Entity;

use App\Domain\Entity\Formation;
use PHPUnit\Framework\TestCase;

class FormationTest extends TestCase
{
    private Formation $formation;

    protected function setUp(): void
    {
        $this->formation = new Formation();
        $this->formation->setTitre('Test Symfony 7');
        $this->formation->setCapaciteMax(2);
    }

    public function testStatutInitialEstBrouillon(): void
    {
        $this->assertEquals('brouillon', $this->formation->getStatut());
        $this->assertFalse($this->formation->estPubliee());
    }

    public function testPublierFormation(): void
    {
        $this->formation->publier();
        $this->assertEquals('publiee', $this->formation->getStatut());
        $this->assertTrue($this->formation->estPubliee());
    }

    public function testNePeutPasPublierFormationArchivee(): void
    {
        $this->formation->archiver();
        $this->expectException(\DomainException::class);
        $this->formation->publier();
    }

    public function testNombrePlacesDisponibles(): void
    {
        $this->assertEquals(2, $this->formation->nombrePlacesDisponibles());
        $this->assertFalse($this->formation->estComplete());
    }
}
```

### Test fonctionnel de l'API

```php
<?php
// tests/Functional/Api/V1/FormationControllerTest.php
namespace App\Tests\Functional\Api\V1;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class FormationControllerTest extends WebTestCase
{
    public function testListeRepond200AvecStructurePaginee(): void
    {
        $client = static::createClient();
        $client->request('GET', '/api/v1/formations', [], [], [
            'HTTP_Authorization' => 'Bearer ' . $this->obtenirToken($client),
        ]);

        $this->assertResponseIsSuccessful();
        $contenu = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('donnees',      $contenu);
        $this->assertArrayHasKey('pagination',   $contenu);
        $this->assertArrayHasKey('page_actuelle', $contenu['pagination']);
        $this->assertArrayHasKey('total_pages',   $contenu['pagination']);
    }

    public function testCreerFormationSansTokenRepond401(): void
    {
        $client = static::createClient();
        $client->request('POST', '/api/v1/formations', [], [], [
            'CONTENT_TYPE' => 'application/json',
        ], json_encode(['titre' => 'Test']));

        $this->assertResponseStatusCodeSame(401);
    }

    private function obtenirToken($client): string
    {
        $client->request('POST', '/api/connexion', [], [], [
            'CONTENT_TYPE' => 'application/json',
        ], json_encode(['email' => 'test@test.fr', 'motDePasse' => 'test']));

        $donnees = json_decode($client->getResponse()->getContent(), true);
        return $donnees['token'] ?? '';
    }
}
```

### Lancer les tests

```bash
# Tous les tests
php bin/phpunit

# Tests unitaires seulement
php bin/phpunit tests/Unit/

# Tests fonctionnels seulement
php bin/phpunit tests/Functional/

# Avec rapport de couverture HTML
php bin/phpunit --coverage-html var/coverage/
```

---

## 14. Checklist C7 à C13

```
C7 - Environnement (Cr7.1 installation, Cr7.2 terminal, Cr7.3 IDE) :
[ ] symfony new skillhub-learning --version="7.4.*" --webapp
[ ] symfony check:requirements sans erreur
[ ] PHP 8.2+, Composer, Symfony CLI fonctionnels
[ ] .vscode/extensions.json avec extensions PHP configurées

C8 - Back-end SOLID/DDD (Cr8.1 POO, Cr8.2 MVC, Cr8.3 clarté) :
[ ] Entités dans src/Domain/Entity/ avec attributs Doctrine (PAS annotations)
[ ] Interfaces des dépôts dans src/Domain/Repository/
[ ] Implémentations dans src/Infrastructure/Repository/ (Principe L)
[ ] Services dans src/Application/Service/ (un service = une responsabilité = Principe S)
[ ] DTO d'entrée dans src/Application/DTO/Entree/ (CreerFormationDTO, InscrireApprenantDTO)
[ ] DTO de sortie dans src/Application/DTO/Sortie/ (FormationReponseDTO, PageResultatDTO)
[ ] Contrôleurs minces dans src/Presentation/Controller/Api/V1/ et V2/
[ ] AbstractApiController partagé (DRY - zéro duplication)
[ ] Toutes les variables et méthodes nommées en FRANÇAIS
[ ] Lifecycle Callbacks présents (#[ORM\PrePersist], #[ORM\PreUpdate])
[ ] Relations correctes : ManyToOne, OneToMany, ManyToMany avec mappedBy/inversedBy
[ ] services.yaml : liaison interface -> implémentation (Principe D)

C9 - Sécurité (Cr9.1 ressources, Cr9.2 SSL/SSH) :
[ ] Clés RSA générées (config/jwt/private.pem et public.pem)
[ ] security.yaml avec 3 firewalls (dev, connexion_api, api)
[ ] lexik_jwt_authentication.yaml configuré
[ ] POST /api/connexion renvoie un token JWT
[ ] Routes protégées par #[IsGranted] ou access_control
[ ] Hiérarchie des rôles : ROLE_FORMATEUR > ROLE_USER, ROLE_ADMIN > ROLE_FORMATEUR

C10 - SQL (Cr10.1 schéma, Cr10.2 normalisation, Cr10.3 performance) :
[ ] Schéma en 3NF (pas de redondance, dépendances transitives éliminées)
[ ] Migrations générées et appliquées (php bin/console doctrine:migrations:migrate)
[ ] Contrainte d'unicité (uk_inscription_unique : apprenant + formation)
[ ] Index sur colonnes fréquentes (idx_statut, idx_formateur)
[ ] php bin/console doctrine:schema:validate retourne OK

C11 - NoSQL (Cr11.1 adéquation, Cr11.2 optimisation) :
[ ] MongoDB configuré (config/packages/doctrine_mongodb.yaml)
[ ] Document JournalActivite dans src/Infrastructure/Document/
[ ] Journaux persistés dans MongoDB lors des actions métier
[ ] Justification du choix MongoDB argumentée avec critères

C12 - Arbitrage (Cr12.1 critères décision) :
[ ] Tableau comparatif SQL vs NoSQL présent
[ ] Critères : intégrité, performance, flexibilité, scalabilité, coût
[ ] Choix justifié pour chaque type de données (formations = MySQL, logs = MongoDB)

C13 - Sauvegarde (Cr13.1 plan fiable, Cr13.2 alignement politique) :
[ ] Script scripts/sauvegarde.sh créé et exécutable (chmod +x)
[ ] mysqldump avec --single-transaction (évite le verrou)
[ ] mongodump configuré
[ ] Crontab : 0 2 * * * (chaque nuit à 2h)
[ ] Rotation automatique (find -mtime +7 -delete)
[ ] Procédure de restauration documentée et testée
```
