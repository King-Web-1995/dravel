# Sujet : Rapport d'audit technique et strategie de migration cloud
## Application TrashTrack - Gestion et collecte des dechets urbains

---

## Sujet de l'epreuve

### Contexte general

Une collectivite territoriale gere l'application **TrashTrack**, utilisee pour le suivi et la planification de la collecte des dechets urbains sur son territoire.

Jusqu'a present, l'application etait reservee a une vingtaine d'agents de la direction de la proprete urbaine. Elle permettait de planifier les tournees de collecte, de signaler les incidents (conteneurs endommages, depots sauvages), de consulter les donnees de remplissage des bacs et de generer des rapports d'activite mensuels.

La collectivite souhaite desormais ouvrir une partie de l'application aux citoyens et aux associations de quartier. Cette ouverture permettrait aux usagers de :

- Signaler en temps reel un depot sauvage ou un conteneur abime via leur telephone mobile.
- Consulter les horaires et circuits de collecte par adresse.
- Suivre l'etat de leur signalement et recevoir une notification de resolution.
- Acceder a des donnees statistiques sur la production de dechets dans leur quartier.

Le volume cible retenu pour l'etude est estime a **2 000 000 de signalements ou consultations par mois**, avec des pics le matin (avant passage des eboueurs), en debut de semaine et lors des operations de nettoyage de printemps ou d'ete.

La collectivite souhaite conduire une etude d'audit afin d'identifier les limites de l'existant, les besoins futurs et une strategie de migration vers le cloud.

Le commanditaire souhaite disposer de deux etudes distinctes :

- Une premiere etude dans laquelle il souhaite externaliser au maximum la maintenance et l'exploitation du SI, en limitant autant que possible le recours a des ressources internes.
- Une seconde etude visant une trajectoire avec le minimum de modification de code, afin de reduire le cout et le risque de transformation a court terme.

### Contexte metier

L'application TrashTrack permet actuellement :

- La planification des tournees de collecte par secteur et par type de dechet.
- Le suivi en temps reel de la progression des vehicules de collecte (via GPS embarque).
- La gestion des signalements internes (depots sauvages, bac casse, conteneur plein).
- La generation de rapports d'activite (tonnages, incidents, taux de remplissage).
- La gestion des agents et des vehicules.

A terme, la partie ouverte au public pourrait permettre :

- La declaration de signalements citoyens (photo + geolocalisation).
- La consultation des horaires de passage par adresse.
- Le suivi de l'etat des signalements soumis.
- La consultation de statistiques locales sur les dechets.
- L'integration avec des applications tierces de mobilite ou de services urbains.

L'application concernera plusieurs types d'acteurs :

- Les agents de collecte et de supervision terrain.
- Les responsables de la direction de la proprete urbaine.
- Les equipes techniques et d'exploitation.
- Les citoyens et associations de quartier.
- Eventuellement des services partenaires (mairies de quartier, associations).

### Etat actuel du systeme

L'application est aujourd'hui hebergee sur deux serveurs physiques en salle informatique municipale.

**Caracteristiques applicatives actuelles :**

- Application developpee en Java (Spring Boot) avec rendu hybride (templates Thymeleaf + API REST).
- Base de donnees PostgreSQL sur serveur dedie.
- Gestion des sessions cote serveur.
- Stockage des photos de signalement sur un volume NFS partage.
- Pas de cache applicatif.
- Deploiements manuels via scripts SSH.
- Supervision limitee a un outil de monitoring reseau basique.
- Sauvegardes quotidiennes sur bande, sans test de restauration.

**Infrastructure existante :**

| Element | Configuration actuelle | Observations |
|---|---|---|
| Serveur applicatif | 1 serveur physique, 8 vCPU, 32 Go RAM | Application Java exposee en interne |
| Serveur de preprod | 1 serveur physique, 4 vCPU, 16 Go RAM | Utilise aussi pour les tests |
| Base de donnees | PostgreSQL, 8 vCPU, 64 Go RAM, 2 To HDD | Serveur dedie, point central du systeme |
| Stockage fichiers (photos) | Volume NFS, 1 To | Photos de signalements, exports |
| Proxy / publication | Nginx en reverse proxy | Concu pour un trafic interne |
| Supervision | Outil reseau basique | Aucun indicateur applicatif |
| Sauvegardes | Quotidiennes sur bande | Restauration jamais testee |
| Deploiement | Manuel via SSH | Risque d'erreur, aucune traçabilite |

