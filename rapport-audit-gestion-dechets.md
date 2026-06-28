# Rapport d'audit technique et strategie de migration cloud
## Application TrashTrack - Gestion et collecte des dechets urbains

---

## 1. Analyse du contexte

### Contexte metier

La collectivite territoriale exploite l'application TrashTrack pour la gestion operationnelle de la collecte des dechets urbains. Jusqu'a present, l'application etait reservee a une vingtaine d'agents internes : planification des tournees, suivi des vehicules GPS, gestion des incidents (bacs casses, depots sauvages) et generation de rapports d'activite mensuels.

La collectivite souhaite desormais ouvrir une partie du service aux citoyens et aux associations de quartier, afin de permettre le signalement citoyen en temps reel (photo, geolocalisation), la consultation des horaires de collecte par adresse et le suivi de l'etat des signalements. Cette ouverture fait passer le volume d'utilisation de quelques dizaines d'agents a une cible de 2 000 000 d'interactions citoyennes par mois.

### Role de l'application

TrashTrack remplit deux fonctions distinctes.

La fonction interne actuelle couvre la planification des tournees par secteur et type de dechet, le suivi GPS des vehicules de collecte, la gestion des incidents signales par les agents, la generation de rapports de tonnage et d'activite, et la gestion des ressources humaines et materielles.

La fonction publique cible permettra aux citoyens de declarer un signalement avec photo et geolocalisation, de consulter les horaires de passage par adresse, de suivre l'etat de leurs signalements et d'acceder a des statistiques locales sur la production de dechets.

### Acteurs concernes

| Acteur | Usage |
|---|---|
| Agents de collecte | Suivi terrain, signalement d'incidents |
| Encadrement de la direction proprete | Pilotage, rapports d'activite |
| Equipes techniques | Exploitation et maintenance du systeme |
| Citoyens et associations de quartier | Signalement, consultation des horaires, suivi |
| Services partenaires potentiels | Integration avec d'autres services urbains |

### Type d'architecture initiale

L'application actuelle releve d'une architecture **monolithique** : l'application Java Spring Boot regroupe dans un seul deploiement la logique de planification, le rendu web par templates Thymeleaf, les API REST internes, les acces aux donnees et la gestion des sessions. Le stockage des photos de signalement repose sur un volume NFS partage local, sans redondance.

### Principaux constats

| Constat observe | Besoin formule |
|---|---|
| Application Java monolithique avec etat serveur | Adapter l'architecture pour supporter une charge publique |
| Stockage NFS local non redondant pour les photos | Migrer vers un stockage objet scalable, fiable et accessible |
| Absence de cache applicatif | Introduire un cache pour les donnees frequemment consultees |
| Supervision inexistante au niveau applicatif | Mettre en place une observabilite complete |
| Deploiements manuels via SSH sans traçabilite | Industrialiser les mises en production |
| Sauvegardes sur bande non testees | Securiser la reprise avec des sauvegardes verifiees et testees |
| Infrastructure physique locale sans redondance | Migrer vers un hebergement cloud resilient |
| Donnees citoyennes geolocalisation et photos | Mettre en conformite RGPD avant toute ouverture publique |

---

## 2. Analyse des besoins

### Besoins actuels

- Securiser l'infrastructure en eliminant le point unique de defaillance sur le serveur physique.
- Fiabiliser les sauvegardes et valider les procedures de restauration.
- Migrer le stockage NFS des photos vers un support redondant et disponible.
- Industrialiser les deploiements pour reduire les risques d'erreur.
- Renforcer la supervision pour detecter les incidents avant qu'ils impactent le service.

### Besoins futurs

- Absorber 2 000 000 d'interactions citoyennes par mois avec des pics en debut de semaine et lors des operations saisonnieres de printemps et d'ete.
- Exposer le service sur Internet de maniere securisee pour les citoyens.
- Permettre le telechargement, le stockage et l'affichage de photos de signalement a grande echelle.
- Garantir la disponibilite et les temps de reponse pour les usagers mobiles en espace public.
- Assurer la conformite RGPD sur les donnees citoyennes collectees.
- Preparer l'integration avec des services partenaires exterieurs.

### Contraintes

| Contrainte | Impact sur la solution |
|---|---|
| Budget exploitation cloud de 120 000 € sur 4 ans (~2 500 €/mois) | Necessite une solution economique, seuil d'alerte a 3 200 €/mois |
| Equipe technique de 1 a 2 personnes | Favorise les services managés pour reduire la charge d'exploitation interne |
| Volume croissant de photos (800 Go actuel, croissance continue) | Stockage objet obligatoire, politique de retention RGPD necessaire |
| Sessions cote serveur avec etat | Scalabilite horizontale contrainte sans adaptation |
| Continuite du service interne pendant la migration | La transition ne doit pas interrompre le travail des agents existants |
| Conformite RGPD sur les donnees citoyennes | Mesures de protection, retention et journalisation specifiques |

