# Cours 07 - Implémentation SkillHub Mentoring
## Sujet de rattrapage EC03 - Gestion du mentorat

> Application back-end complète répondant aux compétences C7 à C13.
> Durée de l'épreuve : 4h | Symfony 7.4 LTS | MySQL + MongoDB

## Table des matières

1. [Analyse du domaine métier](#1-analyse-du-domaine-métier)
2. [Architecture et structure du projet](#2-architecture-et-structure-du-projet)
3. [C7 - Configuration de l'environnement](#3-c7---configuration-de-lenvironnement)
4. [C10 - Modélisation SQL](#4-c10---modélisation-sql)
5. [C8 - Entités et relations](#5-c8---entités-et-relations)
6. [C8 - Services et logique métier](#6-c8---services-et-logique-métier)
7. [C8 - Contrôleurs](#7-c8---contrôleurs)
8. [C9 - Sécurité](#8-c9---sécurité)
9. [C11 - MongoDB NoSQL](#9-c11---mongodb-nosql)
10. [C12 - Arbitrage SQL vs NoSQL](#10-c12---arbitrage-sql-vs-nosql)
11. [C13 - Sauvegarde](#11-c13---sauvegarde)
12. [Tests](#12-tests)
13. [Checklist de rendu](#13-checklist-de-rendu)

---

## 1. Analyse du domaine métier

### Contexte fonctionnel

SkillHub Mentoring est le module de gestion du mentorat de la plateforme SkillHub. Il permet à une organisation de :
- Mettre en relation des mentors avec des mentorés
- Planifier et suivre des sessions de mentorat
- Définir des objectifs et suivre leur avancement
- Gérer les disponibilités des mentors
- Évaluer les sessions et la progression

### Entités identifiées

| Entité | Description | Rôle dans le système |
|--------|-------------|---------------------|
| `Utilisateur` | Personne connectée (mentor ou mentoré) | Authentification et autorisation |
| `Competence` | Savoir-faire maîtrisé par un mentor | Référentiel de compétences |
| `RelationMentorat` | Lien entre un mentor et un mentoré | Contrat de mentorat |
| `Session` | Rencontre planifiée dans une relation | Suivi des échanges |
| `Objectif` | But à atteindre dans la relation | Suivi de progression |
| `Disponibilite` | Créneau horaire d'un mentor | Planification |
| `Evaluation` | Avis d'un mentoré sur une session | Qualité du mentorat |

### Schéma relationnel (vision globale)

```
Utilisateur (mentor) (N) >----< Competence (N)
Utilisateur (mentor) (1) ----< Disponibilite (N)
Utilisateur (mentor) (1) ----< RelationMentorat (N)
Utilisateur (mentoré) (1) ----< RelationMentorat (N)
RelationMentorat (1) ----< Session (N)
RelationMentorat (1) ----< Objectif (N)
Session (1) ----< Evaluation (1)
```

---

## 2. Architecture et structure du projet

### Structure des dossiers

```
skillhub-mentoring/
├── config/
│   ├── packages/
│   │   ├── doctrine.yaml
│   │   ├── doctrine_mongodb.yaml
│   │   └── security.yaml
│   └── services.yaml
├── migrations/
├── src/
│   ├── Controller/
│   │   ├── RelationMentoratController.php
│   │   ├── SessionController.php
│   │   └── Api/
│   │       └── V1/
│   │           ├── RelationMentoratController.php
│   │           └── SessionController.php
│   ├── Document/
│   │   └── JournalMentorat.php
│   ├── DTO/
│   │   ├── CreerRelationDTO.php
│   │   ├── PlanifierSessionDTO.php
│   │   └── RelationReponseDTO.php
│   ├── Entity/
│   │   ├── Utilisateur.php
│   │   ├── Competence.php
│   │   ├── RelationMentorat.php
│   │   ├── Session.php
│   │   ├── Objectif.php
│   │   ├── Disponibilite.php
│   │   └── Evaluation.php
│   ├── Form/
│   │   ├── RelationMentoratType.php
│   │   └── SessionType.php
│   ├── Repository/
│   │   ├── RelationMentoratRepository.php
│   │   └── SessionRepository.php
│   └── Service/
│       ├── MentoratService.php
│       ├── SessionService.php
│       └── JournalMentoratService.php
├── templates/
│   ├── base.html.twig
│   ├── relation_mentorat/
│   │   └── liste.html.twig
│   └── session/
│       └── planifier.html.twig
└── tests/
    ├── Unit/
    │   └── RelationMentoratTest.php
    └── Functional/
        └── SessionControllerTest.php
```

---

## 3. C7 - Configuration de l'environnement

### Création du projet

```bash
# Créer le projet Symfony 7.4
symfony new skillhub-mentoring --version="7.4.*" --webapp

cd skillhub-mentoring

# Vérifier les prérequis
symfony check:requirements
```

### Installation des dépendances

```bash
# ORM Doctrine
composer require doctrine/orm doctrine/doctrine-bundle

# MongoDB ODM
composer require doctrine/mongodb-odm-bundle

# Sécurité
composer require symfony/security-bundle

# Sérialiseur
composer require symfony/serializer

# Validateur
composer require symfony/validator

# JWT pour l'API
composer require lexik/jwt-authentication-bundle

# Documentation Swagger
composer require nelmio/api-doc-bundle

# Fixtures
composer require --dev doctrine/doctrine-fixtures-bundle fakerphp/faker

# Tests
composer require --dev symfony/test-pack
```

### Configuration .env

```dotenv
# .env
APP_ENV=dev
APP_SECRET=changez_en_production_avec_valeur_aleatoire_securisee

# MySQL
DATABASE_URL="mysql://root:@127.0.0.1:3306/skillhub_mentoring?serverVersion=8.0"

# MongoDB pour journaux
MONGODB_URL=mongodb://127.0.0.1:27017
MONGODB_DB=skillhub_mentoring_logs

# JWT
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=mentorat_jwt_passphrase
```

### Initialisation

```bash
php bin/console doctrine:database:create
php bin/console doctrine:schema:validate
```

---

## 4. C10 - Modélisation SQL

### Schéma normalisé (3NF)

```sql
-- Utilisateurs (mentors et mentorés)
CREATE TABLE utilisateur (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(180) NOT NULL UNIQUE,
    roles JSON NOT NULL,
    mot_de_passe_hash VARCHAR(255) NOT NULL,
    nom VARCHAR(100) NOT NULL,
    prenom VARCHAR(100) NOT NULL,
    biographie TEXT NULL,
    date_inscription DATETIME NOT NULL
);

-- Référentiel de compétences
CREATE TABLE competence (
    id INT AUTO_INCREMENT PRIMARY KEY,
    libelle VARCHAR(150) NOT NULL UNIQUE,
    categorie VARCHAR(100) NULL,
    niveau ENUM('debutant', 'intermediaire', 'avance', 'expert') NOT NULL DEFAULT 'intermediaire'
);

-- Table de jonction : mentor <-> compétence (ManyToMany)
CREATE TABLE utilisateur_competence (
    utilisateur_id INT NOT NULL,
    competence_id INT NOT NULL,
    PRIMARY KEY (utilisateur_id, competence_id),
    FOREIGN KEY (utilisateur_id) REFERENCES utilisateur(id) ON DELETE CASCADE,
    FOREIGN KEY (competence_id) REFERENCES competence(id) ON DELETE CASCADE
);

-- Disponibilités des mentors
CREATE TABLE disponibilite (
    id INT AUTO_INCREMENT PRIMARY KEY,
    jour_semaine TINYINT NOT NULL COMMENT '1=lundi, 7=dimanche',
    heure_debut TIME NOT NULL,
    heure_fin TIME NOT NULL,
    recurrent TINYINT(1) NOT NULL DEFAULT 1,
    mentor_id INT NOT NULL,
    FOREIGN KEY (mentor_id) REFERENCES utilisateur(id) ON DELETE CASCADE
);

-- Relation de mentorat (contrat)
CREATE TABLE relation_mentorat (
    id INT AUTO_INCREMENT PRIMARY KEY,
    date_debut DATE NOT NULL,
    date_fin DATE NULL,
    statut ENUM('en_attente', 'active', 'suspendue', 'terminee') NOT NULL DEFAULT 'en_attente',
    objectif_global TEXT NULL,
    date_creation DATETIME NOT NULL,
    -- Clés étrangères
    mentor_id INT NOT NULL,
    mentore_id INT NOT NULL,
    UNIQUE KEY unique_paire (mentor_id, mentore_id),
    FOREIGN KEY (mentor_id) REFERENCES utilisateur(id) ON DELETE CASCADE,
    FOREIGN KEY (mentore_id) REFERENCES utilisateur(id) ON DELETE CASCADE
);

-- Objectifs de la relation de mentorat
CREATE TABLE objectif (
    id INT AUTO_INCREMENT PRIMARY KEY,
    description TEXT NOT NULL,
    statut ENUM('a_faire', 'en_cours', 'atteint', 'abandonne') NOT NULL DEFAULT 'a_faire',
    date_echeance DATE NULL,
    date_atteint DATETIME NULL,
    relation_mentorat_id INT NOT NULL,
    FOREIGN KEY (relation_mentorat_id) REFERENCES relation_mentorat(id) ON DELETE CASCADE
);

-- Sessions de mentorat
CREATE TABLE session (
    id INT AUTO_INCREMENT PRIMARY KEY,
    date_heure DATETIME NOT NULL,
    duree_minutes INT NOT NULL DEFAULT 60,
    lieu VARCHAR(255) NULL,
    lien_visio VARCHAR(255) NULL,
    statut ENUM('planifiee', 'en_cours', 'terminee', 'annulee') NOT NULL DEFAULT 'planifiee',
    compte_rendu TEXT NULL,
    date_creation DATETIME NOT NULL,
    relation_mentorat_id INT NOT NULL,
    FOREIGN KEY (relation_mentorat_id) REFERENCES relation_mentorat(id) ON DELETE CASCADE
);

-- Évaluations (OneToOne avec Session)
CREATE TABLE evaluation (
    id INT AUTO_INCREMENT PRIMARY KEY,
    note INT NOT NULL COMMENT 'Note de 1 à 5',
    commentaire TEXT NULL,
    date_evaluation DATETIME NOT NULL,
    session_id INT NOT NULL UNIQUE,
    evaluateur_id INT NOT NULL,
    FOREIGN KEY (session_id) REFERENCES session(id) ON DELETE CASCADE,
    FOREIGN KEY (evaluateur_id) REFERENCES utilisateur(id) ON DELETE CASCADE
);
```

---

## 5. C8 - Entités et relations

### Entité Utilisateur

```php
<?php
// src/Entity/Utilisateur.php
namespace App\Entity;

use App\Repository\UtilisateurRepository;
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
    #[Assert\NotBlank]
    #[Assert\Email]
    private string $email = '';

    #[ORM\Column(type: 'json')]
    private array $roles = [];

    #[ORM\Column]
    private string $motDePasseHash = '';

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank]
    private string $nom = '';

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank]
    private string $prenom = '';

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $biographie = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateInscription;

    // ManyToMany : un mentor maîtrise plusieurs compétences
    #[ORM\ManyToMany(targetEntity: Competence::class, inversedBy: 'mentors')]
    #[ORM\JoinTable(name: 'utilisateur_competence')]
    private Collection $competences;

    // OneToMany : un mentor a plusieurs disponibilités
    #[ORM\OneToMany(
        mappedBy: 'mentor',
        targetEntity: Disponibilite::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    private Collection $disponibilites;

    // OneToMany : relations de mentorat en tant que mentor
    #[ORM\OneToMany(mappedBy: 'mentor', targetEntity: RelationMentorat::class)]
    private Collection $relationsEnTantQueMentor;

    // OneToMany : relations de mentorat en tant que mentoré
    #[ORM\OneToMany(mappedBy: 'mentore', targetEntity: RelationMentorat::class)]
    private Collection $relationsEnTantQueMentore;

    public function __construct()
    {
        $this->competences               = new ArrayCollection();
        $this->disponibilites            = new ArrayCollection();
        $this->relationsEnTantQueMentor  = new ArrayCollection();
        $this->relationsEnTantQueMentore = new ArrayCollection();
    }

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateInscription = new \DateTime();
    }

    public function getUserIdentifier(): string { return $this->email; }
    public function getRoles(): array { $r = $this->roles; $r[] = 'ROLE_USER'; return array_unique($r); }
    public function setRoles(array $roles): static { $this->roles = $roles; return $this; }
    public function getPassword(): string { return $this->motDePasseHash; }
    public function setPassword(string $hash): static { $this->motDePasseHash = $hash; return $this; }
    public function eraseCredentials(): void {}

    public function estMentor(): bool { return in_array('ROLE_MENTOR', $this->getRoles()); }
    public function estMentore(): bool { return in_array('ROLE_MENTORE', $this->getRoles()); }

    public function ajouterCompetence(Competence $competence): static
    {
        if (!$this->competences->contains($competence)) {
            $this->competences->add($competence);
        }
        return $this;
    }

    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getEmail(): string { return $this->email; }
    public function setEmail(string $email): static { $this->email = $email; return $this; }
    public function getNom(): string { return $this->nom; }
    public function setNom(string $nom): static { $this->nom = $nom; return $this; }
    public function getPrenom(): string { return $this->prenom; }
    public function setPrenom(string $prenom): static { $this->prenom = $prenom; return $this; }
    public function getNomComplet(): string { return $this->prenom . ' ' . $this->nom; }
    public function getBiographie(): ?string { return $this->biographie; }
    public function setBiographie(?string $bio): static { $this->biographie = $bio; return $this; }
    public function getCompetences(): Collection { return $this->competences; }
    public function getDisponibilites(): Collection { return $this->disponibilites; }
    public function getRelationsEnTantQueMentor(): Collection { return $this->relationsEnTantQueMentor; }
    public function getRelationsEnTantQueMentore(): Collection { return $this->relationsEnTantQueMentore; }
    public function getDateInscription(): \DateTimeInterface { return $this->dateInscription; }
}
```

### Entité RelationMentorat

```php
<?php
// src/Entity/RelationMentorat.php
namespace App\Entity;

use App\Repository\RelationMentoratRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: RelationMentoratRepository::class)]
#[ORM\Table(name: 'relation_mentorat')]
#[ORM\UniqueConstraint(name: 'unique_paire', columns: ['mentor_id', 'mentore_id'])]
#[ORM\HasLifecycleCallbacks]
class RelationMentorat
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'date')]
    #[Assert\NotNull]
    private \DateTimeInterface $dateDebut;

    #[ORM\Column(type: 'date', nullable: true)]
    private ?\DateTimeInterface $dateFin = null;

    #[ORM\Column(length: 20)]
    #[Assert\Choice(choices: ['en_attente', 'active', 'suspendue', 'terminee'])]
    private string $statut = 'en_attente';

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $objectifGlobal = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // ManyToOne : plusieurs relations pour un mentor
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'relationsEnTantQueMentor')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $mentor = null;

    // ManyToOne : plusieurs relations pour un mentoré
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'relationsEnTantQueMentore')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $mentore = null;

    // OneToMany : une relation a plusieurs sessions
    #[ORM\OneToMany(
        mappedBy: 'relationMentorat',
        targetEntity: Session::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    #[ORM\OrderBy(['dateHeure' => 'ASC'])]
    private Collection $sessions;

    // OneToMany : une relation a plusieurs objectifs
    #[ORM\OneToMany(
        mappedBy: 'relationMentorat',
        targetEntity: Objectif::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    private Collection $objectifs;

    public function __construct()
    {
        $this->sessions  = new ArrayCollection();
        $this->objectifs = new ArrayCollection();
    }

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateCreation = new \DateTime();
    }

    // Méthodes métier
    public function activer(): static { $this->statut = 'active'; return $this; }
    public function suspendre(): static { $this->statut = 'suspendue'; return $this; }

    public function terminer(): static
    {
        $this->statut  = 'terminee';
        $this->dateFin = new \DateTime();
        return $this;
    }

    public function estActive(): bool { return $this->statut === 'active'; }

    public function dureeEnJours(): int
    {
        $fin = $this->dateFin ?? new \DateTime();
        return (int) $this->dateDebut->diff($fin)->days;
    }

    public function nombreSessionsTerminees(): int
    {
        return $this->sessions->filter(fn(Session $s) => $s->estTerminee())->count();
    }

    public function nombreObjectifsAtteints(): int
    {
        return $this->objectifs->filter(fn(Objectif $o) => $o->estAtteint())->count();
    }

    public function ajouterSession(Session $session): static
    {
        if (!$this->sessions->contains($session)) {
            $this->sessions->add($session);
            $session->setRelationMentorat($this);
        }
        return $this;
    }

    public function ajouterObjectif(Objectif $objectif): static
    {
        if (!$this->objectifs->contains($objectif)) {
            $this->objectifs->add($objectif);
            $objectif->setRelationMentorat($this);
        }
        return $this;
    }

    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getDateDebut(): \DateTimeInterface { return $this->dateDebut; }
    public function setDateDebut(\DateTimeInterface $date): static { $this->dateDebut = $date; return $this; }
    public function getDateFin(): ?\DateTimeInterface { return $this->dateFin; }
    public function getStatut(): string { return $this->statut; }
    public function setStatut(string $statut): static { $this->statut = $statut; return $this; }
    public function getObjectifGlobal(): ?string { return $this->objectifGlobal; }
    public function setObjectifGlobal(?string $objectif): static { $this->objectifGlobal = $objectif; return $this; }
    public function getDateCreation(): \DateTimeInterface { return $this->dateCreation; }
    public function getMentor(): ?Utilisateur { return $this->mentor; }
    public function setMentor(?Utilisateur $mentor): static { $this->mentor = $mentor; return $this; }
    public function getMentore(): ?Utilisateur { return $this->mentore; }
    public function setMentore(?Utilisateur $mentore): static { $this->mentore = $mentore; return $this; }
    public function getSessions(): Collection { return $this->sessions; }
    public function getObjectifs(): Collection { return $this->objectifs; }
}
```

### Entité Session

```php
<?php
// src/Entity/Session.php
namespace App\Entity;

use App\Repository\SessionRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: SessionRepository::class)]
#[ORM\Table(name: 'session')]
#[ORM\HasLifecycleCallbacks]
class Session
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'datetime')]
    #[Assert\NotNull]
    private \DateTimeInterface $dateHeure;

    #[ORM\Column(type: 'integer')]
    #[Assert\Positive]
    private int $dureeMinutes = 60;

    #[ORM\Column(length: 255, nullable: true)]
    private ?string $lieu = null;

    #[ORM\Column(length: 255, nullable: true)]
    private ?string $lienVisio = null;

    #[ORM\Column(length: 20)]
    #[Assert\Choice(choices: ['planifiee', 'en_cours', 'terminee', 'annulee'])]
    private string $statut = 'planifiee';

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $compteRendu = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // ManyToOne : plusieurs sessions pour une relation de mentorat
    #[ORM\ManyToOne(targetEntity: RelationMentorat::class, inversedBy: 'sessions')]
    #[ORM\JoinColumn(nullable: false)]
    private ?RelationMentorat $relationMentorat = null;

    // OneToOne : une session peut avoir une évaluation
    #[ORM\OneToOne(
        mappedBy: 'session',
        targetEntity: Evaluation::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    private ?Evaluation $evaluation = null;

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateCreation = new \DateTime();
    }

    // Méthodes métier
    public function commencer(): static { $this->statut = 'en_cours'; return $this; }
    public function annuler(): static { $this->statut = 'annulee'; return $this; }

    public function terminer(string $compteRendu): static
    {
        $this->statut      = 'terminee';
        $this->compteRendu = $compteRendu;
        return $this;
    }

    public function estTerminee(): bool { return $this->statut === 'terminee'; }
    public function estPlanifiee(): bool { return $this->statut === 'planifiee'; }
    public function aUneEvaluation(): bool { return $this->evaluation !== null; }

    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getDateHeure(): \DateTimeInterface { return $this->dateHeure; }
    public function setDateHeure(\DateTimeInterface $date): static { $this->dateHeure = $date; return $this; }
    public function getDureeMinutes(): int { return $this->dureeMinutes; }
    public function setDureeMinutes(int $duree): static { $this->dureeMinutes = $duree; return $this; }
    public function getLieu(): ?string { return $this->lieu; }
    public function setLieu(?string $lieu): static { $this->lieu = $lieu; return $this; }
    public function getLienVisio(): ?string { return $this->lienVisio; }
    public function setLienVisio(?string $lien): static { $this->lienVisio = $lien; return $this; }
    public function getStatut(): string { return $this->statut; }
    public function getCompteRendu(): ?string { return $this->compteRendu; }
    public function getDateCreation(): \DateTimeInterface { return $this->dateCreation; }
    public function getRelationMentorat(): ?RelationMentorat { return $this->relationMentorat; }
    public function setRelationMentorat(?RelationMentorat $relation): static { $this->relationMentorat = $relation; return $this; }
    public function getEvaluation(): ?Evaluation { return $this->evaluation; }
    public function setEvaluation(?Evaluation $evaluation): static { $this->evaluation = $evaluation; return $this; }
}
```

### Entité Evaluation

```php
<?php
// src/Entity/Evaluation.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity]
#[ORM\Table(name: 'evaluation')]
#[ORM\HasLifecycleCallbacks]
class Evaluation
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'integer')]
    #[Assert\Range(min: 1, max: 5)]
    private int $note = 3;

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $commentaire = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateEvaluation;

    // OneToOne : une évaluation pour une session (côté propriétaire)
    #[ORM\OneToOne(targetEntity: Session::class, inversedBy: 'evaluation')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Session $session = null;

    // ManyToOne : l'évaluateur (le mentoré)
    #[ORM\ManyToOne(targetEntity: Utilisateur::class)]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $evaluateur = null;

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateEvaluation = new \DateTime();
    }

    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getNote(): int { return $this->note; }
    public function setNote(int $note): static { $this->note = $note; return $this; }
    public function getCommentaire(): ?string { return $this->commentaire; }
    public function setCommentaire(?string $commentaire): static { $this->commentaire = $commentaire; return $this; }
    public function getDateEvaluation(): \DateTimeInterface { return $this->dateEvaluation; }
    public function getSession(): ?Session { return $this->session; }
    public function setSession(?Session $session): static { $this->session = $session; return $this; }
    public function getEvaluateur(): ?Utilisateur { return $this->evaluateur; }
    public function setEvaluateur(?Utilisateur $evaluateur): static { $this->evaluateur = $evaluateur; return $this; }
}
```

### Entité Objectif

```php
<?php
// src/Entity/Objectif.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity]
#[ORM\Table(name: 'objectif')]
class Objectif
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'text')]
    #[Assert\NotBlank]
    private string $description = '';

    #[ORM\Column(length: 20)]
    #[Assert\Choice(choices: ['a_faire', 'en_cours', 'atteint', 'abandonne'])]
    private string $statut = 'a_faire';

    #[ORM\Column(type: 'date', nullable: true)]
    private ?\DateTimeInterface $dateEcheance = null;

    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTimeInterface $dateAtteint = null;

    // ManyToOne : plusieurs objectifs dans une relation
    #[ORM\ManyToOne(targetEntity: RelationMentorat::class, inversedBy: 'objectifs')]
    #[ORM\JoinColumn(nullable: false)]
    private ?RelationMentorat $relationMentorat = null;

    // Méthodes métier
    public function marquerAtteint(): static
    {
        $this->statut      = 'atteint';
        $this->dateAtteint = new \DateTime();
        return $this;
    }

    public function marquerEnCours(): static { $this->statut = 'en_cours'; return $this; }
    public function abandonner(): static { $this->statut = 'abandonne'; return $this; }
    public function estAtteint(): bool { return $this->statut === 'atteint'; }

    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getDescription(): string { return $this->description; }
    public function setDescription(string $description): static { $this->description = $description; return $this; }
    public function getStatut(): string { return $this->statut; }
    public function getDateEcheance(): ?\DateTimeInterface { return $this->dateEcheance; }
    public function setDateEcheance(?\DateTimeInterface $date): static { $this->dateEcheance = $date; return $this; }
    public function getDateAtteint(): ?\DateTimeInterface { return $this->dateAtteint; }
    public function getRelationMentorat(): ?RelationMentorat { return $this->relationMentorat; }
    public function setRelationMentorat(?RelationMentorat $relation): static { $this->relationMentorat = $relation; return $this; }
}
```

### Générer les migrations

```bash
php bin/console make:migration
php bin/console doctrine:migrations:migrate
php bin/console doctrine:schema:validate
```

---

## 6. C8 - Services et logique métier

### MentoratService

```php
<?php
// src/Service/MentoratService.php
namespace App\Service;

use App\DTO\CreerRelationDTO;
use App\Entity\RelationMentorat;
use App\Entity\Utilisateur;
use App\Repository\RelationMentoratRepository;

class MentoratService
{
    public function __construct(
        private readonly RelationMentoratRepository $depotRelation,
        private readonly JournalMentoratService     $serviceJournal
    ) {}

    public function listerRelationsActives(): array
    {
        return $this->depotRelation->trouverParStatut('active');
    }

    public function listerPaginees(int $page, int $parPage, ?string $statut = null): array
    {
        return $this->depotRelation->trouverPaginees($page, $parPage, $statut);
    }

    public function creerRelation(CreerRelationDTO $dto, Utilisateur $mentor, Utilisateur $mentore): RelationMentorat
    {
        // Règle métier : le mentor doit avoir le bon rôle
        if (!$mentor->estMentor()) {
            throw new \LogicException('L\'utilisateur sélectionné n\'est pas un mentor.');
        }

        // Règle métier : vérifier qu'une relation n'existe pas déjà
        $relationExistante = $this->depotRelation->trouverParPaire($mentor, $mentore);
        if ($relationExistante !== null && $relationExistante->estActive()) {
            throw new \RuntimeException('Une relation de mentorat active existe déjà entre ces deux utilisateurs.');
        }

        $relation = new RelationMentorat();
        $relation->setMentor($mentor)
                 ->setMentore($mentore)
                 ->setDateDebut($dto->dateDebut)
                 ->setObjectifGlobal($dto->objectifGlobal)
                 ->activer();

        $this->depotRelation->sauvegarder($relation, viderCache: true);

        $this->serviceJournal->enregistrer('relation_creee', [
            'mentor_id'  => $mentor->getIdentifiant(),
            'mentore_id' => $mentore->getIdentifiant(),
        ]);

        return $relation;
    }

    public function terminerRelation(RelationMentorat $relation): RelationMentorat
    {
        if (!$relation->estActive()) {
            throw new \LogicException('Impossible de terminer une relation qui n\'est pas active.');
        }

        $relation->terminer();
        $this->depotRelation->sauvegarder($relation, viderCache: true);

        $this->serviceJournal->enregistrer('relation_terminee', [
            'relation_id' => $relation->getIdentifiant(),
            'duree_jours' => $relation->dureeEnJours(),
        ]);

        return $relation;
    }
}
```

### SessionService

```php
<?php
// src/Service/SessionService.php
namespace App\Service;

use App\DTO\PlanifierSessionDTO;
use App\Entity\Evaluation;
use App\Entity\RelationMentorat;
use App\Entity\Session;
use App\Entity\Utilisateur;
use App\Repository\SessionRepository;

class SessionService
{
    public function __construct(
        private readonly SessionRepository      $depotSession,
        private readonly JournalMentoratService $serviceJournal
    ) {}

    public function planifier(PlanifierSessionDTO $dto, RelationMentorat $relation): Session
    {
        // Règle métier : la relation doit être active
        if (!$relation->estActive()) {
            throw new \LogicException('Impossible de planifier une session pour une relation inactive.');
        }

        // Règle métier : la date ne peut pas être dans le passé
        if ($dto->dateHeure <= new \DateTime()) {
            throw new \InvalidArgumentException('La date de la session ne peut pas être dans le passé.');
        }

        $session = new Session();
        $session->setDateHeure($dto->dateHeure)
                ->setDureeMinutes($dto->dureeMinutes)
                ->setLieu($dto->lieu)
                ->setLienVisio($dto->lienVisio)
                ->setRelationMentorat($relation);

        $this->depotSession->sauvegarder($session, viderCache: true);

        $this->serviceJournal->enregistrer('session_planifiee', [
            'session_id'  => $session->getIdentifiant(),
            'relation_id' => $relation->getIdentifiant(),
            'date_heure'  => $session->getDateHeure()->format('Y-m-d H:i'),
        ]);

        return $session;
    }

    public function terminer(Session $session, string $compteRendu): Session
    {
        if (!$session->estPlanifiee()) {
            throw new \LogicException('Seules les sessions planifiées peuvent être terminées.');
        }

        $session->terminer($compteRendu);
        $this->depotSession->sauvegarder($session, viderCache: true);

        return $session;
    }

    public function evaluer(Session $session, Utilisateur $evaluateur, int $note, ?string $commentaire): Session
    {
        if (!$session->estTerminee()) {
            throw new \LogicException('Impossible d\'évaluer une session qui n\'est pas terminée.');
        }

        if ($session->aUneEvaluation()) {
            throw new \LogicException('Cette session a déjà été évaluée.');
        }

        $evaluation = new Evaluation();
        $evaluation->setNote($note)
                   ->setCommentaire($commentaire)
                   ->setSession($session)
                   ->setEvaluateur($evaluateur);

        $session->setEvaluation($evaluation);
        $this->depotSession->sauvegarder($session, viderCache: true);

        return $session;
    }
}
```

### RelationMentoratRepository

```php
<?php
// src/Repository/RelationMentoratRepository.php
namespace App\Repository;

use App\Entity\RelationMentorat;
use App\Entity\Utilisateur;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\ORM\Tools\Pagination\Paginator;
use Doctrine\Persistence\ManagerRegistry;

class RelationMentoratRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registre)
    {
        parent::__construct($registre, RelationMentorat::class);
    }

    public function sauvegarder(RelationMentorat $relation, bool $viderCache = false): void
    {
        $this->getEntityManager()->persist($relation);
        if ($viderCache) {
            $this->getEntityManager()->flush();
        }
    }

    public function trouverParStatut(string $statut): array
    {
        return $this->createQueryBuilder('r')
            ->leftJoin('r.mentor', 'm')->addSelect('m')
            ->leftJoin('r.mentore', 'me')->addSelect('me')
            ->where('r.statut = :statut')
            ->setParameter('statut', $statut)
            ->orderBy('r.dateCreation', 'DESC')
            ->getQuery()
            ->getResult();
    }

    public function trouverParPaire(Utilisateur $mentor, Utilisateur $mentore): ?RelationMentorat
    {
        return $this->createQueryBuilder('r')
            ->where('r.mentor = :mentor')
            ->andWhere('r.mentore = :mentore')
            ->setParameter('mentor', $mentor)
            ->setParameter('mentore', $mentore)
            ->getQuery()
            ->getOneOrNullResult();
    }

    public function trouverPaginees(int $page, int $parPage, ?string $statut = null): array
    {
        $constructeur = $this->createQueryBuilder('r')
            ->leftJoin('r.mentor', 'm')->addSelect('m')
            ->leftJoin('r.mentore', 'me')->addSelect('me')
            ->orderBy('r.dateCreation', 'DESC');

        if ($statut !== null) {
            $constructeur->andWhere('r.statut = :statut')->setParameter('statut', $statut);
        }

        $constructeur
            ->setFirstResult(($page - 1) * $parPage)
            ->setMaxResults($parPage);

        $paginateur = new Paginator($constructeur);

        return [
            'relations' => iterator_to_array($paginateur),
            'total'     => count($paginateur),
        ];
    }

    public function trouverRelationsDuMentor(Utilisateur $mentor): array
    {
        return $this->createQueryBuilder('r')
            ->leftJoin('r.mentore', 'me')->addSelect('me')
            ->leftJoin('r.sessions', 's')->addSelect('s')
            ->where('r.mentor = :mentor')
            ->andWhere('r.statut = :statut')
            ->setParameter('mentor', $mentor)
            ->setParameter('statut', 'active')
            ->orderBy('r.dateDebut', 'ASC')
            ->getQuery()
            ->getResult();
    }
}
```

---

## 7. C8 - Contrôleurs

### Contrôleur API REST - Relations de mentorat

```php
<?php
// src/Controller/Api/V1/RelationMentoratController.php
namespace App\Controller\Api\V1;

use App\DTO\CreerRelationDTO;
use App\DTO\RelationReponseDTO;
use App\Entity\RelationMentorat;
use App\Service\MentoratService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Security\Http\Attribute\IsGranted;
use Symfony\Component\Serializer\SerializerInterface;
use Symfony\Component\Validator\Validator\ValidatorInterface;
use OpenApi\Attributes as OA;

#[Route('/api/v1', name: 'api_v1_')]
#[OA\Tag(name: 'Relations de mentorat')]
class RelationMentoratController extends AbstractController
{
    public function __construct(
        private readonly MentoratService     $serviceMentorat,
        private readonly SerializerInterface $serialiseur,
        private readonly ValidatorInterface  $validateur
    ) {}

    #[Route('/relations', name: 'relation_liste', methods: ['GET'])]
    #[IsGranted('ROLE_USER')]
    public function liste(Request $requete): JsonResponse
    {
        $page    = max(1, (int) $requete->query->get('page', 1));
        $parPage = min(50, max(1, (int) $requete->query->get('par_page', 10)));
        $statut  = $requete->query->get('statut');

        $resultat = $this->serviceMentorat->listerPaginees($page, $parPage, $statut);

        return $this->json([
            'donnees'    => array_map(
                fn(RelationMentorat $r) => RelationReponseDTO::depuisEntite($r),
                $resultat['relations']
            ),
            'pagination' => [
                'page_actuelle' => $page,
                'par_page'      => $parPage,
                'total'         => $resultat['total'],
                'total_pages'   => (int) ceil($resultat['total'] / $parPage),
            ],
        ]);
    }

    #[Route('/relations', name: 'relation_creer', methods: ['POST'])]
    #[IsGranted('ROLE_ADMIN')]
    public function creer(Request $requete): JsonResponse
    {
        $dto = $this->serialiseur->deserialize($requete->getContent(), CreerRelationDTO::class, 'json');
        $erreurs = $this->validateur->validate($dto);

        if (count($erreurs) > 0) {
            $erreursFormatees = [];
            foreach ($erreurs as $erreur) {
                $erreursFormatees[$erreur->getPropertyPath()][] = $erreur->getMessage();
            }
            return $this->json([
                'message' => 'Données invalides',
                'erreurs' => $erreursFormatees,
            ], Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        try {
            $relation = $this->serviceMentorat->creerRelation($dto, $dto->mentor, $dto->mentore);
            return $this->json(RelationReponseDTO::depuisEntite($relation), Response::HTTP_CREATED);
        } catch (\LogicException | \RuntimeException $e) {
            return $this->json(['message' => $e->getMessage()], Response::HTTP_CONFLICT);
        }
    }

    #[Route('/relations/{identifiant}/terminer', name: 'relation_terminer', methods: ['POST'])]
    #[IsGranted('ROLE_ADMIN')]
    public function terminer(int $identifiant): JsonResponse
    {
        $relation = $this->serviceMentorat->trouverParId($identifiant);

        if ($relation === null) {
            return $this->json(['message' => 'Relation de mentorat non trouvée'], Response::HTTP_NOT_FOUND);
        }

        try {
            $this->serviceMentorat->terminerRelation($relation);
            return $this->json(['message' => 'Relation de mentorat terminée avec succès']);
        } catch (\LogicException $e) {
            return $this->json(['message' => $e->getMessage()], Response::HTTP_BAD_REQUEST);
        }
    }
}
```

### Contrôleur API REST - Sessions

```php
<?php
// src/Controller/Api/V1/SessionController.php
namespace App\Controller\Api\V1;

use App\DTO\PlanifierSessionDTO;
use App\Entity\RelationMentorat;
use App\Entity\Session;
use App\Service\SessionService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Serializer\SerializerInterface;
use Symfony\Component\Validator\Validator\ValidatorInterface;
use OpenApi\Attributes as OA;

#[Route('/api/v1', name: 'api_v1_session_')]
#[OA\Tag(name: 'Sessions de mentorat')]
class SessionController extends AbstractController
{
    public function __construct(
        private readonly SessionService      $serviceSession,
        private readonly SerializerInterface $serialiseur,
        private readonly ValidatorInterface  $validateur
    ) {}

    #[Route('/relations/{relationId}/sessions', name: 'planifier', methods: ['POST'])]
    public function planifier(int $relationId, Request $requete): JsonResponse
    {
        $dto = $this->serialiseur->deserialize($requete->getContent(), PlanifierSessionDTO::class, 'json');
        $erreurs = $this->validateur->validate($dto);

        if (count($erreurs) > 0) {
            return $this->json(['erreurs' => (string) $erreurs], Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        // Charger la relation depuis la BDD (simplifié ici)
        $relation = $this->getRelation($relationId);
        if ($relation === null) {
            return $this->json(['message' => 'Relation non trouvée'], Response::HTTP_NOT_FOUND);
        }

        try {
            $session = $this->serviceSession->planifier($dto, $relation);
            return $this->json([
                'identifiant' => $session->getIdentifiant(),
                'date_heure'  => $session->getDateHeure()->format('Y-m-d H:i'),
                'statut'      => $session->getStatut(),
            ], Response::HTTP_CREATED);
        } catch (\Exception $e) {
            return $this->json(['message' => $e->getMessage()], Response::HTTP_BAD_REQUEST);
        }
    }

    #[Route('/sessions/{identifiant}/evaluer', name: 'evaluer', methods: ['POST'])]
    public function evaluer(int $identifiant, Request $requete): JsonResponse
    {
        $donnees = json_decode($requete->getContent(), true);

        $note        = (int) ($donnees['note'] ?? 0);
        $commentaire = $donnees['commentaire'] ?? null;

        if ($note < 1 || $note > 5) {
            return $this->json(['message' => 'La note doit être entre 1 et 5'], Response::HTTP_BAD_REQUEST);
        }

        // Charger la session (simplifié)
        $session = $this->getSession($identifiant);
        if ($session === null) {
            return $this->json(['message' => 'Session non trouvée'], Response::HTTP_NOT_FOUND);
        }

        try {
            $this->serviceSession->evaluer($session, $this->getUser(), $note, $commentaire);
            return $this->json(['message' => 'Évaluation enregistrée avec succès']);
        } catch (\LogicException $e) {
            return $this->json(['message' => $e->getMessage()], Response::HTTP_BAD_REQUEST);
        }
    }

    private function getRelation(int $id): ?RelationMentorat { return null; }
    private function getSession(int $id): ?Session { return null; }
}
```

---

## 8. C9 - Sécurité

### Configuration security.yaml

```yaml
# config/packages/security.yaml
security:
    password_hashers:
        App\Entity\Utilisateur:
            algorithm: auto

    providers:
        fournisseur_utilisateurs:
            entity:
                class: App\Entity\Utilisateur
                property: email

    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false

        connexion_api:
            pattern: ^/api/connexion
            stateless: true
            json_login:
                check_path: /api/connexion
                username_path: email
                password_path: motDePasse
                success_handler: lexik_jwt_authentication.handler.authentication_success
                failure_handler: lexik_jwt_authentication.handler.authentication_failure

        api:
            pattern: ^/api
            stateless: true
            jwt: ~

        main:
            lazy: true
            provider: fournisseur_utilisateurs
            form_login:
                login_path: app_connexion
                check_path: app_connexion
                default_target_path: relation_liste
            logout:
                path: app_deconnexion

    access_control:
        - { path: ^/api/connexion, roles: PUBLIC_ACCESS }
        - { path: ^/api/doc, roles: PUBLIC_ACCESS }
        - { path: ^/api, roles: IS_AUTHENTICATED_FULLY }
        - { path: ^/connexion, roles: PUBLIC_ACCESS }
        - { path: ^/relations, roles: ROLE_USER }
        - { path: ^/admin, roles: ROLE_ADMIN }

    role_hierarchy:
        ROLE_MENTOR: [ROLE_USER]
        ROLE_MENTORE: [ROLE_USER]
        ROLE_ADMIN: [ROLE_MENTOR, ROLE_MENTORE]
```

---

## 9. C11 - MongoDB NoSQL

### Document JournalMentorat

```php
<?php
// src/Document/JournalMentorat.php
namespace App\Document;

use Doctrine\ODM\MongoDB\Mapping\Annotations as ODM;

#[ODM\Document(collection: 'journaux_mentorat')]
class JournalMentorat
{
    #[ODM\Id]
    private ?string $identifiant = null;

    #[ODM\Field(type: 'string')]
    private string $action = '';

    #[ODM\Field(type: 'int')]
    private int $utilisateurId = 0;

    #[ODM\Field(type: 'date')]
    private \DateTime $dateAction;

    // Données flexibles selon l'action (création, session, évaluation...)
    #[ODM\Field(type: 'hash')]
    private array $donnees = [];

    #[ODM\Field(type: 'string')]
    private string $adresseIp = '';

    public function __construct(string $action, int $utilisateurId, array $donnees = [])
    {
        $this->action        = $action;
        $this->utilisateurId = $utilisateurId;
        $this->donnees       = $donnees;
        $this->dateAction    = new \DateTime();
        $this->adresseIp     = $_SERVER['REMOTE_ADDR'] ?? 'inconnue';
    }

    public function getIdentifiant(): ?string { return $this->identifiant; }
    public function getAction(): string { return $this->action; }
    public function getUtilisateurId(): int { return $this->utilisateurId; }
    public function getDateAction(): \DateTime { return $this->dateAction; }
    public function getDonnees(): array { return $this->donnees; }
}
```

### Service de journalisation MongoDB

```php
<?php
// src/Service/JournalMentoratService.php
namespace App\Service;

use App\Document\JournalMentorat;
use Doctrine\ODM\MongoDB\DocumentManager;
use Symfony\Bundle\SecurityBundle\Security;

class JournalMentoratService
{
    public function __construct(
        private readonly DocumentManager $documentManager,
        private readonly Security        $securite
    ) {}

    public function enregistrer(string $action, array $donnees = []): void
    {
        $utilisateur   = $this->securite->getUser();
        $utilisateurId = $utilisateur?->getIdentifiant() ?? 0;

        $journal = new JournalMentorat($action, $utilisateurId, $donnees);

        $this->documentManager->persist($journal);
        $this->documentManager->flush();
    }
}
```

---

## 10. C12 - Arbitrage SQL vs NoSQL

### Tableau de décision

| Donnée | Technologie | Raison |
|--------|-------------|--------|
| Utilisateurs, rôles | MySQL | Intégrité stricte, relations |
| Relations de mentorat | MySQL | Contrainte d'unicité (1 relation par paire) |
| Sessions | MySQL | Relations avec évaluations, requêtes ORDER BY date |
| Objectifs | MySQL | Liés à la relation, suivi de progression |
| Évaluations | MySQL | Contrainte OneToOne avec session |
| Journaux d'activité | MongoDB | Schéma flexible, écriture intensive, pas de relations |
| Sessions MongoDB | MongoDB | Si ajout de features de chat ou commentaires libres |

### Justification formelle (phrase pour le correcteur)

> "J'ai choisi MySQL pour les données métier (relations, sessions, objectifs) car elles nécessitent des contraintes d'intégrité référentielle strictes et des jointures complexes. MongoDB est utilisé pour les journaux d'activité car chaque action a une structure de données différente, et le schéma flexible de MongoDB évite d'avoir à créer une migration à chaque nouveau type d'événement. De plus, les journaux représentent un volume d'écriture intense pour lequel MongoDB offre de meilleures performances."

---

## 11. C13 - Sauvegarde

### Script de sauvegarde automatisé

```bash
#!/bin/bash
# scripts/sauvegarde_mentorat.sh

DATE=$(date +%Y%m%d_%H%M%S)
REPERTOIRE_BACKUP="/backups/skillhub-mentoring"

mkdir -p $REPERTOIRE_BACKUP/mysql
mkdir -p $REPERTOIRE_BACKUP/mongo

# Sauvegarde MySQL complète
mysqldump \
  --user=$MYSQL_USER \
  --password=$MYSQL_PASSWORD \
  --single-transaction \
  --routines \
  $MYSQL_DATABASE \
  | gzip > $REPERTOIRE_BACKUP/mysql/dump_$DATE.sql.gz

echo "MySQL sauvegardé : dump_$DATE.sql.gz"

# Sauvegarde MongoDB
mongodump \
  --uri=$MONGODB_URL \
  --db=$MONGODB_DB \
  --out=$REPERTOIRE_BACKUP/mongo/dump_$DATE/

echo "MongoDB sauvegardé : dump_$DATE/"

# Rotation : supprimer les sauvegardes de plus de 7 jours
find $REPERTOIRE_BACKUP/mysql/ -name "*.sql.gz" -mtime +7 -delete
find $REPERTOIRE_BACKUP/mongo/ -maxdepth 1 -type d -mtime +7 -exec rm -rf {} +

echo "Sauvegarde terminée avec succès - $DATE"
```

### Fréquence et politique

| Type de données | Fréquence | Rétention | Priorité |
|-----------------|-----------|-----------|----------|
| MySQL (relations, sessions) | Quotidienne à 2h | 7 jours locaux, 30 jours S3 | Critique |
| MySQL (objectifs, évaluations) | Quotidienne à 2h | 7 jours | Critique |
| MongoDB (journaux) | Hebdomadaire | 1 mois | Normale |
| Fichiers uploads | Quotidienne | 14 jours | Haute |

### Automatisation avec cron

```bash
# Crontab : sauvegarde quotidienne à 2h du matin
0 2 * * * /var/www/skillhub-mentoring/scripts/sauvegarde_mentorat.sh >> /var/log/sauvegarde.log 2>&1

# Vérification de la sauvegarde (alerte si erreur)
30 2 * * * ls /backups/skillhub-mentoring/mysql/dump_$(date +%Y%m%d)*.sql.gz || echo "ALERTE: Sauvegarde échouée" | mail -s "Backup Failed" admin@example.com
```

### Procédure de restauration

```bash
# Étape 1 : restaurer MySQL
gunzip < /backups/mysql/dump_20240115_020000.sql.gz \
  | mysql -u$MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DATABASE

# Étape 2 : restaurer MongoDB
mongorestore \
  --uri=$MONGODB_URL \
  --db=$MONGODB_DB \
  /backups/mongo/dump_20240115_020000/$MONGODB_DB/

echo "Restauration terminée"
```

---

## 12. Tests

### Test unitaire - RelationMentorat

```php
<?php
// tests/Unit/RelationMentoratTest.php
namespace App\Tests\Unit;

use App\Entity\RelationMentorat;
use PHPUnit\Framework\TestCase;

class RelationMentoratTest extends TestCase
{
    public function testRelationCreeeAvecStatutEnAttente(): void
    {
        $relation = new RelationMentorat();
        $this->assertEquals('en_attente', $relation->getStatut());
        $this->assertFalse($relation->estActive());
    }

    public function testActiverRelation(): void
    {
        $relation = new RelationMentorat();
        $relation->activer();
        $this->assertTrue($relation->estActive());
        $this->assertEquals('active', $relation->getStatut());
    }

    public function testTerminerRelationSetDateFin(): void
    {
        $relation = new RelationMentorat();
        $relation->setDateDebut(new \DateTime('-30 days'));
        $relation->activer();
        $relation->terminer();

        $this->assertEquals('terminee', $relation->getStatut());
        $this->assertNotNull($relation->getDateFin());
        $this->assertGreaterThan(0, $relation->dureeEnJours());
    }
}
```

### Test unitaire - Session

```php
<?php
// tests/Unit/SessionTest.php
namespace App\Tests\Unit;

use App\Entity\Session;
use PHPUnit\Framework\TestCase;

class SessionTest extends TestCase
{
    public function testSessionPlanifieeParDefaut(): void
    {
        $session = new Session();
        $this->assertEquals('planifiee', $session->getStatut());
        $this->assertTrue($session->estPlanifiee());
        $this->assertFalse($session->estTerminee());
    }

    public function testTerminerSessionAvecCompteRendu(): void
    {
        $session = new Session();
        $session->terminer('Séance productive sur PHP 8.2');

        $this->assertTrue($session->estTerminee());
        $this->assertEquals('Séance productive sur PHP 8.2', $session->getCompteRendu());
    }

    public function testSessionSansEvaluationInitialement(): void
    {
        $session = new Session();
        $this->assertFalse($session->aUneEvaluation());
        $this->assertNull($session->getEvaluation());
    }
}
```

### Lancer les tests

```bash
php bin/phpunit
php bin/phpunit tests/Unit/
php bin/phpunit --coverage-html var/coverage/
```

---

## 13. Checklist de rendu

### Vérification compétence par compétence

```
C7 - Environnement de développement :
[ ] Symfony 7.4 installé avec symfony new
[ ] PHP 8.2+, Composer fonctionnels
[ ] IDE configuré (PHPStorm / VS Code avec extensions PHP)
[ ] Commandes symfony check:requirements passent sans erreur

C8 - Back-end POO et MVC :
[ ] Entités avec attributs Doctrine (PAS d'annotations)
[ ] Relations correctes : ManyToOne, OneToMany, OneToOne, ManyToMany
[ ] Services séparés des contrôleurs (logique métier dans Service)
[ ] Contrôleurs minces (max 10-15 lignes par méthode)
[ ] Méthodes métier dans les entités (estActive(), terminer(), etc.)
[ ] DTO pour les entrées API et les réponses
[ ] Nommage en français cohérent

C9 - Sécurité :
[ ] security.yaml configuré
[ ] Rôles : ROLE_MENTOR, ROLE_MENTORE, ROLE_ADMIN
[ ] Hiérarchie des rôles définie
[ ] Routes protégées avec #[IsGranted] ou access_control
[ ] JWT configuré pour l'API

C10 - Base de données SQL :
[ ] Schéma en 3NF (pas de redondance)
[ ] Clés étrangères correctes
[ ] Contrainte d'unicité (paire mentor/mentoré)
[ ] Migrations générées et appliquées
[ ] Validation des données avec Assert\

C11 - NoSQL MongoDB :
[ ] MongoDB configuré (doctrine_mongodb.yaml)
[ ] Document JournalMentorat créé
[ ] Journaux persistés dans MongoDB
[ ] Justification du choix argumentée

C12 - Arbitrage :
[ ] Tableau comparatif SQL vs NoSQL
[ ] Justification de chaque choix avec critères (intégrité, performance, flexibilité)
[ ] Cohérence avec les besoins métier

C13 - Sauvegarde :
[ ] Script mysqldump automatisé
[ ] Script mongodump automatisé
[ ] Crontab configuré
[ ] Politique de rétention définie
[ ] Procédure de restauration documentée
```

### Commandes de vérification finale

```bash
# Vérifier le schéma BDD
php bin/console doctrine:schema:validate

# Vérifier les routes définies
php bin/console debug:router

# Vérifier les services Symfony
php bin/console debug:container

# Lancer les tests
php bin/phpunit --verbose

# Démarrer le serveur
symfony serve -d
# Tester : http://localhost:8000/api/doc
# Tester : http://localhost:8000/api/v1/relations
```