**Constats techniques :**

- Application conçue pour un usage interne limite (20 agents).
- Architecture stateful avec sessions cote serveur.
- Stockage des photos sur NFS local non redondant.
- Absence de cache : chaque consultation de circuit regenere les donnees.
- Supervision applicative inexistante.
- Deploiements manuels sans pipeline.
- Pas de separation entre l'environnement de test et de production.
- Risque de perte de donnees si le serveur NFS est indisponible.

**Hypotheses techniques :**

- Code et dependances : environ 1,5 Go.
- Temps moyen de traitement d'une requete : 250 ms.
- Volume moyen de photos stockees : 800 Go sur 1 To disponible.
- Charge cible apres ouverture : 2 000 000 consultations/signalements par mois.
- Pics de charge : matins en debut de semaine et periodes saisonnieres.

### Cadre budgetaire

Le budget global alloue, integrant projet et exploitation, est fixe a **150 000 € sur 4 ans**. Dans cette enveloppe :

- Le cout projet initial (adaptation, interface citoyenne, recette) est estime a **30 000 €**.
- Le budget maximal restant pour l'exploitation cloud est de **120 000 € sur 4 ans**, soit environ **2 500 € par mois** sur 48 mois.
- Une solution depassant durablement **3 200 €/mois** devra faire l'objet d'une justification renforcee.

Les tarifs applicables sont ceux de HexaCloud Souverain (voir grille de tarifs).

### Contraintes majeures

- L'application n'a pas ete conçue initialement pour un usage grand public.
- Le stockage des photos sur NFS est un risque de disponibilite et de scalabilite.
- La collectivite souhaite ouvrir le service sans rupture pour les agents existants.
- Les equipes techniques sont de taille reduite (1 a 2 personnes).
- Le budget est contraint.
- L'exposition sur Internet impose des mesures de securite adaptees.
- Les photos de signalement sont des donnees personnelles potentielles (geolocalisation, images de rue) et peuvent etre soumises au RGPD.
- Le commanditaire souhaite une premiere etude avec externalisation maximale de l'exploitation.
- Le commanditaire souhaite une seconde etude avec un minimum de modification de code.

### Orientation attendue

Le candidat doit produire deux approches de cible :

1. Une cible orientee externalisation, avec le maximum de services managés et le minimum de charge d'exploitation interne.
2. Une cible orientee continuite technique, avec un minimum de modification de code.

Le candidat pourra s'appuyer sur les strategies de migration : retain, relocate, rehost, replatform, refactor, rearchitect, repurchase, retire.

Les types d'architecture attendus peuvent notamment etre : monolithique, n-tiers, modulaire, hexagonale, serverless, evenementielle, microservices.

### Travail demande

Realisez un mini rapport d'audit de l'application TrashTrack. Votre travail doit faire apparaitre :

1. Les principaux constats et le type d'architecture initiale.
2. Les besoins lies a l'ouverture au public.
3. Une premiere cible cloud avec externalisation maximale.
4. Une seconde cible cloud avec minimum de modification de code.
5. Les pistes de rationalisation.
6. Un budget previsionnel simplifie coherent avec l'enveloppe sur 4 ans.
7. Les mesures de securite prioritaires.
8. Une conclusion argumentee.

---

---

# Solution : Rapport d'audit - TrashTrack

---

## 1. Analyse du contexte

### Contexte metier

La collectivite souhaite faire evoluer TrashTrack d'un outil interne de gestion des tournees de collecte vers un service numerique public permettant aux citoyens de signaler des incidents et de consulter les horaires de passage. Le passage de 20 agents a potentiellement 2 000 000 d'interactions citoyennes par mois constitue un saut de dimension majeur.

### Role de l'application

TrashTrack remplit deux fonctions :