---

## 3. Etude n°1 - Cible avec externalisation maximale

### Type d'architecture cible

Architecture **modulaire conteneurisee** : l'application Java Spring Boot est conteneurisee (Docker) et deployee sur des machines virtuelles avec orchestration legere. Les composants stockage, cache et base de donnees sont externalises vers des services managés distincts. Le NFS local est remplace par un stockage objet standard.

### Nature de la migration

**Replatform** : le code Java Spring Boot est conserve sans modification de la logique metier. Les adaptations portent uniquement sur la conteneurisation de l'application et la configuration du chemin de stockage des photos (remplacement du NFS par un appel au stockage objet via le SDK ou configuration Spring). Les sessions sont externalisees vers Redis via la configuration Spring Session (fichier `application.properties`), sans modifier le code applicatif.

### Services managés retenus et justification

| Service | Justification |
|---|---|
| 2 VMs Linux 4 vCPU / 16 Go avec Docker | Hebergement de l'application Java conteneurisee, separation des instances pour la disponibilite |
| BDD PostgreSQL managee taille moyenne | Externalisation de la base de donnees centrale, gestion des mises a jour et des sauvegardes par le fournisseur |
| Stockage objet standard (1 To) | Remplacement du NFS local par un stockage scalable et accessible depuis plusieurs instances, sans limite de croissance |
| Cache managé Redis | Externalisation des sessions Spring Boot et mise en cache des donnees frequentes (horaires, circuits) |
| Load balancer managé | Repartition de la charge entre les deux instances applicatives |
| WAF managé | Protection contre les attaques applicatives sur le service citoyen expose sur Internet |
| Pare-feu managé | Filtrage reseau perimetrique entre les zones publique et privee |
| Supervision avancee avec retention etendue | Observabilite complete pour un service public, alertes en temps reel, historique des metriques |
| Registre de conteneurs prive | Stockage et deploiement securise des images Docker |
| Coffre-fort de secrets | Gestion securisee de tous les credentials, cles d'acces au stockage objet et mots de passe de BDD |
| IAM et controle d'acces | Gestion des droits par composant, principe du moindre privilege |
| Bastion d'administration | Acces securise aux VMs sans exposition SSH directe sur Internet |
| Certificats managés (x2) | HTTPS automatique sur le domaine public et le domaine agent |
| Sauvegardes managees (1 To) | Protection automatique des donnees BDD et des fichiers critiques |

### En quoi cette cible reduit la charge d'exploitation interne

Avec cette architecture, l'equipe interne de 1 a 2 personnes n'a plus a gerer les mises a jour du systeme d'exploitation, les patchs de securite de la base de donnees, la configuration manuelle des sauvegardes, le renouvellement des certificats SSL, la configuration de la haute disponibilite du cache, ni le provisionnement du stockage. Elle se concentre uniquement sur le deploiement et le suivi de l'application.

### Budget Etude 1

| Ressource | Prix mensuel |
|---|---|
| VM Linux 4 vCPU / 16 Go x 2 | 360 € |
| BDD PostgreSQL managee taille moyenne | 850 € |
| Stockage objet standard 1 To (1000 Go x 0,03 €) | 30 € |
| Cache managé Redis | 160 € |
| Load balancer managé | 90 € |
| WAF managé | 210 € |
| Pare-feu managé | 160 € |
| Supervision avancee avec retention | 390 € |
| Registre de conteneurs prive | 60 € |
| Coffre-fort de secrets | 75 € |
| IAM / federation d'identites | 120 € |
| Bastion d'administration | 95 € |
| Certificats managés x 2 | 50 € |
| Sauvegardes managees 1 To (1000 Go x 0,05 €) | 50 € |
| **Total mensuel** | **2 700 €** |
| **Total sur 48 mois** | **129 600 €** |

Ce montant respecte le seuil d'alerte de 3 200 €/mois et reste dans l'enveloppe de 120 000 € sur 4 ans avec une marge de securite permettant d'absorber une croissance du volume de stockage.

---

## 4. Etude n°2 - Cible avec minimum de modification de code

### Type d'architecture cible

Architecture **monolithique** Java Spring Boot hebergee sur VMs cloud. L'application est deployee telle quelle, sans conteneurisation ni refactorisation. Seuls le stockage des photos et la base de donnees sont migres vers des services managés.

### Nature de la migration

