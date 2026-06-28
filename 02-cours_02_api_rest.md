# 🌐 Cours 02 – API REST avec Symfony 7.4 LTS
## Projet fil rouge : SkillHub Tickets — Étape 2

> **Objectif** : Transformer l'application Symfony back-end en une API REST professionnelle,
> documentée avec Swagger/OpenAPI et consommable par n'importe quel client (mobile, front-end JS, etc.)
> Compatible **Symfony 7.4 LTS** (PHP 8.2+).

---

## 📋 Table des matières

1. [Qu'est-ce qu'une API REST ?](#1-quest-ce-quune-api-rest)
2. [Codes de réponse HTTP](#2-codes-de-réponse-http)
3. [Installer les dépendances API](#3-installer-les-dépendances-api)
4. [Architecture d'une API Symfony](#4-architecture-dune-api-symfony)
5. [Versioning de l'API (v1, v2...)](#5-versioning-de-lapi)
6. [Le contrôleur API — ApiController](#6-le-contrôleur-api)
7. [Sérialisation et format JSON](#7-sérialisation-et-format-json)
8. [Les DTO pour l'API](#8-les-dto-pour-lapi)
9. [Gestion des erreurs et exceptions](#9-gestion-des-erreurs-et-exceptions)
10. [Documentation Swagger / OpenAPI](#10-documentation-swagger--openapi)
11. [Tester l'API](#11-tester-lapi)
12. [Sécuriser l'API (JWT)](#12-sécuriser-lapi-jwt)
13. [Tableau complet des endpoints](#13-tableau-complet-des-endpoints)

---

## 1. Qu'est-ce qu'une API REST ?

### Définition

**API** = Application Programming Interface → Interface qui permet à deux programmes de communiquer.

**REST** = Representational State Transfer → Un style d'architecture pour les API web qui utilise le protocole HTTP.

**RESTful** = Une API qui respecte les principes REST.

### Les 6 principes REST

| Principe | Description |
|----------|-------------|
| **Client-Serveur** | Le client et le serveur sont séparés. L'un n'a pas à connaître les détails de l'autre. |
| **Sans état (Stateless)** | Chaque requête est indépendante. Le serveur ne garde pas de "mémoire" entre les requêtes. |
| **Mise en cache (Cacheable)** | Les réponses peuvent être mises en cache pour améliorer les performances. |
| **Interface uniforme** | Des conventions claires : verbes HTTP, URL de ressources, JSON. |
| **Système en couches** | Le client ne sait pas s'il parle directement au serveur ou à un intermédiaire (load balancer, cache). |
| **Code à la demande (optionnel)** | Le serveur peut envoyer du code exécutable au client. |

### Ressource vs Action

En REST, on pense en termes de **ressources** (noms) et non d'actions (verbes).

```
❌ Mauvais style (RPC) :
GET  /creerTicket?titre=Bug
GET  /obtenirTousLesTickets
POST /supprimerTicket/5

✅ Style REST :
POST   /api/v1/tickets          → Créer un ticket
GET    /api/v1/tickets          → Lister les tickets
GET    /api/v1/tickets/5        → Voir le ticket #5
PUT    /api/v1/tickets/5        → Remplacer le ticket #5 (toutes les données)
PATCH  /api/v1/tickets/5        → Modifier partiellement le ticket #5
DELETE /api/v1/tickets/5        → Supprimer le ticket #5
```

### Verbes HTTP et leur sens

| Verbe HTTP | Signification | Idempotent ? | Effet de bord |
|------------|---------------|:------------:|:-------------:|
| **GET** | Lire des données | ✅ Oui | Aucun |
| **POST** | Créer une ressource | ❌ Non | Crée |
| **PUT** | Remplacer une ressource | ✅ Oui | Remplace tout |
| **PATCH** | Modifier partiellement | ⚠️ Parfois | Modifie |
| **DELETE** | Supprimer une ressource | ✅ Oui | Supprime |

> **Idempotent** = Appeler la même requête plusieurs fois donne le même résultat. Exemple : DELETE /tickets/5 appelé 10 fois supprime le ticket une fois, les 9 autres fois renvoient 404.

---

## 2. Codes de réponse HTTP

### Les codes HTTP essentiels pour une API

```
Famille 2xx → Succès
─────────────────────────────────────────────────────────────────────────────
200 OK              → Requête réussie (GET, PUT, PATCH réussis)
201 Created         → Ressource créée avec succès (POST réussi)
204 No Content      → Succès sans corps de réponse (DELETE réussi)

Famille 3xx → Redirections (rarement utilisées en API pure)
─────────────────────────────────────────────────────────────────────────────
301 Moved Permanently → URL de la ressource changée définitivement

Famille 4xx → Erreurs côté client (c'est le client qui a mal demandé)
─────────────────────────────────────────────────────────────────────────────
400 Bad Request     → Requête mal formée (JSON invalide, champ manquant)
401 Unauthorized    → Non authentifié (pas de token, token expiré)
403 Forbidden       → Authentifié mais pas les droits suffisants
404 Not Found       → Ressource introuvable (ticket #999 n'existe pas)
405 Method Not Allowed → Verbe HTTP non supporté sur cette route
409 Conflict        → Conflit (email déjà utilisé lors d'une création)
422 Unprocessable Entity → Données valides syntaxiquement mais invalides métier

Famille 5xx → Erreurs côté serveur (c'est le serveur qui a planté)
─────────────────────────────────────────────────────────────────────────────
500 Internal Server Error → Erreur inattendue dans le code
503 Service Unavailable   → Serveur temporairement indisponible
```

### Exemple de mapping pour SkillHub Tickets

```
GET    /api/v1/tickets         → 200 OK (avec liste) ou 200 OK (liste vide [])
POST   /api/v1/tickets         → 201 Created (avec le ticket créé)
GET    /api/v1/tickets/5       → 200 OK (avec le ticket) ou 404 Not Found
PUT    /api/v1/tickets/5       → 200 OK (avec le ticket modifié) ou 404
PATCH  /api/v1/tickets/5       → 200 OK ou 404
DELETE /api/v1/tickets/5       → 204 No Content ou 404

Erreurs de validation :
POST   /api/v1/tickets (titre manquant) → 422 Unprocessable Entity
GET    /api/v1/tickets/abc     → 400 Bad Request (id non numérique)
```

---

## 3. Installer les dépendances API

```bash
# Sérialiseur Symfony : convertit les objets PHP en JSON (et inversement)
composer require symfony/serializer-pack

# Annotations/Attributs pour le sérialiseur
composer require symfony/property-access

# NelmioApiDoc : génère la documentation Swagger/OpenAPI
composer require nelmio/api-doc-bundle

# Bundle pour les CORS (accès depuis un front-end sur un autre domaine)
composer require nelmio/cors-bundle

# Validateur (probablement déjà installé avec --webapp)
composer require symfony/validator

# JWT pour l'authentification API (optionnel mais recommandé)
composer require lexik/jwt-authentication-bundle
```

---

## 4. Architecture d'une API Symfony

### Structure des dossiers pour l'API

```
src/
├── Controller/
│   ├── TicketControleur.php          ← CRUD web classique (HTML/Twig)
│   └── Api/
│       └── v1/
│           └── TicketApiControleur.php  ← API REST (JSON)
│
├── DTO/
│   ├── Request/                       ← Ce que le client envoie
│   │   ├── CreerTicketRequete.php
│   │   └── ModifierTicketRequete.php
│   └── Response/                      ← Ce que le serveur renvoie
│       └── TicketReponse.php
│
├── Service/
│   └── GestionnaireTicket.php
│
└── Exception/
    ├── TicketIntrouvableException.php
    └── DonneesInvalidesException.php
```

### Principe de base

```
Client (mobile, JS, etc.)
    ↓ Requête HTTP (JSON)
Routeur Symfony
    ↓
TicketApiControleur
    ↓ deserialize JSON → DTO Requête
Service / Repository
    ↓ Entité
    ↓ serialize Entité → DTO Réponse
    ↓ serialize DTO → JSON
Réponse HTTP (JSON)
    ↑
Client
```

---

## 5. Versioning de l'API

### Pourquoi versionner ?

Versionner une API permet de faire évoluer l'API sans casser les clients existants.

**Exemple** : Tu ajoutes un champ `priorite` dans les tickets. Si les vieux clients mobiles ne savent pas gérer ce champ, ils cassent. Avec le versioning, `/api/v1/tickets` reste inchangé, et `/api/v2/tickets` inclut `priorite`.

### Stratégies de versioning

```
1. Dans l'URL (le plus courant et le plus lisible) ← ON UTILISE CELLE-CI
   GET /api/v1/tickets
   GET /api/v2/tickets

2. Dans un en-tête HTTP personnalisé
   GET /api/tickets
   Header: API-Version: 1

3. Dans les paramètres de requête
   GET /api/tickets?version=1

4. Dans le Content-Type (Accept header)
   Accept: application/vnd.skillhub.v1+json
```

### Implémentation dans Symfony

```php
// Chaque version a son propre namespace et dossier
// src/Controller/Api/v1/TicketApiControleur.php
namespace App\Controller\Api\v1;

// src/Controller/Api/v2/TicketApiControleur.php
namespace App\Controller\Api\v2;
```

```yaml
# config/routes/api.yaml
# Préfixe global pour toutes les routes API
api_v1:
    resource: '../../src/Controller/Api/v1/'
    type: attribute
    prefix: /api/v1
    name_prefix: api_v1_

api_v2:
    resource: '../../src/Controller/Api/v2/'
    type: attribute
    prefix: /api/v2
    name_prefix: api_v2_
```

---

## 6. Le contrôleur API

### AbstractController vs réponses JSON

```php
<?php

declare(strict_types=1);

namespace App\Controller\Api\v1;

use App\DTO\Request\CreerTicketRequete;
use App\DTO\Request\ModifierTicketRequete;
use App\DTO\Response\TicketReponse;
use App\Entity\Ticket;
use App\Service\GestionnaireTicket;
use Nelmio\ApiDocBundle\Attribute\Model;
use OpenApi\Attributes as OA;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Serializer\SerializerInterface;
use Symfony\Component\Validator\Validator\ValidatorInterface;

/**
 * TicketApiControleur — API REST pour la ressource Ticket.
 *
 * Retourne toujours du JSON.
 * Pas de Twig, pas de formulaires HTML ici.
 */
#[Route('/api/v1/tickets', name: 'api_v1_ticket_')]
#[OA\Tag(name: 'Tickets')]  // groupe Swagger
class TicketApiControleur extends AbstractController
{
    public function __construct(
        private readonly GestionnaireTicket $gestionnaireTicket,
        private readonly SerializerInterface $serialiseur,
        private readonly ValidatorInterface $validateur
    ) {}

    // ────────────────────────────────────────────────────────────────────────
    // GET /api/v1/tickets
    // Récupérer la liste de tous les tickets
    // ────────────────────────────────────────────────────────────────────────
    #[Route('', name: 'liste', methods: ['GET'])]
    #[OA\Get(
        path: '/api/v1/tickets',
        summary: 'Récupère la liste de tous les tickets',
        responses: [
            new OA\Response(
                response: 200,
                description: 'Liste des tickets',
                content: new OA\JsonContent(
                    type: 'array',
                    items: new OA\Items(ref: new Model(type: TicketReponse::class))
                )
            )
        ]
    )]
    public function liste(): JsonResponse
    {
        $tickets = $this->gestionnaireTicket->obtenirTous();

        // Transformer les entités en DTO de réponse
        $reponses = array_map(
            fn(Ticket $ticket) => TicketReponse::depuisEntite($ticket),
            $tickets
        );

        return $this->json($reponses, Response::HTTP_OK);
    }

    // ────────────────────────────────────────────────────────────────────────
    // GET /api/v1/tickets/{id}
    // Récupérer un ticket par son identifiant
    // ────────────────────────────────────────────────────────────────────────
    #[Route('/{id}', name: 'voir', methods: ['GET'], requirements: ['id' => '\d+'])]
    #[OA\Get(
        path: '/api/v1/tickets/{id}',
        summary: 'Récupère un ticket par son identifiant',
        parameters: [
            new OA\Parameter(name: 'id', in: 'path', required: true, schema: new OA\Schema(type: 'integer'))
        ],
        responses: [
            new OA\Response(response: 200, description: 'Ticket trouvé', content: new OA\JsonContent(ref: new Model(type: TicketReponse::class))),
            new OA\Response(response: 404, description: 'Ticket non trouvé'),
        ]
    )]
    public function voir(int $id): JsonResponse
    {
        $ticket = $this->gestionnaireTicket->trouverParId($id);

        if ($ticket === null) {
            return $this->json(
                ['erreur' => "Le ticket #{$id} n'existe pas."],
                Response::HTTP_NOT_FOUND
            );
        }

        return $this->json(
            TicketReponse::depuisEntite($ticket),
            Response::HTTP_OK
        );
    }

    // ────────────────────────────────────────────────────────────────────────
    // POST /api/v1/tickets
    // Créer un nouveau ticket
    // ────────────────────────────────────────────────────────────────────────
    #[Route('', name: 'creer', methods: ['POST'])]
    #[OA\Post(
        path: '/api/v1/tickets',
        summary: 'Crée un nouveau ticket',
        requestBody: new OA\RequestBody(
            required: true,
            content: new OA\JsonContent(ref: new Model(type: CreerTicketRequete::class))
        ),
        responses: [
            new OA\Response(response: 201, description: 'Ticket créé', content: new OA\JsonContent(ref: new Model(type: TicketReponse::class))),
            new OA\Response(response: 422, description: 'Données invalides'),
        ]
    )]
    public function creer(Request $requete): JsonResponse
    {
        // 1. Désérialiser le JSON reçu en DTO
        $dto = $this->deserialiserOuEchouer($requete, CreerTicketRequete::class);
        if ($dto instanceof JsonResponse) {
            return $dto; // Retourne l'erreur si le JSON est invalide
        }

        // 2. Valider les données du DTO
        $violations = $this->validateur->validate($dto);
        if (count($violations) > 0) {
            return $this->json(
                $this->formaterViolations($violations),
                Response::HTTP_UNPROCESSABLE_ENTITY
            );
        }

        // 3. Créer le ticket via le service
        $ticket = $this->gestionnaireTicket->creerDepuisRequete($dto);

        // 4. Retourner 201 Created avec le ticket créé
        return $this->json(
            TicketReponse::depuisEntite($ticket),
            Response::HTTP_CREATED,
            ['Location' => $this->generateUrl('api_v1_ticket_voir', ['id' => $ticket->getIdentifiant()])]
        );
    }

    // ────────────────────────────────────────────────────────────────────────
    // PUT /api/v1/tickets/{id}
    // Remplacer entièrement un ticket (toutes les données doivent être fournies)
    // ────────────────────────────────────────────────────────────────────────
    #[Route('/{id}', name: 'remplacer', methods: ['PUT'], requirements: ['id' => '\d+'])]
    public function remplacer(int $id, Request $requete): JsonResponse
    {
        $ticket = $this->gestionnaireTicket->trouverParId($id);
        if ($ticket === null) {
            return $this->json(['erreur' => "Ticket #{$id} introuvable."], Response::HTTP_NOT_FOUND);
        }

        $dto = $this->deserialiserOuEchouer($requete, ModifierTicketRequete::class);
        if ($dto instanceof JsonResponse) return $dto;

        $violations = $this->validateur->validate($dto);
        if (count($violations) > 0) {
            return $this->json($this->formaterViolations($violations), Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        $ticket = $this->gestionnaireTicket->modifierDepuisRequete($ticket, $dto);

        return $this->json(TicketReponse::depuisEntite($ticket), Response::HTTP_OK);
    }

    // ────────────────────────────────────────────────────────────────────────
    // PATCH /api/v1/tickets/{id}
    // Modifier partiellement un ticket (seuls les champs envoyés sont modifiés)
    // ────────────────────────────────────────────────────────────────────────
    #[Route('/{id}', name: 'modifier', methods: ['PATCH'], requirements: ['id' => '\d+'])]
    public function modifier(int $id, Request $requete): JsonResponse
    {
        $ticket = $this->gestionnaireTicket->trouverParId($id);
        if ($ticket === null) {
            return $this->json(['erreur' => "Ticket #{$id} introuvable."], Response::HTTP_NOT_FOUND);
        }

        // Pour PATCH, on récupère les données brutes et on n'applique que ce qui est fourni
        $donnees = json_decode($requete->getContent(), true);

        if (isset($donnees['titre'])) {
            $ticket->setTitre($donnees['titre']);
        }
        if (isset($donnees['description'])) {
            $ticket->setDescription($donnees['description']);
        }
        if (isset($donnees['statut'])) {
            $ticket->setStatut($donnees['statut']);
        }

        $this->gestionnaireTicket->sauvegarder($ticket);

        return $this->json(TicketReponse::depuisEntite($ticket), Response::HTTP_OK);
    }

    // ────────────────────────────────────────────────────────────────────────
    // DELETE /api/v1/tickets/{id}
    // Supprimer un ticket
    // ────────────────────────────────────────────────────────────────────────
    #[Route('/{id}', name: 'supprimer', methods: ['DELETE'], requirements: ['id' => '\d+'])]
    #[OA\Delete(
        path: '/api/v1/tickets/{id}',
        summary: 'Supprime un ticket',
        responses: [
            new OA\Response(response: 204, description: 'Ticket supprimé'),
            new OA\Response(response: 404, description: 'Ticket non trouvé'),
        ]
    )]
    public function supprimer(int $id): JsonResponse
    {
        $ticket = $this->gestionnaireTicket->trouverParId($id);
        if ($ticket === null) {
            return $this->json(['erreur' => "Ticket #{$id} introuvable."], Response::HTTP_NOT_FOUND);
        }

        $this->gestionnaireTicket->supprimer($ticket);

        // 204 No Content = succès sans corps de réponse
        return $this->json(null, Response::HTTP_NO_CONTENT);
    }

    // ────────────────────────────────────────────────────────────────────────
    // Méthodes privées utilitaires
    // ────────────────────────────────────────────────────────────────────────

    /**
     * Désérialise le corps JSON de la requête en DTO, ou retourne une JsonResponse d'erreur.
     */
    private function deserialiserOuEchouer(Request $requete, string $classe): object|JsonResponse
    {
        $contenu = $requete->getContent();

        if (empty($contenu)) {
            return $this->json(
                ['erreur' => 'Le corps de la requête est vide.'],
                Response::HTTP_BAD_REQUEST
            );
        }

        try {
            return $this->serialiseur->deserialize($contenu, $classe, 'json');
        } catch (\Exception $e) {
            return $this->json(
                ['erreur' => 'JSON invalide : ' . $e->getMessage()],
                Response::HTTP_BAD_REQUEST
            );
        }
    }

    /**
     * Formate les violations de validation en tableau pour la réponse JSON.
     */
    private function formaterViolations($violations): array
    {
        $erreurs = [];
        foreach ($violations as $violation) {
            $erreurs[$violation->getPropertyPath()][] = $violation->getMessage();
        }
        return ['erreurs' => $erreurs];
    }
}
```

---

## 7. Sérialisation et format JSON

### Qu'est-ce que la sérialisation ?

**Sérialisation** = Convertir un objet PHP en JSON (pour l'envoyer au client).
**Désérialisation** = Convertir du JSON en objet PHP (pour traiter les données reçues).

```
PHP Object  ──serialize──→  JSON String
Ticket {...}                 {"id":1,"titre":"Bug","statut":"ouvert"}

JSON String  ─deserialize─→  PHP Object
{"titre":"Nouveau bug"}      CreerTicketRequete {titre: "Nouveau bug"}
```

### Groupes de sérialisation

Le composant Symfony Serializer permet de définir des **groupes** pour contrôler quelles propriétés sont incluses dans la sérialisation.

```php
<?php

namespace App\Entity;

use Symfony\Component\Serializer\Attribute\Groups;

class Ticket
{
    #[Groups(['ticket:liste', 'ticket:detail'])]
    private ?int $identifiant = null;

    #[Groups(['ticket:liste', 'ticket:detail'])]
    private ?string $titre = null;

    #[Groups(['ticket:liste', 'ticket:detail'])]
    private string $statut = self::STATUT_OUVERT;

    // description seulement dans le détail, pas dans la liste (performance)
    #[Groups(['ticket:detail'])]
    private ?string $description = null;

    #[Groups(['ticket:detail'])]
    private ?\DateTimeInterface $creeLe = null;
}
```

```php
// Utilisation dans le contrôleur avec des groupes
return $this->json($ticket, 200, [], ['groups' => ['ticket:liste']]);
return $this->json($ticket, 200, [], ['groups' => ['ticket:detail']]);
```

### Configuration du Serializer

```yaml
# config/packages/framework.yaml
framework:
    serializer:
        enabled: true
        enable_annotations: false  # On utilise les attributs PHP 8
        name_converter: 'serializer.name_converter.camel_case_to_snake_case'
        # → convertit camelCase PHP en snake_case JSON automatiquement
        # creeLe → cree_le dans le JSON
```

---

## 8. Les DTO pour l'API

### DTO de requête (ce que le client envoie)

```php
<?php

declare(strict_types=1);

namespace App\DTO\Request;

use App\Entity\Ticket;
use Symfony\Component\Serializer\Attribute\SerializedName;
use Symfony\Component\Validator\Constraints as Assert;
use OpenApi\Attributes as OA;

/**
 * CreerTicketRequete — données attendues pour créer un ticket via l'API.
 *
 * Ce DTO représente le "contrat" de l'API :
 * ce que le client DOIT envoyer pour créer un ticket.
 */
#[OA\Schema(
    description: 'Données nécessaires pour créer un ticket',
    required: ['titre']
)]
final class CreerTicketRequete
{
    #[OA\Property(description: 'Titre du ticket', example: 'Bug sur la page de connexion')]
    #[Assert\NotBlank(message: 'Le titre est obligatoire.')]
    #[Assert\Length(
        min: 3,
        max: 255,
        minMessage: 'Le titre doit avoir au moins {{ limit }} caractères.',
        maxMessage: 'Le titre ne peut pas dépasser {{ limit }} caractères.'
    )]
    public string $titre = '';

    #[OA\Property(description: 'Description détaillée du ticket', nullable: true)]
    #[Assert\Length(max: 5000)]
    public ?string $description = null;

    // Le statut n'est pas fourni à la création : il est toujours 'ouvert'
    // Cela évite qu'un client crée un ticket directement en statut 'fermé'
}
```

```php
<?php

declare(strict_types=1);

namespace App\DTO\Request;

use App\Entity\Ticket;
use Symfony\Component\Validator\Constraints as Assert;
use OpenApi\Attributes as OA;

/**
 * ModifierTicketRequete — données pour modifier un ticket existant.
 */
#[OA\Schema(description: 'Données pour modifier un ticket')]
final class ModifierTicketRequete
{
    #[OA\Property(example: 'Bug corrigé — connexion')]
    #[Assert\NotBlank]
    #[Assert\Length(min: 3, max: 255)]
    public string $titre = '';

    #[OA\Property(nullable: true)]
    public ?string $description = null;

    #[OA\Property(enum: ['ouvert', 'en_cours', 'ferme'], example: 'en_cours')]
    #[Assert\Choice(
        choices: [Ticket::STATUT_OUVERT, Ticket::STATUT_EN_COURS, Ticket::STATUT_FERME],
        message: 'Statut invalide. Valeurs acceptées : ouvert, en_cours, ferme.'
    )]
    public string $statut = Ticket::STATUT_OUVERT;
}
```

### DTO de réponse (ce que le serveur renvoie)

```php
<?php

declare(strict_types=1);

namespace App\DTO\Response;

use App\Entity\Ticket;
use OpenApi\Attributes as OA;

/**
 * TicketReponse — représentation JSON d'un ticket renvoyée par l'API.
 *
 * Avantages d'un DTO de réponse :
 * - Contrôler exactement ce qui est exposé (pas de données sensibles)
 * - Formater les données (dates en ISO 8601)
 * - Ajouter des champs calculés (dureeDepuisCreation)
 * - Découpler l'API de la structure interne de l'entité
 */
#[OA\Schema(description: 'Représentation d\'un ticket')]
final class TicketReponse
{
    #[OA\Property(example: 42)]
    public int $identifiant;

    #[OA\Property(example: 'Bug sur la page de connexion')]
    public string $titre;

    #[OA\Property(enum: ['ouvert', 'en_cours', 'ferme'], example: 'ouvert')]
    public string $statut;

    #[OA\Property(nullable: true, example: 'L\'utilisateur ne peut pas se connecter avec Chrome.')]
    public ?string $description;

    #[OA\Property(example: '2025-06-26T14:30:00+00:00')]
    public ?string $creeLe;  // string ici (format ISO 8601), pas DateTime

    #[OA\Property(nullable: true)]
    public ?string $modifieLe;

    #[OA\Property(description: 'Vrai si le ticket est encore ouvert')]
    public bool $estOuvert;

    /**
     * Méthode factory : transforme une entité en DTO de réponse.
     * On n'expose que ce que l'on choisit d'exposer.
     */
    public static function depuisEntite(Ticket $ticket): self
    {
        $reponse              = new self();
        $reponse->identifiant = $ticket->getIdentifiant();
        $reponse->titre       = $ticket->getTitre();
        $reponse->statut      = $ticket->getStatut();
        $reponse->description = $ticket->getDescription();
        $reponse->creeLe      = $ticket->getCreeLe()?->format(\DateTimeInterface::ATOM);
        $reponse->modifieLe   = $ticket->getModifieLe()?->format(\DateTimeInterface::ATOM);
        $reponse->estOuvert   = $ticket->estOuvert();

        return $reponse;
    }
}
```

### Ce que retourne l'API en JSON

```json
{
  "identifiant": 42,
  "titre": "Bug sur la page de connexion",
  "statut": "ouvert",
  "description": "L'utilisateur ne peut pas se connecter avec Chrome v123.",
  "cree_le": "2025-06-26T14:30:00+00:00",
  "modifie_le": null,
  "est_ouvert": true
}
```

---

## 9. Gestion des erreurs et exceptions

### Gestionnaire d'exceptions global

Au lieu de gérer les erreurs dans chaque méthode du contrôleur, on peut créer un **ExceptionListener** qui intercepte toutes les exceptions.

```php
<?php

declare(strict_types=1);

namespace App\EventListener;

use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\Event\ExceptionEvent;
use Symfony\Component\HttpKernel\Exception\HttpExceptionInterface;
use Symfony\Component\HttpKernel\KernelEvents;

/**
 * ExceptionApiListener — transforme toutes les exceptions en réponses JSON
 * pour les routes /api/*.
 *
 * AsEventListener : Symfony l'enregistre automatiquement comme listener.
 */
#[AsEventListener(event: KernelEvents::EXCEPTION)]
class ExceptionApiListener
{
    public function __invoke(ExceptionEvent $evenement): void
    {
        $requete = $evenement->getRequest();

        // On n'intercepte que les routes /api/
        if (!str_starts_with($requete->getPathInfo(), '/api/')) {
            return;
        }

        $exception = $evenement->getThrowable();

        // Déterminer le code HTTP selon le type d'exception
        $code = $exception instanceof HttpExceptionInterface
            ? $exception->getStatusCode()
            : Response::HTTP_INTERNAL_SERVER_ERROR;

        $donnees = [
            'erreur'  => $exception->getMessage(),
            'code'    => $code,
        ];

        // En développement, ajouter la trace pour déboguer
        if ($_ENV['APP_ENV'] === 'dev') {
            $donnees['trace'] = $exception->getTraceAsString();
        }

        $reponse = new JsonResponse($donnees, $code);
        $evenement->setResponse($reponse);
    }
}
```

### Exceptions personnalisées

```php
<?php

namespace App\Exception;

use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

/**
 * TicketIntrouvableException — levée quand un ticket n'existe pas.
 * Étend NotFoundHttpException → sera automatiquement traduit en 404.
 */
class TicketIntrouvableException extends NotFoundHttpException
{
    public function __construct(int $identifiant)
    {
        parent::__construct("Le ticket #{$identifiant} n'existe pas.");
    }
}
```

```php
// Dans le service :
public function trouverParIdOuEchouer(int $identifiant): Ticket
{
    $ticket = $this->ticketDepot->find($identifiant);

    if ($ticket === null) {
        throw new TicketIntrouvableException($identifiant);
    }

    return $ticket;
}

// Dans le contrôleur : plus besoin de vérifier null !
public function voir(int $id): JsonResponse
{
    $ticket = $this->gestionnaireTicket->trouverParIdOuEchouer($id);
    // Si le ticket n'existe pas, l'exception est levée et le listener retourne un 404 JSON
    return $this->json(TicketReponse::depuisEntite($ticket));
}
```

### Format de réponse d'erreur uniforme

```json
// 404 Not Found
{
  "erreur": "Le ticket #99 n'existe pas.",
  "code": 404
}

// 422 Unprocessable Entity (validation)
{
  "erreurs": {
    "titre": ["Le titre est obligatoire.", "Le titre doit avoir au moins 3 caractères."],
    "statut": ["Statut invalide. Valeurs acceptées : ouvert, en_cours, ferme."]
  }
}

// 400 Bad Request (JSON malformé)
{
  "erreur": "JSON invalide : Syntax error",
  "code": 400
}
```

---

## 10. Documentation Swagger / OpenAPI

### Qu'est-ce que Swagger / OpenAPI ?

**OpenAPI** est un standard (spécification) pour décrire des APIs REST.
**Swagger** est l'ensemble d'outils qui implémente ce standard (Swagger UI, Swagger Editor, etc.).
**NelmioApiDocBundle** génère automatiquement la documentation OpenAPI depuis le code Symfony.

**Résultat** : une interface web interactive qui permet de tester l'API directement depuis le navigateur.

### Configurer NelmioApiDocBundle

```yaml
# config/packages/nelmio_api_doc.yaml
nelmio_api_doc:
    documentation:
        info:
            title: SkillHub Tickets API
            description: |
                API REST pour la gestion des tickets internes SkillHub.
                
                ## Authentification
                Utiliser un token JWT dans l'en-tête : `Authorization: Bearer {token}`
            version: '1.0.0'
            contact:
                name: 'Équipe SkillHub'
                email: 'dev@skillhub.fr'

        # Définir les schémas de sécurité
        components:
            securitySchemes:
                bearerAuth:
                    type: http
                    scheme: bearer
                    bearerFormat: JWT

        # Appliquer la sécurité globalement
        security:
            - bearerAuth: []

    areas:
        path_patterns: [^/api]   # Documenter uniquement les routes /api/
        host_patterns: []

    models:
        use_jms: false
```

```yaml
# config/routes/nelmio_api_doc.yaml
app.swagger_ui:
    path: /api/doc
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_ui

app.swagger:
    path: /api/doc.json
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger
```

```yaml
# config/packages/nelmio_cors.yaml
# Permet aux frontends (React, Vue, etc.) d'accéder à l'API depuis un autre domaine
nelmio_cors:
    defaults:
        origin_regex: true
        allow_origin: ['%env(CORS_ALLOW_ORIGIN)%']
        allow_methods: ['GET', 'OPTIONS', 'POST', 'PUT', 'PATCH', 'DELETE']
        allow_headers: ['Content-Type', 'Authorization']
        max_age: 3600
    paths:
        '^/api/': ~
```

### Annotations OpenAPI dans le contrôleur (exemple complet)

```php
<?php

namespace App\Controller\Api\v1;

use OpenApi\Attributes as OA;
use Nelmio\ApiDocBundle\Attribute\Model;
use App\DTO\Response\TicketReponse;
use App\DTO\Request\CreerTicketRequete;

/**
 * #[OA\Tag(name: 'Tickets')]
 * → Regroupe tous les endpoints de ce contrôleur sous l'onglet "Tickets" dans Swagger UI
 */
#[OA\Tag(name: 'Tickets')]
class TicketApiControleur extends AbstractController
{
    #[Route('', name: 'liste', methods: ['GET'])]
    #[OA\Get(
        path: '/api/v1/tickets',
        operationId: 'getTickets',        // Identifiant unique de l'opération
        summary: 'Liste tous les tickets', // Résumé court affiché dans Swagger
        description: 'Retourne la liste complète des tickets, triée par date de création décroissante.',

        // Paramètres de requête (query parameters)
        parameters: [
            new OA\Parameter(
                name: 'statut',
                in: 'query',               // 'query', 'path', 'header', 'cookie'
                required: false,
                description: 'Filtrer par statut',
                schema: new OA\Schema(type: 'string', enum: ['ouvert', 'en_cours', 'ferme'])
            ),
            new OA\Parameter(
                name: 'page',
                in: 'query',
                required: false,
                schema: new OA\Schema(type: 'integer', default: 1)
            ),
        ],

        // Réponses possibles
        responses: [
            new OA\Response(
                response: 200,
                description: 'Liste des tickets récupérée avec succès',
                content: new OA\JsonContent(
                    type: 'array',
                    items: new OA\Items(ref: new Model(type: TicketReponse::class))
                )
            ),
            new OA\Response(
                response: 401,
                description: 'Non authentifié'
            ),
        ]
    )]
    public function liste(): JsonResponse
    {
        // ...
    }

    #[Route('', name: 'creer', methods: ['POST'])]
    #[OA\Post(
        path: '/api/v1/tickets',
        operationId: 'createTicket',
        summary: 'Crée un nouveau ticket',

        // Corps de la requête
        requestBody: new OA\RequestBody(
            description: 'Données du ticket à créer',
            required: true,
            content: new OA\JsonContent(
                ref: new Model(type: CreerTicketRequete::class),
                // Exemple de corps affiché dans Swagger
                examples: [
                    new OA\Examples(
                        example: 'ExempleBug',
                        summary: 'Exemple bug',
                        value: ['titre' => 'Bug sur la connexion', 'description' => 'Le bouton ne répond pas']
                    )
                ]
            )
        ),
        responses: [
            new OA\Response(
                response: 201,
                description: 'Ticket créé avec succès',
                content: new OA\JsonContent(ref: new Model(type: TicketReponse::class))
            ),
            new OA\Response(response: 400, description: 'Corps de requête invalide (JSON malformé)'),
            new OA\Response(response: 422, description: 'Données invalides (validation échouée)'),
        ]
    )]
    public function creer(Request $requete): JsonResponse
    {
        // ...
    }
}
```

### Accéder à la documentation

Une fois tout configuré :

```
http://localhost:8000/api/doc
```

Tu verras une interface Swagger UI avec :
- Tous tes endpoints listés et groupés par tag
- La possibilité de tester chaque endpoint directement
- Le schéma des requêtes et réponses
- Le bouton "Authorize" pour entrer un token JWT

### Le fichier OpenAPI en JSON

```bash
# Générer le fichier OpenAPI en JSON (pour l'importer dans Postman, Insomnia, etc.)
curl http://localhost:8000/api/doc.json > openapi.json
```

---

## 11. Tester l'API

### Avec curl (ligne de commande)

```bash
# ─── Lister tous les tickets ──────────────────────────────────────────────
curl -X GET "http://localhost:8000/api/v1/tickets" \
  -H "Accept: application/json"

# ─── Voir un ticket spécifique ────────────────────────────────────────────
curl -X GET "http://localhost:8000/api/v1/tickets/1" \
  -H "Accept: application/json"

# ─── Créer un ticket ──────────────────────────────────────────────────────
curl -X POST "http://localhost:8000/api/v1/tickets" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "titre": "Bug sur la page de connexion",
    "description": "Le bouton de connexion ne répond pas sous Chrome."
  }'

# ─── Modifier un ticket (PUT = tout remplacer) ────────────────────────────
curl -X PUT "http://localhost:8000/api/v1/tickets/1" \
  -H "Content-Type: application/json" \
  -d '{
    "titre": "Bug connexion — résolu",
    "description": "Corrigé dans la version 1.2.3",
    "statut": "ferme"
  }'

# ─── Modification partielle (PATCH) ───────────────────────────────────────
curl -X PATCH "http://localhost:8000/api/v1/tickets/1" \
  -H "Content-Type: application/json" \
  -d '{"statut": "en_cours"}'

# ─── Supprimer un ticket ──────────────────────────────────────────────────
curl -X DELETE "http://localhost:8000/api/v1/tickets/1"
# Résultat attendu : HTTP 204 (pas de corps de réponse)

# ─── Avec un token JWT ────────────────────────────────────────────────────
curl -X GET "http://localhost:8000/api/v1/tickets" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Tests fonctionnels de l'API avec PHPUnit

```php
<?php

declare(strict_types=1);

namespace App\Tests\Functional\Api;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
use Symfony\Component\HttpFoundation\Response;

class TicketApiControleurTest extends WebTestCase
{
    public function testListerLesTicketsRetourne200(): void
    {
        $client = static::createClient();
        $client->request('GET', '/api/v1/tickets', [], [], [
            'HTTP_ACCEPT'       => 'application/json',
            'HTTP_AUTHORIZATION' => 'Bearer ' . $this->obtenirTokenDeTest(),
        ]);

        $this->assertResponseStatusCodeSame(Response::HTTP_OK);
        $this->assertResponseHeaderSame('content-type', 'application/json');

        $donnees = json_decode($client->getResponse()->getContent(), true);
        $this->assertIsArray($donnees);
    }

    public function testCreerTicketValideRetourne201(): void
    {
        $client = static::createClient();
        $client->request(
            'POST',
            '/api/v1/tickets',
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode([
                'titre'       => 'Bug de test via PHPUnit',
                'description' => 'Créé automatiquement par les tests',
            ])
        );

        $this->assertResponseStatusCodeSame(Response::HTTP_CREATED);

        $donnees = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('identifiant', $donnees);
        $this->assertSame('Bug de test via PHPUnit', $donnees['titre']);
        $this->assertSame('ouvert', $donnees['statut']);
    }

    public function testCreerTicketSansTitreRetourne422(): void
    {
        $client = static::createClient();
        $client->request(
            'POST',
            '/api/v1/tickets',
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode(['description' => 'Pas de titre ici'])
        );

        $this->assertResponseStatusCodeSame(Response::HTTP_UNPROCESSABLE_ENTITY);

        $donnees = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('erreurs', $donnees);
        $this->assertArrayHasKey('titre', $donnees['erreurs']);
    }

    public function testVoirTicketInexistantRetourne404(): void
    {
        $client = static::createClient();
        $client->request('GET', '/api/v1/tickets/99999');

        $this->assertResponseStatusCodeSame(Response::HTTP_NOT_FOUND);

        $donnees = json_decode($client->getResponse()->getContent(), true);
        $this->assertArrayHasKey('erreur', $donnees);
    }

    public function testSupprimerTicketRetourne204(): void
    {
        // D'abord créer un ticket
        $client = static::createClient();
        $client->request(
            'POST', '/api/v1/tickets', [], [],
            ['CONTENT_TYPE' => 'application/json'],
            json_encode(['titre' => 'Ticket à supprimer'])
        );
        $ticket   = json_decode($client->getResponse()->getContent(), true);
        $urlDelete = '/api/v1/tickets/' . $ticket['identifiant'];

        // Puis le supprimer
        $client->request('DELETE', $urlDelete);
        $this->assertResponseStatusCodeSame(Response::HTTP_NO_CONTENT);

        // Vérifier qu'il n'existe plus
        $client->request('GET', $urlDelete);
        $this->assertResponseStatusCodeSame(Response::HTTP_NOT_FOUND);
    }

    private function obtenirTokenDeTest(): string
    {
        // En vrai : se connecter via /api/login_check et récupérer le token
        return 'token_de_test';
    }
}
```

---

## 12. Sécuriser l'API (JWT)

### Qu'est-ce que JWT ?

**JWT** = JSON Web Token. C'est un token signé numériquement qui contient des informations sur l'utilisateur.

```
Structure d'un JWT :
HEADER.PAYLOAD.SIGNATURE

eyJhbGciOiJSUzI1NiJ9    ← Header (base64) : algorithme de signature
.
eyJpYXQiOjE3MTkzOTYwMDAsImV4cCI6MTcxOTM5OTYwMCwidXNlcm5hbWUiOiJ1c2VyQGV4YW1wbGUuY29tIn0=
                         ← Payload (base64) : données (iat, exp, username)
.
[signature RSA]          ← Signature : garantit que le token n'a pas été falsifié
```

**Avantage** : Pas besoin de session côté serveur. Le token contient tout.

### Installer et configurer Lexik JWT Bundle

```bash
composer require lexik/jwt-authentication-bundle

# Générer la paire de clés RSA (dans config/jwt/)
php bin/console lexik:jwt:generate-keypair
```

```yaml
# config/packages/lexik_jwt_authentication.yaml
lexik_jwt_authentication:
    secret_key: '%kernel.project_dir%/config/jwt/private.pem'
    public_key: '%kernel.project_dir%/config/jwt/public.pem'
    pass_phrase: '%env(JWT_PASSPHRASE)%'
    token_ttl: 3600  # Le token expire après 1 heure
```

```dotenv
# .env
JWT_PASSPHRASE=ma_phrase_secrete_tres_longue_et_aleatoire
```

```yaml
# config/packages/security.yaml
security:
    firewalls:
        # Route de connexion API : accessible sans token
        api_login:
            pattern: ^/api/login_check
            stateless: true  # PAS de session côté serveur
            json_login:
                check_path: /api/login_check
                username_path: email
                password_path: mot_de_passe
                success_handler: lexik_jwt_authentication.handler.authentication_success
                failure_handler: lexik_jwt_authentication.handler.authentication_failure

        # Routes API protégées : nécessite un token JWT valide
        api:
            pattern: ^/api
            stateless: true
            jwt: ~  # Vérifie le token JWT dans l'en-tête Authorization: Bearer

    access_control:
        - { path: ^/api/login_check, roles: PUBLIC_ACCESS }
        - { path: ^/api/doc, roles: PUBLIC_ACCESS }
        - { path: ^/api, roles: IS_AUTHENTICATED_FULLY }
```

### Flux d'authentification JWT

```bash
# 1. Le client s'authentifie (POST /api/login_check)
curl -X POST "http://localhost:8000/api/login_check" \
  -H "Content-Type: application/json" \
  -d '{"email": "user@skillhub.fr", "mot_de_passe": "motdepasse123"}'

# Réponse :
{
  "token": "eyJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE3..."
}

# 2. Le client utilise le token pour les requêtes suivantes
curl -X GET "http://localhost:8000/api/v1/tickets" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE3..."
```

---

## 13. Tableau complet des endpoints

### API v1 — SkillHub Tickets

| Méthode | URL | Description | Code succès | Codes erreur |
|---------|-----|-------------|:-----------:|:------------:|
| `GET` | `/api/v1/tickets` | Lister tous les tickets | 200 | 401 |
| `POST` | `/api/v1/tickets` | Créer un ticket | 201 | 400, 401, 422 |
| `GET` | `/api/v1/tickets/{id}` | Voir un ticket | 200 | 401, 404 |
| `PUT` | `/api/v1/tickets/{id}` | Remplacer un ticket | 200 | 400, 401, 404, 422 |
| `PATCH` | `/api/v1/tickets/{id}` | Modifier partiellement | 200 | 400, 401, 404 |
| `DELETE` | `/api/v1/tickets/{id}` | Supprimer un ticket | 204 | 401, 404 |
| `POST` | `/api/login_check` | Obtenir un token JWT | 200 | 401 |
| `GET` | `/api/doc` | Documentation Swagger UI | 200 | — |
| `GET` | `/api/doc.json` | Spécification OpenAPI JSON | 200 | — |

### Exemple de réponses JSON

```json
// GET /api/v1/tickets → 200 OK
[
  {
    "identifiant": 1,
    "titre": "Bug sur la connexion",
    "statut": "ouvert",
    "description": "Le bouton ne répond pas.",
    "cree_le": "2025-06-26T14:30:00+00:00",
    "modifie_le": null,
    "est_ouvert": true
  },
  {
    "identifiant": 2,
    "titre": "Amélioration de l'export CSV",
    "statut": "en_cours",
    "description": null,
    "cree_le": "2025-06-25T09:15:00+00:00",
    "modifie_le": "2025-06-26T10:00:00+00:00",
    "est_ouvert": false
  }
]

// POST /api/v1/tickets (corps de la requête)
{
  "titre": "Nouveau bug identifié",
  "description": "L'export PDF échoue avec des caractères spéciaux."
}

// POST /api/v1/tickets → 201 Created
{
  "identifiant": 3,
  "titre": "Nouveau bug identifié",
  "statut": "ouvert",
  "description": "L'export PDF échoue avec des caractères spéciaux.",
  "cree_le": "2025-06-26T16:00:00+00:00",
  "modifie_le": null,
  "est_ouvert": true
}

// GET /api/v1/tickets/999 → 404 Not Found
{
  "erreur": "Le ticket #999 n'existe pas.",
  "code": 404
}

// POST /api/v1/tickets (titre manquant) → 422 Unprocessable Entity
{
  "erreurs": {
    "titre": [
      "Le titre est obligatoire.",
      "Le titre doit avoir au moins 3 caractères."
    ]
  }
}
```

---

## 📌 Récapitulatif — Ce qu'il faut retenir

```
1. REST = conventions HTTP : GET (lire), POST (créer), PUT/PATCH (modifier), DELETE (supprimer)
2. Codes HTTP : 200 (OK), 201 (Créé), 204 (Supprimé), 400 (Mauvaise requête),
               401 (Non authentifié), 403 (Interdit), 404 (Introuvable), 422 (Validation)
3. Versioning : /api/v1/... dans l'URL → permet de faire évoluer sans casser les clients
4. DTO Requête : valide ce que le client envoie
5. DTO Réponse : contrôle ce que le serveur renvoie (sécurité, format)
6. Serializer : PHP Object ↔ JSON
7. Swagger/OpenAPI : documentation interactive avec NelmioApiDocBundle (/api/doc)
8. JWT : authentification sans session (Header Authorization: Bearer TOKEN)
9. CORS : permet aux frontends sur d'autres domaines d'accéder à l'API (NelmioCorsBundle)
10. Tout en JSON : une API ne retourne jamais de HTML
```

---

> **Suite : Cours 03 — CI/CD, Docker, GitLab** →
> Dockeriser l'application et mettre en place une pipeline d'intégration et déploiement continus.