- Fonction interne : planification des tournees, suivi GPS des vehicules, gestion des incidents internes, rapports d'activite.
- Fonction publique (cible) : signalement citoyen (photo + GPS), consultation des horaires, suivi de signalement, statistiques locales.

### Acteurs

| Acteur | Usage |
|---|---|
| Agents de collecte | Suivi terrain, incidents |
| Direction proprete urbaine | Pilotage, rapports |
| Equipes techniques | Exploitation |
| Citoyens / associations | Signalement, consultation |
| Services partenaires | Integration future |

### Architecture initiale

L'application releve d'une architecture **monolithique** : l'application Java Spring Boot regroupe dans un meme deploiement la logique metier, le rendu web (Thymeleaf), les API REST et les acces aux donnees. Le stockage des photos est externalise sur un NFS local, mais sans redondance.

### Principaux constats

| Constat | Besoin formule |
|---|---|
| Architecture monolithique Java stateful | Ameliorer la scalabilite pour un usage public |
| Stockage NFS local non redondant | Migrer les photos vers un stockage objet scalable et fiable |
| Absence de cache | Introduire un cache pour les donnees frequemment consultees (horaires, circuits) |
| Supervision inexistante | Mettre en place une observabilite applicative |
| Deploiements manuels SSH | Industrialiser les deploiements |
| Sauvegardes sur bande sans test de restauration | Securiser la reprise avec des sauvegardes testees |
| RGPD : photos geolocalise avec personnes potentielles | Mettre en place une politique de retention et d'acces aux donnees conforme |
| Infrastructure physique locale unique | Migrer vers un hebergement cloud resilient |

---

## 2. Analyse des besoins

### Besoins actuels

- Securiser l'infrastructure (point unique de defaillance).
- Fiabiliser les sauvegardes et tester les restaurations.
- Migrer le stockage des photos vers un support redondant.
- Industrialiser les deploiements.
- Renforcer la supervision applicative.

### Besoins futurs

- Absorber 2 000 000 interactions/mois avec des pics saisonniers.
- Exposer le service aux citoyens via Internet de facon securisee.
- Permettre le telechargement et l'affichage de photos de signalement.
- Garantir la disponibilite et les temps de reponse pour les usagers mobiles.
- Assurer la conformite RGPD sur les donnees citoyennes.
- Preparer une eventuelle integration avec des services partenaires.

### Contraintes

| Contrainte | Impact |
|---|---|
| Budget 120 000€ sur 4 ans (~2 500€/mois) | Necessite une solution economique |
| Equipe technique 1-2 personnes | Favorise les services managés |
| Stockage des photos (RGPD, volume) | Stockage objet avec gestion des droits d'acces |
| Application Java sans refonte souhaitee | Limiter les modifications du code |
| Service public numerique | Disponibilite et securite importantes |
| Seuil d'alerte a 3 200€/mois | Cadre budgetaire strict |

---

## 3. Etude n°1 - Cible avec externalisation maximale

### Type d'architecture cible

**Architecture modulaire conteneurisee** : l'application Java est conteneurisee et deployee sur un cluster Kubernetes managé. Le stockage des photos est migre vers un stockage objet managé. Un cache managé absorbe les requetes frequentes sur les horaires et circuits.

### Nature de la migration

**Replatform** : le code Java Spring Boot est conserve, mais l'application est conteneurisee. Le NFS est remplace par un stockage objet (appel du SDK S3 ou changement de configuration du chemin de stockage - effort minimal). Le cache est introduit au niveau de la configuration sans modifier la logique metier.

### Services managés retenus

| Service | Justification |
|---|---|
| Kubernetes managé cluster de base | Orchestration, scaling automatique, HA des pods |
| 2 worker nodes VM 4 vCPU / 16 Go | Execution de l'application Java conteneurisee |
| BDD PostgreSQL managee HA | Resilience et disponibilite de la base centrale |
| Stockage objet standard (1 To) | Remplacement du NFS pour les photos de signalement |
| Cache managé Redis | Mise en cache des horaires et circuits (donnees statiques frequentes) |
| Load balancer managé | Repartition de la charge |
| WAF managé | Protection contre les attaques web |
| Pare-feu managé | Filtrage reseau perimetrique |
| Supervision avancee | Observabilite applicative complete |
| Registre de conteneurs | Stockage des images Docker |
| Coffre-fort de secrets | Credentials, cles d'acces au stockage objet |
| IAM / federation d'identites | Controle des acces |
| Bastion d'administration | Acces securise |
| Certificats managés | HTTPS |
| Sauvegardes managees (1 To) | Donnees et medias |

