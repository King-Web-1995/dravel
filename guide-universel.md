# Guide universel - Rapport d'audit technique et strategie cloud

---

## Objectif de ce guide

Ce guide est un outil de reference rapide. Il vous permet, face a n'importe quel sujet de rapport d'audit cloud, de savoir immediatement quoi ecrire dans chaque section, quels elements sont obligatoires et comment calculer votre budget.

---

## Lecture rapide du sujet : les 6 informations a extraire

Quand vous recevez un sujet, identifiez ces 6 elements avant d'ecrire :

1. L'application : quel est son nom, son metier, sa finalite ?
2. L'architecture actuelle : quelle est sa nature (voir tableau des architectures) ?
3. L'evenement : pourquoi cette etude maintenant (ouverture au public, croissance, securite) ?
4. Le volume cible : combien d'utilisateurs ou de transactions par mois ?
5. Le budget : quel montant total, sur combien d'annees, quel seuil d'alerte ?
6. Les deux etudes demandees : quelle contrainte pour chacune ?

---

## Structure obligatoire du rapport

| Section | Contenu minimum obligatoire | Critere evalue |
|---|---|---|
| 1. Analyse du contexte | Contexte metier, role, acteurs, type d'architecture initiale **nomme** | C18.1, C19.1 |
| 2. Analyse des besoins | Tableau constat / besoin, besoins actuels vs futurs, contraintes | C18.1 |
| 3. Etude 1 - Externalisation | Architecture cible **nommee**, strategie 8R **nommee**, services managés | C18.2, C18.3, C19.1 |
| 4. Etude 2 - Minimum de code | Architecture cible **nommee**, strategie 8R **nommee**, traitement sessions | C18.2, C18.3, C19.1 |
| 5. Rationalisation | Postes de cout principaux, pistes d'optimisation | C20.1 |
| 6. Budget | Tableau chiffre par etude, total sur 48 mois, comparaison enveloppe | C20.2 |
| 7. Securite | WAF, HTTPS, pare-feu, IAM, secrets, sauvegardes, journalisation | C20.3 |
| 8. Conclusion | Tableau comparatif, recommandation, architecture initiale + cible + migration rappeles | C18.3, C19.2 |

---

## Les 8 R de la migration - Reference rapide

| Strategie | Principe | Modification du code | Quand l'utiliser |
|---|---|---|---|
| Retain | Conserver sans migrer | Non | Temporiser, attendre |
| Relocate | Deplacer l'environnement | Non | Migration d'hyperviseur vers cloud |
| Rehost | Migrer l'application telle quelle | Non | Vitesse, minimum de risque |
| Replatform | Adapter certains composants | Non (config) | BDD managee, cache, CDN sans toucher au code |
| Refactor | Modifier une partie du code | Oui (partiel) | Modernisation ciblee |
| Rearchitect | Repenser l'architecture | Oui (profond) | Transformation vers microservices |
| Repurchase | Remplacer par une solution marche | Non (abandon) | Remplacement par SaaS |
| Retire | Supprimer un composant inutile | N/A | Rationalisation du SI |

**Regles d'association aux etudes :**

- Etude 1 (externalisation maximale) : **Replatform** (souvent) ou **Rearchitect** (si budget suffisant).
- Etude 2 (minimum de code) : **Rehost** (toujours) eventuellement complete d'un leger Replatform.

---

## Les types d'architecture - Reference rapide

| Architecture | Identification dans le sujet | Architecture cible typique |
|---|---|---|
| Monolithique | Application en un seul bloc, PHP/Java sans separation | N-tiers ou Modulaire apres migration |
| N-tiers | Couches presentation / metier / donnees | N-tiers modernisee ou Microservices |
| Modulaire | Modules bien separes, deploiement unique | Modulaire conteneurisee |
| Hexagonale | Coeur metier isole, ports et adaptateurs | Hexagonale en cloud |
| Serverless | Fonctions Lambda, execution a la demande | Serverless etendu |
| Evenementielle | Files de messages, bus d'evenements | Evenementielle managee |
| Microservices | Services autonomes deployes separement | Microservices sur Kubernetes |

---

## Traitement des sessions avec etat - Reference rapide

Quand le sujet mentionne "sessions cote serveur avec etat" ou "stateful" :

| Solution | Necessite de modifier le code ? | Scalabilite obtenue |
|---|---|---|
| Sticky sessions sur le load balancer | Non | Faible : un utilisateur = un serveur |
| Redis via configuration PHP/Spring | Non (seulement php.ini ou application.properties) | Bonne : sessions partagees entre instances |
| Refactorisation du code de session | Oui | Excellente : sessions stateless |

