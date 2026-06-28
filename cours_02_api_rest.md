# Cours 02 - API REST documentée avec Symfony 7.4
## Projet fil rouge : SkillHub Tickets

> Une API REST transforme votre application en **service consommable par d'autres clients** : application mobile, front-end JavaScript, autre microservice.

## Table des matières

1. [Qu'est-ce qu'une API REST](#1-quest-ce-quune-api-rest)
2. [Installation des dépendances API](#2-installation-des-dépendances-api)
3. [Architecture d'une API Symfony](#3-architecture-dune-api-symfony)
4. [Les contrôleurs API](#4-les-contrôleurs-api)
5. [Les codes HTTP](#5-les-codes-http)
6. [La sérialisation JSON](#6-la-sérialisation-json)
7. [Les DTO pour l'API](#7-les-dto-pour-lapi)
8. [La validation des données](#8-la-validation-des-données)
9. [La pagination](#9-la-pagination)
10. [Le versioning d'API](#10-le-versioning-dapi)
11. [La documentation Swagger OpenAPI](#11-la-documentation-swagger-openapi)
12. [La sécurité API avec JWT](#12-la-sécurité-api-avec-jwt)
13. [Gestion des erreurs](#13-gestion-des-erreurs)
14. [Les tests de l'API](#14-les-tests-de-lapi)
15. [Tableau récapitulatif des endpoints](#15-tableau-récapitulatif-des-endpoints)

---

## 1. Qu'est-ce qu'une API REST

### Définition

Une **API REST** (Application Programming Interface - Representational State Transfer) est une interface qui permet à des applications de communiquer entre elles via le protocole HTTP.

**REST** impose des règles simples :
- Chaque ressource a une URL unique
- On utilise les méthodes HTTP pour les actions (GET, POST, PUT, PATCH, DELETE)
- Les réponses sont en JSON (ou XML)
- L'API est **sans état** : chaque requête contient toutes les informations nécessaires

### Les méthodes HTTP et leur signification

| Méthode | Action | Exemple |
|---------|--------|---------|
| `GET` | Lire des données | `GET /api/v1/tickets` = liste des tickets |
| `POST` | Créer une ressource | `POST /api/v1/tickets` = créer un ticket |
| `PUT` | Remplacer une ressource entière | `PUT /api/v1/tickets/1` = remplacer le ticket 1 |
| `PATCH` | Modifier partiellement | `PATCH /api/v1/tickets/1` = modifier un champ |
| `DELETE` | Supprimer | `DELETE /api/v1/tickets/1` = supprimer le ticket 1 |

### Structure d'une requête/réponse

```
Requête :
  POST /api/v1/tickets HTTP/1.1
  Content-Type: application/json
  Authorization: Bearer eyJhbGc...

  {
    "titre": "Problème de connexion",
    "statut": "ouvert"
  }

Réponse :
  HTTP/1.1 201 Created
  Content-Type: application/json

  {
    "identifiant": 42,
    "titre": "Problème de connexion",
    "statut": "ouvert",
    "dateCreation": "2024-01-15 10:30:00"
  }
```

---

## 2. Installation des dépendances API

```bash
# Sérialiseur Symfony (convertit les objets PHP en JSON)
composer require symfony/serializer

# Annotations de validation
composer require symfony/validator

# API Platform (optionnel mais puissant)
# composer require api-platform/core

# NelmioApiDocBundle pour la documentation Swagger
composer require nelmio/api-doc-bundle

# LexikJWTAuthenticationBundle pour JWT
composer require lexik/jwt-authentication-bundle

# Générer les clés JWT
php bin/console lexik:jwt:generate-keypair
```

### Configuration .env

```dotenv
# .env
DATABASE_URL="mysql://utilisateur:motdepasse@127.0.0.1:3306/skillhub_tickets"

# Durée de validité du token JWT (en secondes)
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=votre_phrase_secrete
JWT_TOKEN_TTL=3600
```

---

## 3. Architecture d'une API Symfony

### Structure des dossiers

```
src/
├── Controller/
│   └── Api/
│       └── V1/
│           └── TicketController.php    # Contrôleur API v1
├── DTO/
│   ├── CreerTicketDTO.php              # Données d'entrée création
│   ├── ModifierTicketDTO.php           # Données d'entrée modification
│   └── TicketReponseDTO.php            # Données de sortie
├── Entity/
│   └── Ticket.php                      # Entité Doctrine
├── Repository/
│   └── TicketRepository.php            # Requêtes BDD avec pagination
└── Service/
    └── TicketService.php               # Logique métier
```

### Séparation des responsabilités

```
Client (Postman, Mobile, Front-end)
        ↓ Requête HTTP + JSON
Contrôleur API
        ↓ Désérialise + Valide le DTO d'entrée
Service métier
        ↓ Appelle le Repository
Repository
        ↓ Requête BDD paginée
Service métier
        ↓ Retourne l'entité
Contrôleur API
        ↓ Convertit en DTO de sortie
        ↓ Sérialise en JSON
Client ← Réponse HTTP + JSON
```

---

## 4. Les contrôleurs API

### Contrôleur API complet avec pagination

```php
<?php

namespace App\Controller\Api\V1;

use App\DTO\CreerTicketDTO;
use App\DTO\ModifierTicketDTO;
use App\DTO\TicketReponseDTO;
use App\Entity\Ticket;
use App\Service\TicketService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Serializer\SerializerInterface;
use Symfony\Component\Validator\Validator\ValidatorInterface;
use Nelmio\ApiDocBundle\Attribute\Model;
use OpenApi\Attributes as OA;

#[Route('/api/v1', name: 'api_v1_')]
#[OA\Tag(name: 'Tickets')]
class TicketController extends AbstractController
{
    public function __construct(
        private readonly TicketService       $serviceTicket,
        private readonly SerializerInterface $serialiseur,
        private readonly ValidatorInterface  $validateur
    ) {}

    /**
     * Liste tous les tickets avec pagination
     */
    #[Route('/tickets', name: 'ticket_liste', methods: ['GET'])]
    #[OA\Get(
        summary: 'Récupère la liste paginée des tickets',
        parameters: [
            new OA\Parameter(name: 'page', in: 'query', description: 'Numéro de page (défaut: 1)', schema: new OA\Schema(type: 'integer')),
            new OA\Parameter(name: 'par_page', in: 'query', description: 'Nombre par page (défaut: 10, max: 50)', schema: new OA\Schema(type: 'integer')),
            new OA\Parameter(name: 'statut', in: 'query', description: 'Filtrer par statut', schema: new OA\Schema(type: 'string')),
        ],
        responses: [
            new OA\Response(response: 200, description: 'Liste des tickets paginée')
        ]
    )]
    public function liste(Request $requete): JsonResponse
    {
        $page     = max(1, (int) $requete->query->get('page', 1));
        $parPage  = min(50, max(1, (int) $requete->query->get('par_page', 10)));
        $statut   = $requete->query->get('statut');

        $resultat = $this->serviceTicket->listerPagines($page, $parPage, $statut);

        return $this->json([
            'donnees'     => array_map(
                fn(Ticket $ticket) => TicketReponseDTO::depuisEntite($ticket),
                $resultat['tickets']
            ),
            'pagination' => [
                'page_actuelle' => $page,
                'par_page'      => $parPage,
                'total'         => $resultat['total'],
                'total_pages'   => (int) ceil($resultat['total'] / $parPage),
            ],
        ]);
    }

    /**
     * Affiche un ticket par son identifiant
     */
    #[Route('/tickets/{identifiant}', name: 'ticket_voir', methods: ['GET'])]
    #[OA\Get(summary: 'Récupère un ticket par son identifiant')]
    #[OA\Response(response: 200, description: 'Le ticket demandé')]
    #[OA\Response(response: 404, description: 'Ticket non trouvé')]
    public function voir(int $identifiant): JsonResponse
    {
        $ticket = $this->serviceTicket->trouverParId($identifiant);

        if ($ticket === null) {
            return $this->json(
                ['message' => 'Ticket non trouvé', 'code' => 404],
                Response::HTTP_NOT_FOUND
            );
        }

        return $this->json(TicketReponseDTO::depuisEntite($ticket));
    }

    /**
     * Crée un nouveau ticket
     */
    #[Route('/tickets', name: 'ticket_creer', methods: ['POST'])]
    #[OA\Post(summary: 'Crée un nouveau ticket')]
    #[OA\RequestBody(
        required: true,
        content: new OA\JsonContent(ref: new Model(type: CreerTicketDTO::class))
    )]
    #[OA\Response(response: 201, description: 'Ticket créé avec succès')]
    #[OA\Response(response: 422, description: 'Données invalides')]
    public function creer(Request $requete): JsonResponse
    {
        // Désérialise le JSON en DTO
        $dto = $this->serialiseur->deserialize(
            $requete->getContent(),
            CreerTicketDTO::class,
            'json'
        );

        // Valide le DTO
        $erreurs = $this->validateur->validate($dto);
        if (count($erreurs) > 0) {
            return $this->json(
                $this->formaterErreurs($erreurs),
                Response::HTTP_UNPROCESSABLE_ENTITY
            );
        }

        $ticket = $this->serviceTicket->creerDepuisDTO($dto);

        return $this->json(
            TicketReponseDTO::depuisEntite($ticket),
            Response::HTTP_CREATED
        );
    }

    /**
     * Modifie partiellement un ticket (PATCH)
     */
    #[Route('/tickets/{identifiant}', name: 'ticket_modifier', methods: ['PATCH'])]
    #[OA\Patch(summary: 'Modifie partiellement un ticket')]
    #[OA\Response(response: 200, description: 'Ticket modifié')]
    #[OA\Response(response: 404, description: 'Ticket non trouvé')]
    #[OA\Response(response: 422, description: 'Données invalides')]
    public function modifier(int $identifiant, Request $requete): JsonResponse
    {
        $ticket = $this->serviceTicket->trouverParId($identifiant);

        if ($ticket === null) {
            return $this->json(
                ['message' => 'Ticket non trouvé'],
                Response::HTTP_NOT_FOUND
            );
        }

        $dto = $this->serialiseur->deserialize(
            $requete->getContent(),
            ModifierTicketDTO::class,
            'json'
        );

        $erreurs = $this->validateur->validate($dto);
        if (count($erreurs) > 0) {
            return $this->json(
                $this->formaterErreurs($erreurs),
                Response::HTTP_UNPROCESSABLE_ENTITY
            );
        }

        $ticket = $this->serviceTicket->modifierDepuisDTO($ticket, $dto);

        return $this->json(TicketReponseDTO::depuisEntite($ticket));
    }

    /**
     * Supprime un ticket
     */
    #[Route('/tickets/{identifiant}', name: 'ticket_supprimer', methods: ['DELETE'])]
    #[OA\Delete(summary: 'Supprime un ticket')]
    #[OA\Response(response: 204, description: 'Ticket supprimé')]
    #[OA\Response(response: 404, description: 'Ticket non trouvé')]
    public function supprimer(int $identifiant): JsonResponse
    {
        $ticket = $this->serviceTicket->trouverParId($identifiant);

        if ($ticket === null) {
            return $this->json(
                ['message' => 'Ticket non trouvé'],
                Response::HTTP_NOT_FOUND
            );
        }

        $this->serviceTicket->supprimer($ticket);

        return $this->json(null, Response::HTTP_NO_CONTENT);
    }

    // Formate les erreurs de validation pour la réponse JSON
    private function formaterErreurs(iterable $erreurs): array
    {
        $erreursFormatees = [];
        foreach ($erreurs as $erreur) {
            $erreursFormatees[$erreur->getPropertyPath()][] = $erreur->getMessage();
        }

        return [
            'message' => 'Les données envoyées sont invalides',
            'erreurs' => $erreursFormatees,
        ];
    }
}
```

---

## 5. Les codes HTTP

### Codes à connaître absolument

| Code | Nom | Quand l'utiliser |
|------|-----|-----------------|
| `200` | OK | Requête réussie (GET, PATCH, PUT) |
| `201` | Created | Ressource créée avec succès (POST) |
| `204` | No Content | Succès sans contenu à renvoyer (DELETE) |
| `400` | Bad Request | Requête mal formée (JSON invalide) |
| `401` | Unauthorized | Non authentifié (token manquant ou expiré) |
| `403` | Forbidden | Authentifié mais pas autorisé |
| `404` | Not Found | Ressource introuvable |
| `422` | Unprocessable Entity | Données valides en format mais invalides en contenu |
| `500` | Internal Server Error | Erreur interne du serveur |

### Utilisation dans Symfony

```php
use Symfony\Component\HttpFoundation\Response;

// Constantes Symfony pour les codes HTTP
Response::HTTP_OK                    // 200
Response::HTTP_CREATED               // 201
Response::HTTP_NO_CONTENT            // 204
Response::HTTP_BAD_REQUEST           // 400
Response::HTTP_UNAUTHORIZED          // 401
Response::HTTP_FORBIDDEN             // 403
Response::HTTP_NOT_FOUND             // 404
Response::HTTP_UNPROCESSABLE_ENTITY  // 422
Response::HTTP_INTERNAL_SERVER_ERROR // 500
```

---

## 6. La sérialisation JSON

### Qu'est-ce que la sérialisation ?

La **sérialisation** convertit un objet PHP en JSON pour l'envoyer dans la réponse API.
La **désérialisation** convertit le JSON reçu en objet PHP.

### Configuration du Serializer

```yaml
# config/packages/serializer.yaml
framework:
    serializer:
        enabled: true
        enable_attributes: true  # Active les attributs de sérialisation
```

### Groupes de sérialisation dans l'entité

```php
<?php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Serializer\Attribute\Groups;

#[ORM\Entity]
class Ticket
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    #[Groups(['ticket:lire', 'ticket:liste'])]
    private ?int $identifiant = null;

    #[ORM\Column(length: 255)]
    #[Groups(['ticket:lire', 'ticket:liste', 'ticket:ecrire'])]
    private string $titre = '';

    #[ORM\Column(length: 50)]
    #[Groups(['ticket:lire', 'ticket:liste', 'ticket:ecrire'])]
    private string $statut = 'ouvert';

    #[ORM\Column(type: 'text', nullable: true)]
    #[Groups(['ticket:lire'])]  // Description seulement en vue détaillée
    private ?string $description = null;

    #[ORM\Column(type: 'datetime')]
    #[Groups(['ticket:lire', 'ticket:liste'])]
    private \DateTimeInterface $dateCreation;
}
```

### Utilisation des groupes dans le contrôleur

```php
// Sérialise avec le groupe "ticket:liste" (moins de champs)
return $this->json(
    $tickets,
    Response::HTTP_OK,
    [],
    ['groups' => ['ticket:liste']]
);

// Sérialise avec le groupe "ticket:lire" (tous les champs)
return $this->json(
    $ticket,
    Response::HTTP_OK,
    [],
    ['groups' => ['ticket:lire']]
);
```

---

## 7. Les DTO pour l'API

### DTO d'entrée pour la création

```php
<?php

namespace App\DTO;

use OpenApi\Attributes as OA;
use Symfony\Component\Validator\Constraints as Assert;

#[OA\Schema(description: 'Données pour créer un ticket')]
class CreerTicketDTO
{
    #[OA\Property(description: 'Titre du ticket', example: 'Problème de connexion')]
    #[Assert\NotBlank(message: 'Le titre est obligatoire')]
    #[Assert\Length(min: 3, max: 255, minMessage: 'Minimum 3 caractères')]
    public string $titre = '';

    #[OA\Property(description: 'Statut initial', example: 'ouvert', enum: ['ouvert', 'en_cours', 'ferme'])]
    #[Assert\NotBlank(message: 'Le statut est obligatoire')]
    #[Assert\Choice(choices: ['ouvert', 'en_cours', 'ferme'], message: 'Statut invalide')]
    public string $statut = 'ouvert';

    #[OA\Property(description: 'Description détaillée (optionnelle)', example: 'Je ne peux plus me connecter depuis ce matin')]
    public ?string $description = null;
}
```

### DTO d'entrée pour la modification (PATCH)

```php
<?php

namespace App\DTO;

use Symfony\Component\Validator\Constraints as Assert;

class ModifierTicketDTO
{
    // Tous les champs sont optionnels pour PATCH
    #[Assert\Length(min: 3, max: 255)]
    public ?string $titre = null;

    #[Assert\Choice(choices: ['ouvert', 'en_cours', 'ferme'])]
    public ?string $statut = null;

    public ?string $description = null;
}
```

### DTO de sortie (réponse)

```php
<?php

namespace App\DTO;

use App\Entity\Ticket;
use OpenApi\Attributes as OA;

#[OA\Schema(description: 'Données d\'un ticket en réponse')]
class TicketReponseDTO
{
    #[OA\Property(example: 1)]
    public int $identifiant;

    #[OA\Property(example: 'Problème de connexion')]
    public string $titre;

    #[OA\Property(example: 'ouvert', enum: ['ouvert', 'en_cours', 'ferme'])]
    public string $statut;

    #[OA\Property(example: 'Je ne peux plus me connecter depuis ce matin', nullable: true)]
    public ?string $description;

    #[OA\Property(example: '2024-01-15 10:30:00')]
    public string $dateCreation;

    #[OA\Property(example: '2024-01-15 14:00:00', nullable: true)]
    public ?string $dateMiseAJour;

    public static function depuisEntite(Ticket $ticket): self
    {
        $dto = new self();
        $dto->identifiant   = $ticket->getIdentifiant();
        $dto->titre         = $ticket->getTitre();
        $dto->statut        = $ticket->getStatut();
        $dto->description   = $ticket->getDescription();
        $dto->dateCreation  = $ticket->getDateCreation()->format('Y-m-d H:i:s');
        $dto->dateMiseAJour = $ticket->getDateMiseAJour()?->format('Y-m-d H:i:s');
        return $dto;
    }
}
```

---

## 8. La validation des données

### Contraintes de validation disponibles

```php
use Symfony\Component\Validator\Constraints as Assert;

class CreerTicketDTO
{
    // Champ obligatoire
    #[Assert\NotBlank(message: 'Ce champ est obligatoire')]

    // Longueur min/max
    #[Assert\Length(min: 3, max: 255)]

    // Valeur parmi une liste
    #[Assert\Choice(choices: ['ouvert', 'ferme'])]

    // Email valide
    #[Assert\Email(message: 'Email invalide')]

    // Nombre entre min et max
    #[Assert\Range(min: 1, max: 100)]

    // URL valide
    #[Assert\Url()]

    // Regex
    #[Assert\Regex(pattern: '/^\d{5}$/', message: 'Code postal invalide')]

    // Date dans le futur
    #[Assert\GreaterThan('today')]

    public string $titre = '';
}
```

### Validation dans le contrôleur

```php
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

// Réponse d'erreur exemple :
// {
//   "message": "Données invalides",
//   "erreurs": {
//     "titre": ["Le titre est obligatoire", "Minimum 3 caractères"],
//     "statut": ["Statut invalide"]
//   }
// }
```

---

## 9. La pagination

### Pourquoi paginer ?

Sans pagination, une API qui retourne 10 000 tickets chargerait tout en mémoire et serait inutilisable. La pagination découpe les résultats en pages.

### Pagination dans le Repository

```php
<?php

namespace App\Repository;

use App\Entity\Ticket;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\ORM\Tools\Pagination\Paginator;
use Doctrine\Persistence\ManagerRegistry;

class TicketRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registre)
    {
        parent::__construct($registre, Ticket::class);
    }

    /**
     * Retourne les tickets paginés avec filtres optionnels
     *
     * @return array{tickets: Ticket[], total: int}
     */
    public function trouverPagines(int $page, int $parPage, ?string $statut = null): array
    {
        $constructeur = $this->createQueryBuilder('t')
            ->orderBy('t.dateCreation', 'DESC');

        // Filtre optionnel par statut
        if ($statut !== null) {
            $constructeur
                ->andWhere('t.statut = :statut')
                ->setParameter('statut', $statut);
        }

        // Calcule l'offset : page 1 = offset 0, page 2 = offset 10...
        $constructeur
            ->setFirstResult(($page - 1) * $parPage)
            ->setMaxResults($parPage);

        $paginateur = new Paginator($constructeur);
        $total      = count($paginateur); // Compte total SANS la limite

        return [
            'tickets' => iterator_to_array($paginateur),
            'total'   => $total,
        ];
    }
}
```

### Service avec pagination

```php
<?php

namespace App\Service;

use App\Entity\Ticket;
use App\Repository\TicketRepository;

class TicketService
{
    public function __construct(
        private readonly TicketRepository $depotTicket
    ) {}

    /**
     * @return array{tickets: Ticket[], total: int}
     */
    public function listerPagines(int $page, int $parPage, ?string $statut = null): array
    {
        return $this->depotTicket->trouverPagines($page, $parPage, $statut);
    }
}
```

### Format de réponse paginée

```json
{
  "donnees": [
    {
      "identifiant": 1,
      "titre": "Problème de connexion",
      "statut": "ouvert",
      "dateCreation": "2024-01-15 10:30:00"
    },
    {
      "identifiant": 2,
      "titre": "Page lente",
      "statut": "en_cours",
      "dateCreation": "2024-01-14 09:00:00"
    }
  ],
  "pagination": {
    "page_actuelle": 1,
    "par_page": 10,
    "total": 47,
    "total_pages": 5
  }
}
```

### Requêtes avec pagination

```bash
# Page 1, 10 résultats par page
GET /api/v1/tickets?page=1&par_page=10

# Page 2
GET /api/v1/tickets?page=2&par_page=10

# Filtrer par statut avec pagination
GET /api/v1/tickets?page=1&par_page=5&statut=ouvert
```

---

## 10. Le versioning d'API

### Pourquoi versionner ?

Le versioning permet de faire évoluer l'API sans casser les clients existants.

**Exemple :** En v1, le champ s'appelle `titre`. En v2, il s'appelle `libelle`. Les anciens clients utilisent encore v1, les nouveaux utilisent v2.

### Structure des dossiers versionnés

```
src/
└── Controller/
    └── Api/
        ├── V1/
        │   └── TicketController.php   # Version stable
        └── V2/
            └── TicketController.php   # Nouvelle version avec changements
```

### Contrôleur V1

```php
<?php

namespace App\Controller\Api\V1;

use Symfony\Component\Routing\Attribute\Route;

#[Route('/api/v1', name: 'api_v1_')]
class TicketController extends AbstractController
{
    // Endpoints v1 : titre, statut, description
    #[Route('/tickets', name: 'ticket_liste', methods: ['GET'])]
    public function liste(): JsonResponse
    {
        // Réponse v1
        return $this->json([
            'donnees' => [
                ['identifiant' => 1, 'titre' => 'Bug critique', 'statut' => 'ouvert']
            ]
        ]);
    }
}
```

### Contrôleur V2 (breaking change)

```php
<?php

namespace App\Controller\Api\V2;

use Symfony\Component\Routing\Attribute\Route;

#[Route('/api/v2', name: 'api_v2_')]
class TicketController extends AbstractController
{
    // Endpoints v2 : libelle remplace titre, priorite ajouté
    #[Route('/tickets', name: 'ticket_liste', methods: ['GET'])]
    public function liste(): JsonResponse
    {
        // Réponse v2 avec nouveau format
        return $this->json([
            'donnees' => [
                [
                    'identifiant' => 1,
                    'libelle'     => 'Bug critique',  // Renommé
                    'statut'      => 'ouvert',
                    'priorite'    => 'haute',          // Nouveau champ
                ]
            ],
            'version' => 'v2'
        ]);
    }
}
```

### Bonnes pratiques de versioning

```
/api/v1/tickets     - Version stable, maintenue pour les anciens clients
/api/v2/tickets     - Nouvelle version avec breaking changes
/api/v1/tickets     - Reste fonctionnelle pendant une période de transition
```

**Règles :**
- Ne jamais supprimer v1 sans prévenir les clients (minimum 6 mois)
- Documenter les différences entre versions
- Toujours indiquer la version dans les en-têtes de réponse

---

## 11. La documentation Swagger OpenAPI

### Qu'est-ce que Swagger / OpenAPI ?

**OpenAPI** est un standard pour décrire les API REST.
**Swagger UI** est une interface graphique interactive qui permet de visualiser et tester l'API directement dans le navigateur.

### Installation NelmioApiDocBundle

```bash
composer require nelmio/api-doc-bundle
```

### Configuration

```yaml
# config/packages/nelmio_api_doc.yaml
nelmio_api_doc:
    documentation:
        info:
            title: SkillHub Tickets API
            description: API REST pour la gestion des tickets de support
            version: 1.0.0
        servers:
            - url: http://localhost:8000
              description: Serveur de développement
        components:
            securitySchemes:
                bearerAuth:
                    type: http
                    scheme: bearer
                    bearerFormat: JWT
    areas:
        path_patterns:
            - ^/api  # Documente uniquement les routes commençant par /api
```

### Route Swagger UI

```yaml
# config/routes/nelmio_api_doc.yaml
app.swagger_ui:
    path: /api/doc
    methods: GET
    defaults: { _controller: nelmio_api_doc.controller.swagger_ui }
```

```bash
# Accéder à la documentation
# http://localhost:8000/api/doc
```

### Documenter les endpoints avec des attributs

```php
<?php

use OpenApi\Attributes as OA;
use Nelmio\ApiDocBundle\Attribute\Model;
use App\DTO\CreerTicketDTO;
use App\DTO\TicketReponseDTO;

// Groupe de l'endpoint dans Swagger
#[OA\Tag(name: 'Tickets', description: 'Gestion des tickets de support')]

// Documentation d'un endpoint GET liste
#[OA\Get(
    path: '/api/v1/tickets',
    operationId: 'listeTickets',
    summary: 'Récupère la liste paginée des tickets',
    description: 'Retourne tous les tickets avec pagination et filtres optionnels',
    security: [['bearerAuth' => []]],
    parameters: [
        new OA\Parameter(
            name: 'page',
            in: 'query',
            description: 'Numéro de page',
            required: false,
            schema: new OA\Schema(type: 'integer', default: 1, minimum: 1)
        ),
        new OA\Parameter(
            name: 'par_page',
            in: 'query',
            description: 'Nombre de résultats par page',
            required: false,
            schema: new OA\Schema(type: 'integer', default: 10, minimum: 1, maximum: 50)
        ),
        new OA\Parameter(
            name: 'statut',
            in: 'query',
            description: 'Filtrer par statut',
            required: false,
            schema: new OA\Schema(type: 'string', enum: ['ouvert', 'en_cours', 'ferme'])
        ),
    ],
    responses: [
        new OA\Response(
            response: 200,
            description: 'Liste des tickets paginée',
            content: new OA\JsonContent(
                properties: [
                    new OA\Property(property: 'donnees', type: 'array', items: new OA\Items(ref: new Model(type: TicketReponseDTO::class))),
                    new OA\Property(property: 'pagination', type: 'object'),
                ]
            )
        ),
        new OA\Response(response: 401, description: 'Non authentifié'),
    ]
)]
public function liste(Request $requete): JsonResponse
{
    // ...
}

// Documentation d'un endpoint POST création
#[OA\Post(
    path: '/api/v1/tickets',
    operationId: 'creerTicket',
    summary: 'Crée un nouveau ticket',
    security: [['bearerAuth' => []]],
    requestBody: new OA\RequestBody(
        required: true,
        content: new OA\JsonContent(ref: new Model(type: CreerTicketDTO::class))
    ),
    responses: [
        new OA\Response(
            response: 201,
            description: 'Ticket créé',
            content: new OA\JsonContent(ref: new Model(type: TicketReponseDTO::class))
        ),
        new OA\Response(
            response: 422,
            description: 'Données invalides',
            content: new OA\JsonContent(
                properties: [
                    new OA\Property(property: 'message', type: 'string', example: 'Données invalides'),
                    new OA\Property(property: 'erreurs', type: 'object'),
                ]
            )
        ),
    ]
)]
public function creer(Request $requete): JsonResponse
{
    // ...
}
```

### Générer le fichier OpenAPI JSON/YAML

```bash
# Générer la documentation en JSON
php bin/console nelmio:apidoc:dump --format=json > public/api-doc.json

# Générer en YAML
php bin/console nelmio:apidoc:dump --format=yaml > public/api-doc.yaml
```

---

## 12. La sécurité API avec JWT

### Qu'est-ce que JWT ?

**JWT** (JSON Web Token) est un token (jeton) signé qui contient des informations sur l'utilisateur. Contrairement aux sessions, il est **sans état** (stateless) : le serveur n'a pas besoin de stocker les sessions.

```
Structure d'un JWT :
eyJhbGciOiJSUzI1NiJ9    <- Header (algorithme)
.eyJ1c2VyIjoiam9obi4uLiJ9  <- Payload (données)
.RSASHA256signature         <- Signature (vérification)
```

### Installation et configuration

```bash
# Installer le bundle JWT
composer require lexik/jwt-authentication-bundle

# Générer les clés RSA
php bin/console lexik:jwt:generate-keypair
```

```yaml
# config/packages/lexik_jwt_authentication.yaml
lexik_jwt_authentication:
    secret_key: '%env(resolve:JWT_SECRET_KEY)%'
    public_key: '%env(resolve:JWT_PUBLIC_KEY)%'
    pass_phrase: '%env(JWT_PASSPHRASE)%'
    token_ttl: 3600  # 1 heure
```

```yaml
# config/packages/security.yaml
security:
    firewalls:
        connexion:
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
            stateless: true  # Pas de session - utilise JWT
            jwt: ~

    access_control:
        - { path: ^/api/connexion, roles: PUBLIC_ACCESS }
        - { path: ^/api/doc, roles: PUBLIC_ACCESS }
        - { path: ^/api, roles: IS_AUTHENTICATED_FULLY }
```

### Flux d'authentification JWT

```
1. Client envoie ses identifiants :
   POST /api/connexion
   { "email": "user@example.com", "motDePasse": "secret" }

2. Serveur vérifie et répond avec le token :
   { "token": "eyJhbGc..." }

3. Client stocke le token et l'envoie à chaque requête :
   GET /api/v1/tickets
   Authorization: Bearer eyJhbGc...

4. Serveur vérifie la signature du token et traite la requête
```

### Tester avec curl

```bash
# Obtenir un token
curl -X POST http://localhost:8000/api/connexion \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","motDePasse":"secret"}'

# Utiliser le token
curl -X GET http://localhost:8000/api/v1/tickets \
  -H "Authorization: Bearer eyJhbGc..."
```

---

## 13. Gestion des erreurs

### EventSubscriber pour les erreurs globales

```php
<?php

namespace App\EventSubscriber;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\Event\ExceptionEvent;
use Symfony\Component\HttpKernel\Exception\HttpExceptionInterface;
use Symfony\Component\HttpKernel\KernelEvents;

class GestionnaireErreurApiSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::EXCEPTION => 'surException',
        ];
    }

    public function surException(ExceptionEvent $evenement): void
    {
        $requete = $evenement->getRequest();

        // N'intercepte que les requêtes API
        if (!str_starts_with($requete->getPathInfo(), '/api')) {
            return;
        }

        $exception = $evenement->getThrowable();

        if ($exception instanceof HttpExceptionInterface) {
            $codeHttp = $exception->getStatusCode();
        } else {
            $codeHttp = Response::HTTP_INTERNAL_SERVER_ERROR;
        }

        $reponse = new JsonResponse([
            'code'    => $codeHttp,
            'message' => $exception->getMessage(),
        ], $codeHttp);

        $evenement->setResponse($reponse);
    }
}
```

### Réponses d'erreur standardisées

```json
// 404 - Not Found
{
  "code": 404,
  "message": "Ticket non trouvé"
}

// 422 - Unprocessable Entity
{
  "message": "Les données envoyées sont invalides",
  "erreurs": {
    "titre": ["Le titre est obligatoire"],
    "statut": ["Statut invalide. Valeurs acceptées : ouvert, en_cours, ferme"]
  }
}

// 401 - Unauthorized
{
  "code": 401,
  "message": "Token JWT manquant ou invalide"
}

// 500 - Internal Server Error
{
  "code": 500,
  "message": "Une erreur interne s'est produite"
}
```

---

## 14. Les tests de l'API

### Test fonctionnel d'un endpoint API

```php
<?php

namespace App\Tests\Api;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class TicketApiTest extends WebTestCase
{
    public function testListeTicketsJson(): void
    {
        $client = static::createClient();

        $client->request(
            'GET',
            '/api/v1/tickets',
            [],
            [],
            ['HTTP_ACCEPT' => 'application/json']
        );

        // Vérifie le code HTTP
        $this->assertResponseIsSuccessful();

        // Vérifie que la réponse est du JSON
        $this->assertResponseHeaderSame('content-type', 'application/json');

        // Décode le JSON
        $contenu = json_decode($client->getResponse()->getContent(), true);

        // Vérifie la structure de la réponse paginée
        $this->assertArrayHasKey('donnees', $contenu);
        $this->assertArrayHasKey('pagination', $contenu);
        $this->assertArrayHasKey('total', $contenu['pagination']);
        $this->assertArrayHasKey('page_actuelle', $contenu['pagination']);
    }

    public function testCreerTicket(): void
    {
        $client = static::createClient();

        $client->request(
            'POST',
            '/api/v1/tickets',
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode([
                'titre'  => 'Ticket de test API',
                'statut' => 'ouvert',
            ])
        );

        $this->assertResponseStatusCodeSame(201);

        $contenu = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('identifiant', $contenu);
        $this->assertEquals('Ticket de test API', $contenu['titre']);
    }

    public function testCreerTicketSansTitre(): void
    {
        $client = static::createClient();

        $client->request(
            'POST',
            '/api/v1/tickets',
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode(['statut' => 'ouvert']) // Titre manquant
        );

        $this->assertResponseStatusCodeSame(422);

        $contenu = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('erreurs', $contenu);
        $this->assertArrayHasKey('titre', $contenu['erreurs']);
    }

    public function testVoirTicketInexistant(): void
    {
        $client = static::createClient();
        $client->request('GET', '/api/v1/tickets/99999');

        $this->assertResponseStatusCodeSame(404);
    }

    public function testSupprimerTicket(): void
    {
        $client = static::createClient();

        // D'abord créer un ticket
        $client->request(
            'POST',
            '/api/v1/tickets',
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode(['titre' => 'À supprimer', 'statut' => 'ouvert'])
        );
        $ticket = json_decode($client->getResponse()->getContent(), true);

        // Puis le supprimer
        $client->request('DELETE', '/api/v1/tickets/' . $ticket['identifiant']);

        $this->assertResponseStatusCodeSame(204);

        // Vérifier qu'il n'existe plus
        $client->request('GET', '/api/v1/tickets/' . $ticket['identifiant']);
        $this->assertResponseStatusCodeSame(404);
    }
}
```

---

## 15. Tableau récapitulatif des endpoints

### Endpoints v1

| Méthode | URL | Description | Corps | Code succès |
|---------|-----|-------------|-------|-------------|
| `GET` | `/api/v1/tickets` | Liste paginée | - | 200 |
| `GET` | `/api/v1/tickets?page=2` | Page 2 | - | 200 |
| `GET` | `/api/v1/tickets?statut=ouvert` | Filtrés | - | 200 |
| `GET` | `/api/v1/tickets/{id}` | Détail d'un ticket | - | 200 |
| `POST` | `/api/v1/tickets` | Créer un ticket | `{titre, statut}` | 201 |
| `PATCH` | `/api/v1/tickets/{id}` | Modifier partiellement | `{titre?}` | 200 |
| `DELETE` | `/api/v1/tickets/{id}` | Supprimer | - | 204 |
| `POST` | `/api/connexion` | Obtenir un JWT | `{email, motDePasse}` | 200 |

### Commandes utiles pour l'API

```bash
# Vérifier toutes les routes API
php bin/console debug:router | grep api

# Tester un endpoint en ligne de commande
curl -X GET http://localhost:8000/api/v1/tickets \
  -H "Accept: application/json"

# Créer un ticket avec curl
curl -X POST http://localhost:8000/api/v1/tickets \
  -H "Content-Type: application/json" \
  -d '{"titre":"Mon ticket","statut":"ouvert"}'

# Accéder à la documentation Swagger
# http://localhost:8000/api/doc

# Vider le cache après modification de la config
php bin/console cache:clear
```