### Budget Etude 1

| Ressource | Mensuel |
|---|---|
| Kubernetes managé | 480€ |
| 2 worker nodes VM 4 vCPU | 360€ |
| BDD PostgreSQL HA | 1 450€ |
| Stockage objet 1 To (1 000 Go x 0,03€) | 30€ |
| Cache managé | 160€ |
| Load balancer | 90€ |
| WAF | 210€ |
| Pare-feu | 160€ |
| Supervision avancee | 390€ |
| Registre conteneurs | 60€ |
| Coffre secrets | 75€ |
| IAM | 120€ |
| Bastion | 95€ |
| Certificats x2 | 50€ |
| Sauvegardes 1 To | 50€ |
| **Total mensuel** | **3 780€** |
| **Total 48 mois** | **181 440€** |

Ce montant depasse l'enveloppe de 120 000€ sur 4 ans. Une rationalisation s'impose : supprimer le cluster K8s au profit de VMs avec Docker Swarm, et opter pour une BDD taille moyenne plutot que HA.

**Version rationalisee Etude 1 :**

| Ressource | Mensuel |
|---|---|
| 2 VMs Linux 4 vCPU / 16 Go (app + Docker) | 360€ |
| BDD PostgreSQL taille moyenne | 850€ |
| Stockage objet 1 To | 30€ |
| Cache managé | 160€ |
| Load balancer | 90€ |
| WAF | 210€ |
| Pare-feu | 160€ |
| Supervision avancee | 390€ |
| Registre conteneurs | 60€ |
| Coffre secrets | 75€ |
| IAM | 120€ |
| Bastion | 95€ |
| Certificats x2 | 50€ |
| Sauvegardes 800 Go | 40€ |
| **Total mensuel** | **2 690€** |
| **Total 48 mois** | **129 120€** |

Ce montant reste dans l'enveloppe de 120 000€ si on exclut les premiers mois de setup. Il respecte le seuil de 3 200€/mois.

---

## 4. Etude n°2 - Cible avec minimum de modification de code

### Type d'architecture cible

**Architecture monolithique** Java Spring Boot hebergee sur VMs cloud, avec remplacement du stockage NFS par un stockage objet (modification de la configuration du chemin de fichier, pas du code metier) et migration de la base vers un service managé.

### Nature de la migration

**Rehost** (lift and shift) complete par un leger **Replatform** pour la base de donnees et le stockage objet. Le code Java n'est pas modifie. Le NFS est remplace par un service de stockage objet accede via un point de montage compatible (protocole FUSE ou SDK deja integre dans Spring Boot via configuration).

### Traitement des sessions avec etat

Les sessions sont gerees via le sticky sessions du load balancer. Si l'application Spring Boot utilise Spring Session, la migration vers Redis peut se faire via configuration (`application.properties`) sans modifier le code. Cette option est presentee comme amelioration optionnelle.

### Services retenus

| Service | Justification |
|---|---|
| VM Linux 4 vCPU / 16 Go (production) | Hebergement de l'application Java |
| VM Linux 2 vCPU / 8 Go (preprod/test) | Environnement de test separe |
| BDD PostgreSQL managee taille moyenne | Externalisation et fiabilisation de la base |
| Stockage objet standard (1 To) | Remplacement du NFS local par un stockage scalable |
| Load balancer (sticky sessions) | Repartition et gestion de l'etat serveur |
| WAF | Protection Internet |
| Pare-feu | Filtrage reseau |
| Supervision standard | Alertes de base |
| Bastion | Acces securise aux VMs |
| Coffre secrets | Credentials |
| Certificats x1 | HTTPS |
| Sauvegardes 800 Go | Protection des donnees |

### Budget Etude 2