Dans l'etude 2 (minimum de code) : sticky sessions + Redis via configuration.
Dans l'etude 1 (externalisation) : Redis via configuration, pas besoin de sticky sessions.

---

## Services managés HexaCloud - Reference rapide

| Service | Prix mensuel | Quand l'inclure |
|---|---|---|
| VM Linux 2 vCPU / 8 Go | 95€ | Petite instance, preprod |
| VM Linux 4 vCPU / 16 Go | 180€ | Instance applicative standard |
| VM Linux 8 vCPU / 32 Go | 320€ | Charge importante |
| BDD PostgreSQL petite taille | 420€ | Faible charge, test |
| BDD PostgreSQL taille moyenne | 850€ | Charge moderee, non critique |
| BDD PostgreSQL HA | 1 450€ | Service public critique |
| BDD PostgreSQL haute performance | 2 200€ | Tres forte charge |
| Stockage bloc SSD | 0,14€/Go/mois | Volumes applicatifs |
| Stockage objet standard | 0,03€/Go/mois | Fichiers, photos, exports |
| Sauvegardes managees | 0,05€/Go/mois | Toujours inclure |
| Load balancer managé | 90€ | Des qu'il y a plusieurs instances |
| API Gateway managé | 110€ | Si exposition d'une API |
| Supervision standard | 220€ | Minimum pour la production |
| Supervision avancee | 390€ | Service public, SLA eleve |
| Pare-feu managé | 160€ | Toujours pour Internet |
| WAF managé | 210€ | Obligatoire si exposition publique |
| Cache managé Redis | 160€ | Sessions, donnees frequentes |
| CDN managé | 140€ | Contenus statiques, audience large |
| Kubernetes managé | 480€ | Orchestration conteneurs |
| Coffre-fort de secrets | 75€ | Toujours |
| IAM / federation | 120€ | Toujours si service public |
| Bastion d'administration | 95€ | Toujours si VMs |
| Registre de conteneurs | 60€ | Si conteneurisation |
| Certificats managés | 25€/domaine | Toujours |
| Serverless 10 M requetes | 2,40€ | Si architecture serverless |

---

## Calcul du budget - Methode

Etape 1 : Identifiez l'enveloppe totale.
Etape 2 : Deduisez le cout projet initial (refonte, interface, recette).
Etape 3 : L'enveloppe restante est le budget exploitation cloud sur 4 ans.
Etape 4 : Divisez par 48 pour obtenir le plafond mensuel.
Etape 5 : Listez vos services et faites la somme mensuelle.
Etape 6 : Multipliez par 48 pour verifier la coherence sur 4 ans.
Etape 7 : Si depassement, justifiez ou proposez une version rationalisee.

Formule : (Budget total - Cout projet) / 48 = Plafond mensuel cloud

---

## Mesures de securite - Checklist minimale

Pour tout service expose sur Internet, les mesures suivantes sont systematiquement attendues :

- WAF managé : protection contre les attaques applicatives (injection, XSS, bots).
- HTTPS avec certificats managés : chiffrement des echanges.
- Pare-feu managé : filtrage reseau perimetrique.
- IAM / controle d'acces : principe du moindre privilege pour chaque composant.
- Coffre-fort de secrets : aucun credential en clair dans le code ou les variables d'environnement.
- Bastion d'administration : aucun acces SSH direct aux VMs depuis Internet.
- Sauvegardes managees testees : la restauration doit etre validee avant la mise en production.
- Journalisation centralisee : traçabilite de tous les acces et evenements.
- Chiffrement au repos : volumes de BDD et de stockage chiffres.
- Segregation reseau : bases de donnees et services internes jamais exposes directement sur Internet.

Si des donnees personnelles sont mentionnees (signalements citoyens, informations usagers) :

- Politique de retention des donnees (suppression apres delai legal).
- Mentions legales sur la collecte de donnees.
- Journalisation des acces aux donnees personnelles.

---

## Tableau de conclusion - Format recommande

| Critere | Etude 1 | Etude 2 |
|---|---|---|
| Architecture initiale | [identique pour les deux] | [identique pour les deux] |
| Architecture cible | [nommee] | [nommee] |
| Strategie de migration | [nommee parmi les 8 R] | [nommee parmi les 8 R] |
| Budget mensuel estime | XX€ | XX€ |
| Budget sur 48 mois | XX€ | XX€ |
| Scalabilite | [forte / moyenne / limitee] | [forte / moyenne / limitee] |
| Externalisation exploitation | [maximale / partielle] | [maximale / partielle] |
| Modification du code | [Aucune / Configuration / Partielle] | [Aucune / Configuration / Partielle] |
| Vision long terme | [bonne / moyenne / limitee] | [bonne / moyenne / limitee] |