**Rehost** (lift and shift) complete d'un leger **Replatform** limite a la base de donnees et au stockage. Le code Java n'est pas modifie. Le NFS local est remplace par un stockage objet configure comme chemin de fichier cible dans le fichier de proprietes de l'application, ce qui constitue un changement de configuration, pas un changement de code. La base de donnees locale est migree vers un service PostgreSQL managé.

### Traitement explicite des sessions serveur avec etat

Le mecanisme de session cote serveur constitue le principal frein a la scalabilite horizontale. Dans cette etude, deux mesures sont mises en place sans modifier le code applicatif.

La premiere mesure est la configuration des sticky sessions sur le load balancer : chaque utilisateur est systematiquement redirige vers la meme instance applicative pendant toute la duree de sa session. Cette configuration est entierement realisee au niveau du load balancer, sans toucher au code.

La seconde mesure, optionnelle mais recommandee, est l'externalisation des sessions Java vers Redis via Spring Session. Cette adaptation se fait uniquement dans le fichier `application.properties` (ajout de `spring.session.store-type=redis`), sans modifier aucune classe Java. Elle permet de partager les sessions entre plusieurs instances si le service doit monter en charge.

La scalabilite reste limitee dans cette etude : en cas de pic extreme, la montee en charge verticale (augmentation des ressources de la VM) est l'option principale, completee par l'ajout d'une seconde VM avec sticky sessions.

### Services retenus et justification

| Service | Justification |
|---|---|
| VM Linux 4 vCPU / 16 Go (production) | Hebergement de l'application Java sans modification |
| VM Linux 2 vCPU / 8 Go (preprod) | Environnement de test separe de la production |
| BDD PostgreSQL managee taille moyenne | Fiabilite, sauvegardes automatiques, patchs de securite delegues |
| Stockage objet standard 1 To | Remplacement du NFS local, accessible depuis la VM via configuration |
| Load balancer managé (sticky sessions) | Repartition de la charge et gestion de l'etat serveur sans modifier le code |
| WAF managé | Protection obligatoire pour toute exposition Internet publique |
| Pare-feu managé | Filtrage reseau perimetrique |
| Supervision standard | Alertes et metriques de production |
| Bastion d'administration | Acces securise aux VMs |
| Coffre-fort de secrets | Credentials et cles d'acces securises |
| Certificats managés x 1 | HTTPS sur le domaine public |
| Sauvegardes managees 800 Go | Protection des donnees |

### Budget Etude 2

| Ressource | Prix mensuel |
|---|---|
| VM Linux 4 vCPU / 16 Go (production) | 180 € |
| VM Linux 2 vCPU / 8 Go (preprod) | 95 € |
| BDD PostgreSQL managee taille moyenne | 850 € |
| Stockage objet standard 1 To (1000 Go x 0,03 €) | 30 € |
| Load balancer managé | 90 € |
| WAF managé | 210 € |
| Pare-feu managé | 160 € |
| Supervision standard | 220 € |
| Bastion d'administration | 95 € |
| Coffre-fort de secrets | 75 € |
| Certificats managés x 1 | 25 € |
| Sauvegardes managees 800 Go (800 x 0,05 €) | 40 € |
| **Total mensuel** | **2 070 €** |
| **Total sur 48 mois** | **99 360 €** |

Ce montant est nettement inferieur au plafond de 2 500 €/mois. La marge disponible (~20 000 € sur 4 ans) peut etre utilisee pour financer des evolutions ou absorber la croissance du volume de stockage.

---

## 5. Rationalisation et couts

### Principaux postes de cout

La base de donnees managee constitue le poste le plus important dans les deux etudes (850 €/mois). Ce cout est non compressible si l'on souhaite externaliser la gestion, les sauvegardes et les mises a jour de la base.

Le second poste est la securite perimetrique (WAF + pare-feu = 370 €/mois). Ce cout est incompressible pour un service expose sur Internet.

Le troisieme poste est la supervision (220 € a 390 €/mois selon le niveau). La supervision standard suffit en phase de lancement ; la supervision avancee peut etre activee apres stabilisation.

### Pistes de rationalisation

- Privilegier le stockage objet (0,03 €/Go) plutot que le stockage bloc SSD (0,14 €/Go) pour tous les fichiers statiques et photos : sur 1 To, l'economie est de 110 €/mois.
- Definir une politique de retention des photos de signalement (suppression apres resolution + 30 jours) pour limiter la croissance du stockage dans le temps.
- Commencer avec la supervision standard (220 €) et passer a la supervision avancee (390 €) une fois les metriques de production identifies.
- Mutualiser le bastion d'administration entre la production et la preprod.
- En etude 1, ne deployer qu'une seule VM en phase initiale et ajouter la seconde lors des premiers pics identifies.