| Ressource | Mensuel |
|---|---|
| VM Linux 4 vCPU / 16 Go | 180€ |
| VM Linux 2 vCPU / 8 Go | 95€ |
| BDD PostgreSQL taille moyenne | 850€ |
| Stockage objet 1 To | 30€ |
| Load balancer | 90€ |
| WAF | 210€ |
| Pare-feu | 160€ |
| Supervision standard | 220€ |
| Bastion | 95€ |
| Coffre secrets | 75€ |
| Certificats x1 | 25€ |
| Sauvegardes 800 Go | 40€ |
| **Total mensuel** | **2 070€** |
| **Total 48 mois** | **99 360€** |

Budget largement dans l'enveloppe. La marge disponible (~20 000€) peut absorber des evolutions.

---

## 5. Rationalisation et couts

- Le poste BDD est le plus significatif : choisir entre taille moyenne (850€) et HA (1 450€) selon l'exigence de disponibilite.
- Stocker les photos sur le stockage objet standard (0,03€/Go) plutot que sur SSD (0,14€/Go) : economie importante sur un volume de 800 Go a 1 To.
- La supervision avancee (390€) peut etre remplacee par la supervision standard (220€) en phase initiale.
- Planifier des politiques de retention des photos (RGPD : duree de conservation limitee) pour maitriser la croissance du stockage.

---

## 6. Securite cloud

### Risques prioritaires

| Risque | Mesure |
|---|---|
| Donnees citoyennes (photos, geolocalisation) | Chiffrement au repos, acces restreint, politique de retention RGPD |
| Attaques sur l'interface de signalement citoyen | WAF, rate limiting, captcha sur les formulaires publics |
| Acces non autorise aux donnees internes | IAM, segregation reseau entre interface publique et back-office interne |
| Exposition des photos de signalement | URLs temporaires signees (presigned URLs) plutot que URLs publiques permanentes |
| Incident de disponibilite lors d'un pic saisonnier | Sauvegardes, monitoring avec alertes, dimensionnement adapte |
| Perte de donnees | Sauvegardes managees testees regulierement |

### Mesures RGPD specifiques

- Les photos de signalement peuvent contenir des personnes identifiables ou des plaques d'immatriculation : mise en place d'une politique de retention (suppression automatique apres resolution du signalement + delai legal).
- Les citoyens doivent etre informes de la collecte de leur geolocalisation (mentions legales, consentement si requis).
- Journalisation des acces aux donnees citoyennes.

---

## 7. Conclusion d'audit

### Comparaison des deux trajectoires

| Critere | Etude 1 - Replatform (Modulaire conteneurisee) | Etude 2 - Rehost (Monolithique sur VMs) |
|---|---|---|
| Architecture initiale | Monolithique Java | Monolithique Java |
| Architecture cible | Modulaire conteneurisee | Monolithique sur VMs cloud |
| Migration | Replatform | Rehost |
| Budget mensuel | ~2 690€ | ~2 070€ |
| Scalabilite | Bonne (conteneurs, cache) | Limitee (VMs) |
| Externalisation exploitation | Forte | Partielle |
| Modification du code | Configuration uniquement | Aucune |
| Vision long terme | Bonne | Limitee |

### Recommandation

La strategie recommandee est de commencer par le **Rehost (Etude 2)** pour ouvrir rapidement le service au public dans les limites budgetaires, puis d'evoluer vers le **Replatform (Etude 1)** apres stabilisation.

Points de vigilance specifiques a TrashTrack :

- Le volume de photos (800 Go, croissance constante) necessite une migration rapide du NFS vers le stockage objet, independamment du scenario retenu.
- La conformite RGPD sur les signalements citoyens est un prerequis non negotiable avant l'ouverture publique.
- Les pics saisonniers (printemps, ete) doivent etre anticipes dans la strategie de dimensionnement.

- Architecture initiale : **monolithique** Java Spring Boot.
- Architecture cible (palier 1) : **monolithique** sur VMs cloud.
- Migration recommandee (palier 1) : **Rehost**.
- Architecture cible (palier 2) : **modulaire conteneurisee**.
- Migration a terme : **Replatform**.