Formule de recommandation :

"La recommandation est de retenir [l'etude X] comme premier palier de migration, car elle repond aux contraintes budgetaires (~XX€/mois) et permet d'ouvrir le service sans risque applicatif majeur. L'evolution vers [l'etude Y] reste l'objectif a moyen terme une fois la solution stabilisee en production et l'equipe formee. Architecture initiale : [type]. Architecture cible retenue : [type]. Strategie de migration : [8R]."

---

## Formules de justification par critere

Pour justifier chaque choix de service ou d'architecture, utilisez ces formules :

**Justifier un service managé :**
"[Service] est retenu car il permet de deleguer [tache] au fournisseur cloud, reduisant la charge de l'equipe interne qui n'a pas a gerer [aspect technique]."

**Justifier la BDD HA plutot que standard :**
"La BDD haute disponibilite est justifiee car la base de donnees est le point nevralgique du service. Une interruption de la base entraine une interruption totale du service pour [N] utilisateurs."

**Justifier un depassement budgetaire :**
"Ce montant depasse legerement le plafond de [X€/mois]. Cet ecart est justifie par [benefice : HA, WAF, supervision avancee] qui est indispensable pour un service public expose a [N] utilisateurs/mois. Le seuil d'alerte de [Y€/mois] reste respecte."

**Justifier le Rehost pour l'etude 2 :**
"Le Rehost est justifie pour cette etude car il permet une migration rapide avec zero modification du code applicatif, ce qui minimise le risque technique et le cout de transformation a court terme. L'application est deplacee telle quelle sur des VMs cloud compatibles."

**Justifier le Replatform pour l'etude 1 :**
"Le Replatform est justifie car il permet d'exploiter les benefices du cloud (services managés, scalabilite, haute disponibilite) sans remettre en cause le code existant. Seuls les composants d'infrastructure sont remplaces par des equivalents managés."

---

## Signaux d'alerte a verifier avant de rendre le rapport

Le type d'architecture initiale est nomme explicitement : oui / non

Le type d'architecture cible de chaque etude est nomme explicitement : oui / non

La strategie de migration de chaque etude est nommee parmi les 8 R : oui / non

La question des sessions avec etat est traitee si mentionnee dans le sujet : oui / non

Un tableau de budget est present pour chaque etude : oui / non

Le total sur 48 mois est calcule et compare a l'enveloppe disponible : oui / non

Le WAF est inclus si le service est expose sur Internet : oui / non

La conclusion rappelle architecture initiale, architecture cible et strategie de migration : oui / non

Les deux etudes proposent des strategies differentes : oui / non

---

## Lexique essentiel

**Architecture monolithique** : application deployee en un seul bloc sans separation forte entre les composants.

**Architecture n-tiers** : application organisee en couches separees (presentation, metier, donnees).

**Architecture modulaire** : application organisee en modules internes bien separes mais deploiement unique.

**Architecture serverless** : execution de fonctions a la demande sans gestion de serveurs.

**Architecture microservices** : services autonomes deployes et scalables independamment.

**Rehost (lift and shift)** : migration de l'application telle quelle sur des VMs cloud.

**Replatform** : migration avec adaptation de certains composants (BDD managee, cache) sans modifier le code.

**Rearchitect** : refonte profonde de l'architecture applicative.

**Service managé** : service dont la gestion operationnelle (mises a jour, sauvegardes, HA) est deleguee au fournisseur cloud.

**Scalabilite horizontale** : augmenter la capacite en ajoutant des instances plutot qu'en augmentant les ressources d'une instance existante.

**Session stateful** : session dont l'etat est conserve sur le serveur. Frein a la scalabilite horizontale.

**Session stateless** : session dont l'etat est stocke cote client (JWT) ou dans un cache partage. Compatible avec la scalabilite horizontale.

**WAF (Web Application Firewall)** : pare-feu applicatif qui protege contre les attaques web (injection SQL, XSS, DDoS applicatif).

**HA (Haute Disponibilite)** : configuration qui garantit la continuite du service en cas de panne d'un composant.

**CDN (Content Delivery Network)** : reseau de distribution de contenu qui rapproche les fichiers statiques des utilisateurs.

**IAM (Identity and Access Management)** : gestion des identites et des droits d'acces.

**Sticky sessions** : configuration du load balancer qui dirige toujours le meme utilisateur vers la meme instance. Permet de conserver l'etat serveur sans modifier le code.