### Arbitrages performance / disponibilite / cout

Le choix de la BDD taille moyenne (850 €) plutot que HA (1 450 €) est justifie dans les deux etudes car le service citoyen de signalement tolere une courte indisponibilite. Si la collectivite souhaite un SLA superieur, la migration vers la BDD HA est envisageable a partir de la deuxieme annee, dans la marge budgetaire disponible de l'etude 2.

---

## 6. Securite cloud

### Risques prioritaires et mesures

| Risque | Mesure retenue |
|---|---|
| Attaques applicatives sur le service citoyen (injection, XSS, bots de scraping) | WAF managé en amont de l'application |
| Acces non autorise aux donnees citoyennes et aux signalements | IAM, segregation reseau, acces restreint par composant |
| Exposition des credentials en clair dans les fichiers de configuration | Coffre-fort de secrets, aucun mot de passe en clair dans le code |
| Interception des echanges entre les citoyens et le service | HTTPS obligatoire avec certificats managés et renouvellement automatique |
| Perte ou corruption de la base de donnees et des photos | Sauvegardes managees quotidiennes testees en restauration |
| Acces direct aux VMs ou a la base depuis Internet | Bastion d'administration, acces SSH uniquement via bastion |
| Absence de traçabilite des acces en cas d'incident | Journalisation centralisee de tous les acces et evenements |

### Mesures specifiques au contexte de la gestion des dechets et au RGPD

Les photos de signalement transmises par les citoyens peuvent contenir des personnes identifiables ou des vehicules avec plaques d'immatriculation. Ces donnees constituent des donnees personnelles au sens du RGPD.

Les mesures specifiques a mettre en place avant l'ouverture publique sont les suivantes :
- Politique de retention definie : suppression automatique des photos apres resolution du signalement et expiration d'un delai legal.
- Acces aux photos restreint par des URL temporaires signees plutot que des URLs publiques permanentes.
- Information claire des citoyens sur la collecte de la geolocalisation et des photos (mentions legales, consentement si necessaire).
- Journalisation des acces aux donnees citoyennes.
- Chiffrement des donnees au repos sur les volumes de BDD et de stockage objet.

---

## 7. Conclusion d'audit

### Comparaison des deux trajectoires

| Critere | Etude 1 - Replatform | Etude 2 - Rehost |
|---|---|---|
| Architecture initiale | Monolithique Java | Monolithique Java |
| Architecture cible | Modulaire conteneurisee | Monolithique sur VMs cloud |
| Strategie de migration | Replatform | Rehost |
| Budget mensuel estime | 2 700 € | 2 070 € |
| Budget sur 48 mois | 129 600 € | 99 360 € |
| Scalabilite | Bonne (conteneurs, cache Redis, LB) | Limitee (VMs, sticky sessions) |
| Externalisation exploitation | Maximale | Partielle |
| Modification du code | Aucune (configuration uniquement) | Aucune |
| Risque de migration | Moyen (conteneurisation) | Faible |
| Vision long terme | Bonne, ouverture vers microservices | Limitee, dette technique conservee |

### Recommandation globale

La recommandation est de retenir l'etude 2 (Rehost) comme premier palier de migration. Cette trajectoire permet d'ouvrir le service citoyen rapidement, avec un risque technique minimal et un budget de 2 070 €/mois bien inferieur au plafond. La marge budgetaire degagee (~430 €/mois) peut etre investie dans l'evolution progressive vers l'etude 1 a partir de la deuxieme annee, une fois l'application stabilisee en production cloud.

La migration du stockage NFS vers le stockage objet est le prerequis le plus urgent, independamment du scenario retenu, car le NFS local constitue un point de defaillance unique pour toutes les photos de signalement.

La conformite RGPD doit etre completement mise en place avant l'ouverture publique. Il ne s'agit pas d'un element optionnel mais d'un prerequis legal.

**Synthese :**

- Architecture initiale : monolithique Java Spring Boot.
- Architecture cible (palier 1) : monolithique hebergee sur VMs cloud.
- Strategie de migration recommandee (palier 1) : Rehost.
- Architecture cible (palier 2) : modulaire conteneurisee.
- Strategie de migration a terme (palier 2) : Replatform.

### Points de vigilance

- Les pics saisonniers de signalement (printemps, ete, apres vacances) doivent etre anticipes dans le dimensionnement et les regles d'alerte de supervision.
- Le volume de photos croitra lineairement avec l'adoption du service citoyen. La politique de retention RGPD est aussi un levier de maitrise du cout de stockage.
- Les sauvegardes doivent etre testees en restauration complete avant la mise en production publique.
- Un test de penetration est recommande avant l'ouverture publique du service de signalement citoyen.
