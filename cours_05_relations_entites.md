# Cours 05 - Les Relations entre Entités Doctrine
## Comprendre avec des exemples du quotidien

> Ce cours te montre CHAQUE type de relation avec plusieurs exemples concrets tirés de la vraie vie, pas seulement du code abstrait.

## Table des matières

1. [Comprendre les relations - La base](#1-comprendre-les-relations---la-base)
2. [ManyToOne et OneToMany - La plus courante](#2-manytoone-et-onetomany---la-plus-courante)
3. [OneToOne - Un pour un](#3-onetoone---un-pour-un)
4. [ManyToMany - Plusieurs pour plusieurs](#4-manytomany---plusieurs-pour-plusieurs)
5. [Choisir la bonne relation - Méthode pratique](#5-choisir-la-bonne-relation---méthode-pratique)
6. [Les options importantes](#6-les-options-importantes)
7. [Le problème N+1 et comment l'éviter](#7-le-problème-n1-et-comment-léviter)
8. [Cas pratique complet SkillHub Tickets](#8-cas-pratique-complet-skillhub-tickets)
9. [Erreurs fréquentes et solutions](#9-erreurs-fréquentes-et-solutions)
10. [Résumé visuel de toutes les relations](#10-résumé-visuel-de-toutes-les-relations)

---

## 1. Comprendre les relations - La base

### Qu'est-ce qu'une relation ?

Dans une base de données, une **relation** lie deux tables entre elles. Au lieu de dupliquer des données, on crée un lien.

**Sans relation (données dupliquées = BAD) :**
```
Table ticket :
| id | titre                | nom_utilisateur | email_utilisateur    |
|----|---------------------|-----------------|---------------------|
| 1  | Bug de connexion    | Jean Dupont     | jean@example.com    |
| 2  | Page lente          | Jean Dupont     | jean@example.com    |
| 3  | Erreur 500          | Marie Martin    | marie@example.com   |
```

Problème : si Jean change d'email, il faut modifier plusieurs lignes. C'est la redondance.

**Avec une relation (données liées = GOOD) :**
```
Table utilisateur :          Table ticket :
| id | nom      | email      | | id | titre           | utilisateur_id |
|----|----------|------------| |----|-----------------|----------------|
| 1  | Jean     | jean@...   | | 1  | Bug de connexion | 1              |
| 2  | Marie    | marie@...  | | 2  | Page lente       | 1              |
                              | 3  | Erreur 500       | 2              |
```

Un seul endroit pour l'email de Jean. Si il change, une seule ligne à modifier.

### La clé étrangère

Une **clé étrangère** (foreign key) est une colonne qui pointe vers la clé primaire d'une autre table. Dans l'exemple ci-dessus, `utilisateur_id` dans la table `ticket` est une clé étrangère qui pointe vers l'`id` de la table `utilisateur`.

### Les 4 types de relations

| Relation | Traduction française | Exemple |
|----------|---------------------|---------|
| `ManyToOne` | Plusieurs vers un | Plusieurs tickets appartiennent à un seul utilisateur |
| `OneToMany` | Un vers plusieurs | Un utilisateur possède plusieurs tickets |
| `OneToOne` | Un vers un | Un ticket a un seul rapport détaillé |
| `ManyToMany` | Plusieurs vers plusieurs | Un ticket peut avoir plusieurs étiquettes |

> **Note importante :** ManyToOne et OneToMany sont les deux faces d'une même relation. C'est comme "un chat a un maitre" (ManyToOne du chat) et "un maitre a plusieurs chats" (OneToMany du maitre).

---

## 2. ManyToOne et OneToMany - La plus courante

### La question magique pour identifier cette relation

Pose-toi ces 2 questions :
- "Un [A] peut-il avoir plusieurs [B] ?"
- "Un [B] peut-il avoir plusieurs [A] ?"

Si la réponse est **OUI puis NON**, c'est ManyToOne/OneToMany.

### Exemple 1 : Tickets et Utilisateur

Question : "Un utilisateur peut-il avoir plusieurs tickets ?" → **OUI**
Question : "Un ticket peut-il avoir plusieurs utilisateurs (propriétaires) ?" → **NON**

Donc : Un utilisateur --> Plusieurs tickets
- Du côté utilisateur : `OneToMany` (un utilisateur, plusieurs tickets)
- Du côté ticket : `ManyToOne` (plusieurs tickets, un utilisateur)

```
Utilisateur (1) ----< Ticket (N)
```

```php
// Entité Ticket - côté "Plusieurs" (ManyToOne)
// C'est le côté qui a la clé étrangère dans la BDD
#[ORM\Entity]
class Ticket
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 255)]
    private string $titre = '';

    // ManyToOne : "plusieurs tickets appartiennent à un utilisateur"
    // targetEntity = l'entité cible
    // inversedBy = le nom de la Collection dans Utilisateur
    // nullable = false : chaque ticket DOIT avoir un propriétaire
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'tickets')]
    #[ORM\JoinColumn(nullable: false)]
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

```php
// Entité Utilisateur - côté "Un" (OneToMany)
// Ce côté n'a PAS de clé étrangère dans la BDD (c'est l'autre table qui l'a)
#[ORM\Entity]
class Utilisateur
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 100)]
    private string $nom = '';

    // OneToMany : "un utilisateur a plusieurs tickets"
    // mappedBy = le nom de la propriété dans Ticket qui pointe vers Utilisateur
    // cascade persist+remove = si on sauvegarde/supprime l'utilisateur, ses tickets suivent
    // orphanRemoval = si on retire un ticket de la collection, il est supprimé en BDD
    #[ORM\OneToMany(
        mappedBy: 'proprietaire',
        targetEntity: Ticket::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    private Collection $tickets;

    public function __construct()
    {
        // IMPORTANT : toujours initialiser la Collection dans le constructeur
        $this->tickets = new ArrayCollection();
    }

    public function getTickets(): Collection
    {
        return $this->tickets;
    }

    // Méthode pour ajouter un ticket
    public function ajouterTicket(Ticket $ticket): static
    {
        if (!$this->tickets->contains($ticket)) {
            $this->tickets->add($ticket);
            $ticket->setProprietaire($this); // Synchronise les deux côtés
        }
        return $this;
    }

    // Méthode pour retirer un ticket
    public function retirerTicket(Ticket $ticket): static
    {
        if ($this->tickets->removeElement($ticket)) {
            // Détache le ticket de l'utilisateur si c'est bien cet utilisateur
            if ($ticket->getProprietaire() === $this) {
                $ticket->setProprietaire(null);
            }
        }
        return $this;
    }
}
```

**Ce que Doctrine crée en BDD :**
```sql
CREATE TABLE utilisateur (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(100) NOT NULL
);

CREATE TABLE ticket (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titre VARCHAR(255) NOT NULL,
    proprietaire_id INT NOT NULL,  -- Clé étrangère ici, pas dans utilisateur !
    FOREIGN KEY (proprietaire_id) REFERENCES utilisateur(id)
);
```

**Utilisation dans le code :**
```php
// Créer un ticket et le lier à un utilisateur
$utilisateur = $depotUtilisateur->find(1);
$ticket = new Ticket();
$ticket->setTitre('Problème de connexion');
$ticket->setProprietaire($utilisateur); // Lie le ticket à l'utilisateur

// OU passer par la collection de l'utilisateur
$utilisateur->ajouterTicket($ticket);

// Récupérer tous les tickets d'un utilisateur
$tickets = $utilisateur->getTickets(); // Collection de Ticket
foreach ($tickets as $ticket) {
    echo $ticket->getTitre();
}
```

### Exemple 2 : Articles et Catégorie (même principe)

Question : "Une catégorie peut-elle avoir plusieurs articles ?" → **OUI**
Question : "Un article peut-il appartenir à plusieurs catégories ?" → **NON** (ici on dit qu'un article a une seule catégorie)

```php
// Article - côté ManyToOne
#[ORM\Entity]
class Article
{
    #[ORM\ManyToOne(targetEntity: Categorie::class, inversedBy: 'articles')]
    #[ORM\JoinColumn(nullable: true)] // nullable : un article peut ne pas avoir de catégorie
    private ?Categorie $categorie = null;
}

// Categorie - côté OneToMany
#[ORM\Entity]
class Categorie
{
    #[ORM\OneToMany(mappedBy: 'categorie', targetEntity: Article::class)]
    private Collection $articles;

    public function __construct()
    {
        $this->articles = new ArrayCollection();
    }
}
```

### Exemple 3 : Commentaires et Ticket

Question : "Un ticket peut-il avoir plusieurs commentaires ?" → **OUI**
Question : "Un commentaire peut-il appartenir à plusieurs tickets ?" → **NON**

```php
// Commentaire - côté ManyToOne
#[ORM\Entity]
class Commentaire
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(type: 'text')]
    private string $contenu = '';

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // Un commentaire appartient à un ticket
    #[ORM\ManyToOne(targetEntity: Ticket::class, inversedBy: 'commentaires')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Ticket $ticket = null;

    // Un commentaire est écrit par un utilisateur
    #[ORM\ManyToOne(targetEntity: Utilisateur::class)]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $auteur = null;
}

// Ticket - côté OneToMany
#[ORM\Entity]
class Ticket
{
    // Un ticket a plusieurs commentaires
    #[ORM\OneToMany(
        mappedBy: 'ticket',
        targetEntity: Commentaire::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    #[ORM\OrderBy(['dateCreation' => 'ASC'])] // Trie les commentaires par date
    private Collection $commentaires;

    public function __construct()
    {
        $this->commentaires = new ArrayCollection();
    }
}
```

---

## 3. OneToOne - Un pour un

### La question magique

"Un [A] a-t-il exactement un seul [B], et ce [B] appartient-il exactement à ce [A] ?"

Si la réponse est **OUI des deux côtés**, c'est OneToOne.

### Exemple 1 : Utilisateur et Profil

Question : "Un utilisateur a-t-il exactement un profil ?" → **OUI**
Question : "Un profil appartient-il exactement à un utilisateur ?" → **OUI**

```
Utilisateur (1) <--> Profil (1)
```

```php
// Entité Utilisateur - côté propriétaire (celui qui a la clé étrangère)
#[ORM\Entity]
class Utilisateur
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    // OneToOne : un utilisateur a un seul profil
    // cascade persist+remove : si on sauvegarde/supprime l'utilisateur, son profil suit
    #[ORM\OneToOne(cascade: ['persist', 'remove'])]
    #[ORM\JoinColumn(nullable: true)] // nullable : le profil n'est pas obligatoire au début
    private ?ProfilUtilisateur $profil = null;

    public function getProfil(): ?ProfilUtilisateur
    {
        return $this->profil;
    }

    public function setProfil(?ProfilUtilisateur $profil): static
    {
        $this->profil = $profil;
        return $this;
    }
}
```

```php
// Entité ProfilUtilisateur - côté inverse
#[ORM\Entity]
class ProfilUtilisateur
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 100, nullable: true)]
    private ?string $biographie = null;

    #[ORM\Column(length: 20, nullable: true)]
    private ?string $telephone = null;

    // Côté inverse : mappedBy pointe vers la propriété "profil" dans Utilisateur
    #[ORM\OneToOne(mappedBy: 'profil', targetEntity: Utilisateur::class)]
    private ?Utilisateur $utilisateur = null;

    public function getUtilisateur(): ?Utilisateur
    {
        return $this->utilisateur;
    }

    // Important : synchroniser les deux côtés
    public function setUtilisateur(?Utilisateur $utilisateur): static
    {
        // Démêle l'ancien lien si nécessaire
        if ($utilisateur === null && $this->utilisateur !== null) {
            $this->utilisateur->setProfil(null);
        }

        // Crée le nouveau lien
        if ($utilisateur !== null && $utilisateur->getProfil() !== $this) {
            $utilisateur->setProfil($this);
        }

        $this->utilisateur = $utilisateur;
        return $this;
    }
}
```

**Ce que Doctrine crée en BDD :**
```sql
CREATE TABLE utilisateur (
    id INT AUTO_INCREMENT PRIMARY KEY,
    profil_id INT NULL UNIQUE,  -- UNIQUE garantit le "un pour un"
    FOREIGN KEY (profil_id) REFERENCES profil_utilisateur(id)
);

CREATE TABLE profil_utilisateur (
    id INT AUTO_INCREMENT PRIMARY KEY,
    biographie VARCHAR(100),
    telephone VARCHAR(20)
);
```

**Utilisation :**
```php
// Créer un utilisateur avec son profil
$utilisateur = new Utilisateur();
$utilisateur->setEmail('jean@example.com');

$profil = new ProfilUtilisateur();
$profil->setBiographie('Développeur PHP passionné');
$profil->setTelephone('06 12 34 56 78');

$utilisateur->setProfil($profil); // Lie les deux entités

$gestionnaire->persist($utilisateur); // Persist profil aussi grâce à cascade
$gestionnaire->flush();

// Accéder au profil depuis l'utilisateur
$profil = $utilisateur->getProfil();
echo $profil->getBiographie();

// Accéder à l'utilisateur depuis le profil
$utilisateur = $profil->getUtilisateur();
echo $utilisateur->getEmail();
```

### Exemple 2 : Ticket et Rapport de résolution

```php
// Ticket
#[ORM\Entity]
class Ticket
{
    // Un ticket peut avoir UN rapport de résolution
    #[ORM\OneToOne(cascade: ['persist', 'remove'])]
    #[ORM\JoinColumn(nullable: true)] // Un ticket ouvert n'a pas encore de rapport
    private ?RapportResolution $rapport = null;
}

// RapportResolution
#[ORM\Entity]
class RapportResolution
{
    #[ORM\Column(type: 'text')]
    private string $solution = '';

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateResolution;

    #[ORM\Column(type: 'integer', nullable: true)]
    private ?int $dureeMinutes = null;

    #[ORM\OneToOne(mappedBy: 'rapport', targetEntity: Ticket::class)]
    private ?Ticket $ticket = null;
}
```

---

## 4. ManyToMany - Plusieurs pour plusieurs

### La question magique

"Un [A] peut-il avoir plusieurs [B] ?"
"Un [B] peut-il avoir plusieurs [A] ?"

Si la réponse est **OUI des deux côtés**, c'est ManyToMany.

### Exemple 1 : Tickets et Étiquettes

Question : "Un ticket peut-il avoir plusieurs étiquettes ?" → **OUI** (bug, urgent, front-end...)
Question : "Une étiquette peut-elle être sur plusieurs tickets ?" → **OUI** (bug peut être sur 50 tickets)

```
Ticket (N) <--> Etiquette (N)
```

Doctrine crée automatiquement une **table de jonction** entre les deux.

```php
// Entité Ticket - côté propriétaire (définit la table de jonction)
#[ORM\Entity]
class Ticket
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    // ManyToMany : un ticket a plusieurs étiquettes
    // inversedBy = nom de la Collection dans Etiquette
    #[ORM\ManyToMany(targetEntity: Etiquette::class, inversedBy: 'tickets')]
    // JoinTable : définit le nom de la table de jonction et ses colonnes
    #[ORM\JoinTable(
        name: 'ticket_etiquette',          // Nom de la table de jonction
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

    public function getEtiquettes(): Collection
    {
        return $this->etiquettes;
    }

    public function ajouterEtiquette(Etiquette $etiquette): static
    {
        if (!$this->etiquettes->contains($etiquette)) {
            $this->etiquettes->add($etiquette);
            $etiquette->ajouterTicket($this); // Synchronise l'autre côté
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

    #[ORM\Column(length: 7)]
    private string $couleur = '#3498db'; // Couleur hexadécimale

    // Côté inverse : mappedBy pointe vers la propriété "etiquettes" dans Ticket
    #[ORM\ManyToMany(mappedBy: 'etiquettes', targetEntity: Ticket::class)]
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

**Ce que Doctrine crée en BDD :**
```sql
CREATE TABLE etiquette (
    id INT AUTO_INCREMENT PRIMARY KEY,
    libelle VARCHAR(50) NOT NULL,
    couleur VARCHAR(7) NOT NULL
);

CREATE TABLE ticket_etiquette (
    ticket_id INT NOT NULL,
    etiquette_id INT NOT NULL,
    PRIMARY KEY (ticket_id, etiquette_id),         -- Clé primaire composite
    FOREIGN KEY (ticket_id) REFERENCES ticket(id),
    FOREIGN KEY (etiquette_id) REFERENCES etiquette(id)
);
```

**Utilisation :**
```php
// Créer des étiquettes
$etiquetteBug   = new Etiquette();
$etiquetteBug->setLibelle('bug')->setCouleur('#e74c3c');

$etiquetteUrgent = new Etiquette();
$etiquetteUrgent->setLibelle('urgent')->setCouleur('#f39c12');

// Créer un ticket et lui ajouter des étiquettes
$ticket = new Ticket();
$ticket->setTitre('Connexion impossible');
$ticket->ajouterEtiquette($etiquetteBug);    // Ajoute l'étiquette bug
$ticket->ajouterEtiquette($etiquetteUrgent); // Ajoute l'étiquette urgent

$gestionnaire->persist($etiquetteBug);
$gestionnaire->persist($etiquetteUrgent);
$gestionnaire->persist($ticket);
$gestionnaire->flush();

// Récupérer les étiquettes d'un ticket
foreach ($ticket->getEtiquettes() as $etiquette) {
    echo $etiquette->getLibelle(); // "bug", "urgent"
}

// Récupérer tous les tickets avec l'étiquette "bug"
foreach ($etiquetteBug->getTickets() as $ticket) {
    echo $ticket->getTitre();
}
```

### Exemple 2 : Formations et Compétences (SkillHub)

Question : "Une formation couvre-t-elle plusieurs compétences ?" → **OUI**
Question : "Une compétence peut-elle être couverte par plusieurs formations ?" → **OUI**

```php
#[ORM\Entity]
class Formation
{
    #[ORM\ManyToMany(targetEntity: Competence::class, inversedBy: 'formations')]
    #[ORM\JoinTable(name: 'formation_competence')]
    private Collection $competences;

    public function __construct()
    {
        $this->competences = new ArrayCollection();
    }
}

#[ORM\Entity]
class Competence
{
    #[ORM\ManyToMany(mappedBy: 'competences', targetEntity: Formation::class)]
    private Collection $formations;

    public function __construct()
    {
        $this->formations = new ArrayCollection();
    }
}
```

### Exemple 3 : ManyToMany avec attributs supplémentaires

Parfois la table de jonction a des colonnes supplémentaires (ex: note, date d'inscription). Dans ce cas, on crée une **entité de jonction** :

```php
// Au lieu de ManyToMany direct, on crée une entité intermédiaire
// Exemple : Inscription d'un utilisateur à une formation, avec sa note

#[ORM\Entity]
class Inscription
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    // ManyToOne vers Utilisateur
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'inscriptions')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $utilisateur = null;

    // ManyToOne vers Formation
    #[ORM\ManyToOne(targetEntity: Formation::class, inversedBy: 'inscriptions')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Formation $formation = null;

    // Attributs supplémentaires de la relation
    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateInscription;

    #[ORM\Column(type: 'float', nullable: true)]
    private ?float $note = null;

    #[ORM\Column(type: 'boolean')]
    private bool $estTerminee = false;
}
```

---

## 5. Choisir la bonne relation - Méthode pratique

### La méthode des 2 questions

Pour choisir entre ManyToOne, OneToOne et ManyToMany, pose toujours ces 2 questions :

```
Question A : "Un [entité A] peut-il avoir PLUSIEURS [entité B] ?"
Question B : "Un [entité B] peut-il avoir PLUSIEURS [entité A] ?"
```

| Réponse A | Réponse B | Relation |
|-----------|-----------|----------|
| OUI | NON | OneToMany (A) / ManyToOne (B) |
| NON | OUI | ManyToOne (A) / OneToMany (B) |
| NON | NON | OneToOne |
| OUI | OUI | ManyToMany |

### Exemples d'application

| Entité A | Entité B | A vers B ? | B vers A ? | Relation |
|----------|----------|------------|------------|----------|
| Ticket | Utilisateur | NON (1 proprio) | OUI (N tickets) | Ticket ManyToOne Utilisateur |
| Ticket | Commentaire | OUI | NON | Ticket OneToMany Commentaire |
| Utilisateur | Profil | NON | NON | OneToOne |
| Ticket | Etiquette | OUI | OUI | ManyToMany |
| Formation | Competence | OUI | OUI | ManyToMany |
| Commande | Client | NON | OUI | Commande ManyToOne Client |
| Article | Categorie | NON (1 catégorie) | OUI | Article ManyToOne Categorie |

---

## 6. Les options importantes

### cascade

`cascade` définit ce qui se passe sur les entités liées quand on agit sur l'entité principale.

```php
// cascade: ['persist'] = quand on persiste le ticket, Doctrine persiste aussi les commentaires
// cascade: ['remove'] = quand on supprime le ticket, Doctrine supprime aussi les commentaires
// cascade: ['persist', 'remove'] = les deux

#[ORM\OneToMany(
    mappedBy: 'ticket',
    targetEntity: Commentaire::class,
    cascade: ['persist', 'remove']
)]
private Collection $commentaires;
```

**Sans cascade :**
```php
// Doit persister chaque entité manuellement
$ticket = new Ticket();
$commentaire = new Commentaire();
$commentaire->setContenu('Cela fonctionne chez moi');
$commentaire->setTicket($ticket);

$gestionnaire->persist($ticket);
$gestionnaire->persist($commentaire); // Obligatoire sans cascade
$gestionnaire->flush();
```

**Avec cascade persist :**
```php
$ticket = new Ticket();
$ticket->ajouterCommentaire($commentaire);

$gestionnaire->persist($ticket); // Commentaire persisté automatiquement
$gestionnaire->flush();
```

### orphanRemoval

`orphanRemoval: true` supprime automatiquement en BDD les entités enfants qui ne sont plus dans la collection.

```php
#[ORM\OneToMany(
    mappedBy: 'ticket',
    targetEntity: Commentaire::class,
    orphanRemoval: true  // Si on retire un commentaire de la collection, il est supprimé
)]
private Collection $commentaires;

// Avec orphanRemoval:
$ticket->retirerCommentaire($commentaire);
$gestionnaire->flush(); // Commentaire supprimé en BDD automatiquement
```

### JoinColumn - nullable

```php
// nullable: false = la clé étrangère NE PEUT PAS être NULL (valeur obligatoire)
#[ORM\JoinColumn(nullable: false)]
private ?Utilisateur $proprietaire = null;

// nullable: true = la clé étrangère peut être NULL (valeur optionnelle)
#[ORM\JoinColumn(nullable: true)]
private ?Categorie $categorie = null;
```

**En BDD :**
```sql
-- nullable: false
proprietaire_id INT NOT NULL  -- Interdit les NULL

-- nullable: true
categorie_id INT NULL         -- Autorise les NULL
```

### OrderBy

```php
// Trier les commentaires par date automatiquement
#[ORM\OneToMany(mappedBy: 'ticket', targetEntity: Commentaire::class)]
#[ORM\OrderBy(['dateCreation' => 'ASC'])]
private Collection $commentaires;
```

### fetch - LAZY vs EAGER

```php
// LAZY (par défaut) : charge les données liées seulement quand on y accède
#[ORM\ManyToOne(fetch: 'LAZY')]  // Ne charge PAS l'utilisateur immédiatement
private ?Utilisateur $proprietaire = null;

// EAGER : charge les données liées immédiatement avec la requête principale
#[ORM\ManyToOne(fetch: 'EAGER')]  // Charge l'utilisateur en même temps que le ticket
private ?Utilisateur $proprietaire = null;
```

---

## 7. Le problème N+1 et comment l'éviter

### Qu'est-ce que le problème N+1 ?

C'est un problème de performance très courant avec les ORM. Il se produit quand on fait 1 requête pour récupérer une liste, puis N requêtes pour récupérer les données liées de chaque élément.

**Exemple du problème :**
```php
// 1 requête pour récupérer les 100 tickets
$tickets = $depotTicket->findAll();

foreach ($tickets as $ticket) {
    // 1 requête par ticket pour récupérer le propriétaire = 100 requêtes !
    echo $ticket->getProprietaire()->getNom();
}
// TOTAL : 1 + 100 = 101 requêtes ! C'est le problème N+1
```

**Solution : le JOIN dans le Repository**
```php
// Dans TicketRepository
public function trouverAvecProprietaires(): array
{
    return $this->createQueryBuilder('t')
        ->leftJoin('t.proprietaire', 'u')  // JOIN les utilisateurs
        ->addSelect('u')                    // Charge les données utilisateur
        ->getQuery()
        ->getResult();
    // TOTAL : 1 seule requête avec JOIN
}
```

---

## 8. Cas pratique complet SkillHub Tickets

### Schéma complet des entités

```
Utilisateur (1) ----< Ticket (N)         [ManyToOne]
Ticket (1) -----< Commentaire (N)        [OneToMany]
Ticket (1) <---> RapportResolution (1)   [OneToOne]
Ticket (N) <----> Etiquette (N)          [ManyToMany]
Ticket (N) -----> Categorie (1)          [ManyToOne]
```

### Code complet de toutes les entités

```php
// Ticket.php - Entité principale
#[ORM\Entity(repositoryClass: TicketRepository::class)]
#[ORM\HasLifecycleCallbacks]
class Ticket
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $identifiant = null;

    #[ORM\Column(length: 255)]
    private string $titre = '';

    #[ORM\Column(length: 50)]
    private string $statut = 'ouvert';

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $description = null;

    #[ORM\Column(type: 'datetime')]
    private \DateTimeInterface $dateCreation;

    // Relation ManyToOne : plusieurs tickets, un seul propriétaire
    #[ORM\ManyToOne(targetEntity: Utilisateur::class, inversedBy: 'tickets')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Utilisateur $proprietaire = null;

    // Relation ManyToOne : plusieurs tickets, une seule catégorie (optionnelle)
    #[ORM\ManyToOne(targetEntity: Categorie::class, inversedBy: 'tickets')]
    #[ORM\JoinColumn(nullable: true)]
    private ?Categorie $categorie = null;

    // Relation OneToMany : un ticket, plusieurs commentaires
    #[ORM\OneToMany(
        mappedBy: 'ticket',
        targetEntity: Commentaire::class,
        cascade: ['persist', 'remove'],
        orphanRemoval: true
    )]
    #[ORM\OrderBy(['dateCreation' => 'ASC'])]
    private Collection $commentaires;

    // Relation OneToOne : un ticket a au plus un rapport de résolution
    #[ORM\OneToOne(cascade: ['persist', 'remove'])]
    #[ORM\JoinColumn(nullable: true)]
    private ?RapportResolution $rapport = null;

    // Relation ManyToMany : un ticket peut avoir plusieurs étiquettes
    #[ORM\ManyToMany(targetEntity: Etiquette::class, inversedBy: 'tickets')]
    #[ORM\JoinTable(name: 'ticket_etiquette')]
    private Collection $etiquettes;

    public function __construct()
    {
        $this->commentaires = new ArrayCollection();
        $this->etiquettes   = new ArrayCollection();
    }

    #[ORM\PrePersist]
    public function initialiserDate(): void
    {
        $this->dateCreation = new \DateTime();
    }

    // Getters / Setters
    public function getIdentifiant(): ?int { return $this->identifiant; }
    public function getTitre(): string { return $this->titre; }
    public function setTitre(string $titre): static { $this->titre = $titre; return $this; }
    public function getStatut(): string { return $this->statut; }
    public function setStatut(string $statut): static { $this->statut = $statut; return $this; }
    public function getDescription(): ?string { return $this->description; }
    public function setDescription(?string $description): static { $this->description = $description; return $this; }
    public function getDateCreation(): \DateTimeInterface { return $this->dateCreation; }
    public function getProprietaire(): ?Utilisateur { return $this->proprietaire; }
    public function setProprietaire(?Utilisateur $proprietaire): static { $this->proprietaire = $proprietaire; return $this; }
    public function getCategorie(): ?Categorie { return $this->categorie; }
    public function setCategorie(?Categorie $categorie): static { $this->categorie = $categorie; return $this; }
    public function getCommentaires(): Collection { return $this->commentaires; }
    public function getRapport(): ?RapportResolution { return $this->rapport; }
    public function setRapport(?RapportResolution $rapport): static { $this->rapport = $rapport; return $this; }
    public function getEtiquettes(): Collection { return $this->etiquettes; }

    public function ajouterCommentaire(Commentaire $commentaire): static
    {
        if (!$this->commentaires->contains($commentaire)) {
            $this->commentaires->add($commentaire);
            $commentaire->setTicket($this);
        }
        return $this;
    }

    public function ajouterEtiquette(Etiquette $etiquette): static
    {
        if (!$this->etiquettes->contains($etiquette)) {
            $this->etiquettes->add($etiquette);
            $etiquette->ajouterTicket($this);
        }
        return $this;
    }

    public function estOuvert(): bool { return $this->statut === 'ouvert'; }
    public function fermer(): static { $this->statut = 'ferme'; return $this; }
}
```

### Utilisation complète en pratique

```php
// Créer un ticket avec toutes ses relations
$proprietaire = $depotUtilisateur->find(1);

$etiquetteBug    = $depotEtiquette->findOneBy(['libelle' => 'bug']);
$etiquetteUrgent = $depotEtiquette->findOneBy(['libelle' => 'urgent']);

$categorie = $depotCategorie->findOneBy(['libelle' => 'Authentification']);

$ticket = new Ticket();
$ticket->setTitre('Impossible de se connecter depuis ce matin')
       ->setStatut('ouvert')
       ->setDescription('Le bouton de connexion ne répond plus.')
       ->setProprietaire($proprietaire)
       ->setCategorie($categorie);

$ticket->ajouterEtiquette($etiquetteBug);
$ticket->ajouterEtiquette($etiquetteUrgent);

$commentaire = new Commentaire();
$commentaire->setContenu('Le problème est survenu après la mise à jour d\'hier soir')
            ->setAuteur($proprietaire);
$ticket->ajouterCommentaire($commentaire);

$gestionnaire->persist($ticket); // Commentaire persisté automatiquement via cascade
$gestionnaire->flush();

// Requêter les données avec toutes les relations
$ticketsOuverts = $depotTicket->createQueryBuilder('t')
    ->leftJoin('t.proprietaire', 'u')->addSelect('u')
    ->leftJoin('t.etiquettes', 'e')->addSelect('e')
    ->leftJoin('t.categorie', 'c')->addSelect('c')
    ->where('t.statut = :statut')
    ->setParameter('statut', 'ouvert')
    ->orderBy('t.dateCreation', 'DESC')
    ->getQuery()
    ->getResult();
```

---

## 9. Erreurs fréquentes et solutions

### Erreur 1 : Oublier d'initialiser la Collection

```php
// MAUVAIS : Collection non initialisée
class Ticket
{
    private Collection $commentaires; // Pas initialisé !

    public function ajouterCommentaire(Commentaire $c): static
    {
        $this->commentaires->add($c); // Erreur : "Call to member function add() on null"
    }
}

// BON : initialiser dans le constructeur
class Ticket
{
    private Collection $commentaires;

    public function __construct()
    {
        $this->commentaires = new ArrayCollection(); // Toujours initialiser !
    }
}
```

### Erreur 2 : Confondre mappedBy et inversedBy

```
mappedBy  = "Je suis le côté INVERSE. La propriété qui me référence dans l'autre entité s'appelle..."
inversedBy = "Je suis le côté PROPRIÉTAIRE. Ma Collection dans l'autre entité s'appelle..."
```

**Règle simple :**
- Le côté qui a `inversedBy` est **propriétaire** (c'est sa table qui a la clé étrangère)
- Le côté qui a `mappedBy` est **inverse** (il ne gère pas la clé étrangère)

```php
// Ticket a la clé étrangère proprietaire_id -> Ticket est PROPRIÉTAIRE
class Ticket
{
    #[ORM\ManyToOne(inversedBy: 'tickets')]  // inversedBy = je suis propriétaire
    private ?Utilisateur $proprietaire = null;
}

// Utilisateur n'a pas de clé étrangère -> Utilisateur est INVERSE
class Utilisateur
{
    #[ORM\OneToMany(mappedBy: 'proprietaire')]  // mappedBy = je suis l'inverse
    private Collection $tickets;
}
```

### Erreur 3 : Ne pas synchroniser les deux côtés

```php
// MAUVAIS : ne met à jour qu'un côté
$ticket->setProprietaire($utilisateur);
// $utilisateur->getTickets() ne contient pas encore ce ticket !

// BON : synchroniser les deux côtés via les méthodes helper
$utilisateur->ajouterTicket($ticket);
// Dans la méthode ajouterTicket :
// $this->tickets->add($ticket);
// $ticket->setProprietaire($this); <- Synchronise le côté ticket aussi
```

### Erreur 4 : Utiliser EntityManager au lieu du Repository

```php
// MAUVAIS : requête dans le contrôleur
$tickets = $gestionnaire->getRepository(Ticket::class)->findAll();

// BON : méthode dans le Repository injectée dans le service
class TicketService
{
    public function __construct(
        private readonly TicketRepository $depotTicket
    ) {}

    public function listerTous(): array
    {
        return $this->depotTicket->findAll();
    }
}
```

---

## 10. Résumé visuel de toutes les relations

### Schéma récapitulatif

```
ManyToOne / OneToMany :
Ticket ------> Utilisateur
(N)              (1)
"Plusieurs tickets, un seul propriétaire"
Clé étrangère : dans la table Ticket (utilisateur_id)

OneToOne :
Utilisateur <----> Profil
(1)                 (1)
"Un utilisateur, un seul profil"
Clé étrangère : dans la table qui a JoinColumn (Utilisateur -> profil_id)

ManyToMany :
Ticket <--------> Etiquette
(N)                  (N)
"Un ticket, plusieurs étiquettes. Une étiquette, plusieurs tickets"
Table de jonction : ticket_etiquette (ticket_id, etiquette_id)
```

### Tableau de référence rapide

| Que je veux modéliser | Relation à utiliser | Clé étrangère |
|-----------------------|---------------------|---------------|
| Plusieurs A pour un B | A: ManyToOne, B: OneToMany | Dans la table A |
| Un A pour un B | A: OneToOne (avec JoinColumn), B: OneToOne (avec mappedBy) | Dans la table A |
| Plusieurs A pour plusieurs B | A: ManyToMany (inversedBy), B: ManyToMany (mappedBy) | Table de jonction séparée |

### Commandes après avoir créé les relations

```bash
# Vérifier que les entités sont cohérentes
php bin/console doctrine:schema:validate

# Générer la migration
php bin/console make:migration

# Vérifier le SQL généré AVANT d'appliquer
# (ouvrir le fichier dans migrations/)

# Appliquer la migration
php bin/console doctrine:migrations:migrate

# Voir le schéma BDD actuel
php bin/console doctrine:schema:update --dump-sql
```
