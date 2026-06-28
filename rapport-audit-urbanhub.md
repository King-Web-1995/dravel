# Rapport d'audit technique et strategie de migration cloud
## Application UrbanHub - Ville de [X]

---

## 1. Analyse du contexte

### Contexte metier

La ville souhaite ouvrir l'application UrbanHub, jusqu'ici reservee a 3-4 agents internes charges de la gestion du parc de stationnement, a l'ensemble des usagers publics : habitants, visiteurs, automobilistes et partenaires de mobilite.

Cette ouverture constitue un changement de nature profond : on passe d'un outil interne a usage restreint a un service numerique public expose sur Internet, avec une cible de 10 000 000 de visites par mois.

### Role de l'application

UrbanHub remplit actuellement deux fonctions distinctes :

- Fonction interne : suivi des equipements, gestion du parc, mise a jour des donnees d'exploitation par les agents.
- Fonction publique (cible) : consultation des zones de stationnement, recherche de places disponibles, acces aux regles par zone et horaire.

### Acteurs concernes

| Acteur | Usage |
|---|---|
| Agents techniques | Suivi, maintenance, mise a jour des donnees |
| Services metier de la ville | Pilotage, supervision |
| Equipes techniques | Exploitation du systeme |
| Usagers externes | Consultation publique des disponibilites |
| Partenaires / services tiers | Integration future de mobilite urbaine |

### Architecture initiale

L'application actuelle releve d'une architecture **monolithique** : le code PHP regroupe dans un seul bloc la logique de rendu web, la gestion des sessions, les acces aux donnees et la logique metier. Il n'existe pas de separation entre composants. L'ensemble est deploye sur une VM unique.

### Principaux constats

| Constat observe | Besoin formule |
|---|---|
| Application PHP monolithique avec etat serveur | Ameliorer la scalabilite et la capacite de montee en charge |
| Sessions gerees cote serveur avec etat | Externaliser ou partager les sessions pour permettre la repartition de charge |
| Absence de scalabilite horizontale native | Mettre en place une infrastructure elastique |
| Supervision incomplete | Renforcer l'observabilite et les alertes |
| Deploiements manuels | Industrialiser les mises en production |
| Serveur unique pour l'applicatif et la base de donnees | Supprimer les points uniques de defaillance |
| Infrastructure dimensionnee pour usage interne | Adapter l'infrastructure a une charge publique de 10 M de visites/mois |
| Preparation insuffisante a une exposition Internet | Mettre en place des mesures de securite adaptees a un service public |

---

## 2. Analyse des besoins

### Besoins actuels

- Assurer la continuite du service interne existant sans rupture.
- Corriger les limites de performance et de disponibilite de l'infrastructure.
- Securiser les acces et les donnees avant toute exposition publique.
- Industrialiser les deploiements et la supervision.

### Besoins futurs

- Absorber une charge de 10 000 000 de visites par mois avec des pics importants.
- Exposer le service sur Internet a un large public.
- Permettre une montee en charge progressive et elastique.
- Ouvrir la voie a une integration future avec d'autres services de mobilite urbaine.
- Maintenir une disponibilite et des temps de reponse compatibles avec un usage grand public.

### Contraintes

| Contrainte | Impact |
|---|---|
| Budget global de 170 000 € sur 4 ans pour l'exploitation cloud (~3 540 €/mois) | Limite le champ des solutions retenues ; toute deviation majeure doit etre justifiee |
| Equipe technique de taille reduite | Favorise les services managés qui reduisent la charge d'exploitation interne |
| Sessions cote serveur avec etat | Complexifie la scalabilite horizontale sans adaptation |
| Minimum de rupture pour les usages internes existants | La migration doit preserver la disponibilite pendant la transition |
| Hebergement chez HexaCloud Souverain | Solution contrainte au catalogue du fournisseur fictif retenu |
| Exposition Internet imposant des mesures de securite | Necessite WAF, pare-feu, HTTPS, IAM |

---

## 3. Etude n°1 - Cible avec externalisation maximale

### Principe

Cette approche vise a deleguer au maximum la maintenance et l'exploitation au fournisseur cloud. L'equipe interne se concentre sur l'application, pas sur l'infrastructure.

### Type d'architecture cible

**Architecture N-tiers conteneurisee** : l'application PHP est conteneurisee (Docker) et orchestree par Kubernetes managé. Les couches presentation, metier et donnees sont separees et hebergees sur des services managés distincts.

### Nature de la migration

**Replatform** : l'application PHP est conservee dans sa logique, mais elle est adaptee pour fonctionner dans des conteneurs. La base de donnees est migree vers un service managé HA. Les sessions sont externalisees vers un cache managé (Redis) via la configuration PHP, sans modification du code applicatif. Le CDN prend en charge les contenus statiques.

### Services managés retenus

| Service | Justification |
|---|---|
| Kubernetes managé (cluster de base) | Orchestration automatique, scaling, haute disponibilite des pods |
| 2 worker nodes VM 4 vCPU / 16 Go | Execution des conteneurs applicatifs |
| BDD PostgreSQL managee haute disponibilite | Point nevralgique du systeme, la HA reduit le risque d'indisponibilite |
| Cache managé (Redis) | Externalisation des sessions PHP pour permettre le scaling horizontal |
| CDN managé | Distribution des contenus statiques, reduction de la charge applicative |
| Load balancer managé | Repartition de la charge sur les pods K8s |
| WAF managé | Protection contre les attaques web (injection, XSS, etc.) |
| Pare-feu managé | Filtrage reseau perimetrique |
| Supervision avancee avec retention etendue | Observabilite, alertes, suivi des metriques de production |
| Registre de conteneurs prive | Stockage et deploiement securise des images Docker |
| Coffre-fort de secrets | Gestion securisee des credentials, cles API, mots de passe |
| IAM / federation d'identites | Controle des acces internes et externes |
| Bastion d'administration managé | Acces securise a l'infrastructure |
| Certificats managés (x2) | HTTPS automatique et renouvellement |
| Sauvegardes managees (500 Go) | Protection des donnees sans gestion manuelle |
| Stockage objet standard (500 Go) | Fichiers, exports, journaux |

### Reduction des responsabilites d'exploitation internes

Avec cette cible, l'equipe interne n'a plus a gerer : les mises a jour d'OS, la configuration des noeuds K8s, les sauvegardes, les certificats SSL, la supervision systeme, le patching de la base de donnees. Elle se concentre sur le deploiement de l'application et la supervision applicative.

### Justification

Le Replatform est justifie car il permet d'exploiter les benefices du cloud (scaling, HA, services managés) sans remettre en cause le code PHP existant. L'architecture N-tiers conteneurisee offre la scalabilite requise pour 10 M de visites/mois tout en restant accessible a une equipe reduite. La gestion des sessions via Redis resout le probleme de l'etat serveur sans modifier le code applicatif.

---

## 4. Etude n°2 - Cible avec minimum de modification de code

### Principe

Cette approche vise a migrer l'application avec le moins de changements possibles afin de limiter le risque et le cout de transformation a court terme.

### Type d'architecture cible

**Architecture monolithique** hebergee sur VMs cloud : l'application PHP est deployee telle quelle sur des machines virtuelles chez HexaCloud Souverain, avec ajout d'un service managé pour la base de donnees et d'un load balancer avec persistance de session.

### Nature de la migration

**Rehost** (lift and shift) complete par un leger **Replatform** pour la base de donnees : l'application PHP et son code sont deplaces sur des VMs cloud sans modification. La base de donnees locale est remplacee par un service managé pour ameliorer la fiabilite. Le load balancer est configure avec des sessions persistantes (sticky sessions) pour gerer l'etat serveur sans toucher au code.

### Traitement explicite des sessions serveur avec etat

Le mecanisme de session cote serveur constitue le principal frein a la scalabilite horizontale. Dans cette approche, deux mesures sont mises en place sans modification du code :

1. **Sticky sessions sur le load balancer** : chaque utilisateur est systematiquement dirige vers la meme instance applicative pendant sa session, ce qui preserve la coherence de l'etat serveur.
2. **Configuration PHP pour Redis** : la directive `session.save_handler = redis` et `session.save_path` dans le `php.ini` permettent d'externaliser les sessions vers un cache partage, sans modification du code applicatif. Il s'agit d'une configuration, pas d'un changement de code.

Cette solution presente une limite : la scalabilite reste contrainte par la capacite des VMs. En cas de pic extreme, l'echelle verticale (augmentation des ressources VM) reste l'option principale.

### Services retenus

| Service | Justification |
|---|---|
| VM Linux 4 vCPU / 16 Go (app principale) | Hebergement de l'application PHP sans modification |
| VM Linux 2 vCPU / 8 Go (preprod) | Environnement de test |
| BDD PostgreSQL managee taille moyenne | Fiabilite et externalisation de la gestion de la base |
| Cache managé (Redis) | Externalisation des sessions PHP via php.ini (aucun code modifie) |
| Load balancer managé | Sticky sessions + exposition securisee |
| Pare-feu managé | Protection perimetrique |
| WAF managé | Protection applicative essentielle pour une exposition Internet |
| Supervision managee standard | Alertes et metriques de base |
| Bastion d'administration | Acces securise aux VMs |
| Coffre-fort de secrets | Gestion des credentials sans hardcode |
| Certificats managés | HTTPS automatique |
| Sauvegardes managees (500 Go) | Protection des donnees |
| Stockage objet (300 Go) | Fichiers existants, exports, journaux |

### Justification

Le Rehost est justifie pour cette etude car il permet une migration rapide avec un risque applicatif minimal. La collectivite conserve son application en l'etat, reduit sa dette d'exploitation en passant sur un hebergement managé, et peut evoluer progressivement. Le cout est significativement inferieur a l'etude 1, ce qui preserves l'enveloppe budgetaire.

---

## 5. Rationalisation et couts

### Principaux postes de cout

| Poste | Etude 1 (Replatform) | Etude 2 (Rehost) |
|---|---|---|
| Infrastructure de calcul | Cluster K8s + 2 nodes = 840€ | 2 VMs = 275€ |
| Base de donnees managee | 1 450€ (HA) | 850€ (standard) |
| Cache Redis | 160€ | 160€ |
| Reseau / CDN / LB | 320€ | 90€ |
| Securite (WAF, pare-feu, IAM) | 490€ | 370€ |
| Supervision | 390€ | 220€ |
| Stockage et sauvegardes | 80€ | 60€ |
| Services transverses | 295€ | 195€ |
| **Total mensuel estime** | **4 025€** | **2 220€** |

### Pistes de rationalisation

- Commencer par la supervision standard (220€) avant de passer a la supervision avancee (390€) une fois le systeme stabilise.
- Pour l'etude 1, ne deployer que 2 nœuds K8s au lancement et ajouter un troisieme lors des periodes de forte montee en charge.
- Mutualiser le bastion d'administration entre les deux environnements (production et preprod).
- Privilegier le stockage objet (0,03€/Go) pour les fichiers statiques plutot que le stockage bloc SSD (0,14€/Go).
- Mettre en place des regles d'autoscaling pour ne pas sur-dimensionner en periode creuse.

### Arbitrages performance / disponibilite / cout

- La BDD HA (1 450€) est justifiee dans l'etude 1 car la base de donnees est le point nevralgique d'un service a 10 M visites/mois. Une interruption de la base entraine une interruption totale du service.
- Dans l'etude 2, la BDD standard (850€) est acceptable car les VMs avec sticky sessions offrent une alternative suffisante a court terme.
- Le WAF est indispensable dans les deux cas : un service public est expose aux attaques automatisees (bots, injections, DDoS applicatif).

---

## 6. Budget previsionnel

### Hypotheses de calcul

- Tarifs HexaCloud Souverain tels que fournis dans le sujet.
- Stockage : 500 Go pour l'etude 1, 300 Go pour l'etude 2.
- Sauvegardes : 500 Go a 0,05€/Go = 25€/mois.
- Certificats : 2 domaines x 25€ = 50€/mois pour l'etude 1, 1 x 25€ pour l'etude 2.
- Budget projet initial de 50 000€ non inclus dans le calcul d'exploitation.

### Etude 1 - Budget mensuel detaille

| Ressource | Prix mensuel |
|---|---|
| Kubernetes managé cluster de base | 480€ |
| VM Linux 4 vCPU x2 (worker nodes) | 360€ |
| BDD PostgreSQL managee HA | 1 450€ |
| Cache managé Redis | 160€ |
| CDN managé | 140€ |
| Load balancer managé | 90€ |
| WAF managé | 210€ |
| Pare-feu managé | 160€ |
| Supervision avancee | 390€ |
| Registre de conteneurs | 60€ |
| Coffre-fort de secrets | 75€ |
| IAM / federation d'identites | 120€ |
| Bastion d'administration | 95€ |
| Certificats managés x2 | 50€ |
| Stockage objet 500 Go | 15€ |
| Sauvegardes 500 Go | 25€ |
| **Total mensuel** | **3 880€** |
| **Total sur 48 mois** | **186 240€** |

Commentaire : Ce montant depasse legerement l'enveloppe cible de 170 000€ (soit 3 540€/mois). L'ecart de 340€/mois est justifie par la necessite d'une BDD HA et d'une supervision avancee pour un service public a 10 M visites/mois. Sans la BDD HA, le montant descend a 2 880€/mois, mais au detriment de la resilience. Il est recommande d'arbitrer entre la BDD HA et la supervision standard en phase de lancement pour rester sous le seuil de 4 500€/mois.

Version optimisee etude 1 (supervision standard + BDD HA) : 3 710€/mois, soit 178 080€ sur 4 ans. Encore legere deviation justifiable par la nature publique du service.

### Etude 2 - Budget mensuel detaille

| Ressource | Prix mensuel |
|---|---|
| VM Linux 4 vCPU / 16 Go (production) | 180€ |
| VM Linux 2 vCPU / 8 Go (preprod) | 95€ |
| BDD PostgreSQL managee taille moyenne | 850€ |
| Cache managé Redis (sessions) | 160€ |
| Load balancer managé | 90€ |
| WAF managé | 210€ |
| Pare-feu managé | 160€ |
| Supervision managee standard | 220€ |
| Bastion d'administration | 95€ |
| Coffre-fort de secrets | 75€ |
| Certificats managés x1 | 25€ |
| Stockage objet 300 Go | 9€ |
| Sauvegardes 500 Go | 25€ |
| **Total mensuel** | **2 194€** |
| **Total sur 48 mois** | **105 312€** |

Cette enveloppe laisse une marge significative par rapport aux 170 000€ disponibles, permettant d'absorber des depassements ou de financer des evolutions futures.

---

## 7. Securite cloud

### Risques prioritaires

| Risque | Mesure retenue |
|---|---|
| Acces non autorise a l'application et aux donnees | IAM, bastion d'administration, authentification renforcee |
| Attaques web (injection SQL, XSS, scraping, DDoS applicatif) | WAF managé en amont de l'application |
| Exposition des credentials en clair dans le code | Coffre-fort de secrets pour toutes les cles et mots de passe |
| Interception des echanges reseau | HTTPS obligatoire avec certificats managés |
| Perte ou corruption des donnees | Sauvegardes managees quotidiennes, procedure de restauration testee |
| Acces direct aux VMs ou aux pods sans controle | Bastion d'administration, pas d'acces SSH direct depuis Internet |
| Absence de traçabilite des acces | Journalisation centralisee de tous les acces et evenements |
| Indisponibilite du service en cas de pic ou d'incident | Load balancer, haute disponibilite BDD (etude 1), sauvegardes |

### Mesures transversales

- **Chiffrement en transit** : HTTPS sur tous les points d'entree publics.
- **Chiffrement au repos** : activation du chiffrement natif sur les volumes de BDD et de stockage.
- **Principe du moindre privilege** : chaque composant n'a acces qu'aux ressources dont il a besoin.
- **Segregation reseau** : les bases de donnees et les services internes ne sont pas exposes sur Internet.
- **Mises a jour managees** : le recours aux services managés (BDD, cache, K8s) deporte la responsabilite des patchs de securite sur le fournisseur.
- **Surveillance continue** : supervision avec alertes en temps reel sur les anomalies d'acces et de performance.

---

## 8. Conclusion d'audit

### Comparaison des deux trajectoires

| Critere | Etude 1 - Replatform (N-tiers conteneurisee) | Etude 2 - Rehost (Monolithique sur VMs) |
|---|---|---|
| Architecture initiale | Monolithique | Monolithique |
| Architecture cible | N-tiers conteneurisee | Monolithique hebergee sur VMs cloud |
| Migration | Replatform | Rehost |
| Cout mensuel estime | ~3 880€ | ~2 194€ |
| Scalabilite | Forte (K8s + autoscaling) | Limitee (scaling vertical sur VMs) |
| Externalisation exploitation | Maximale | Partielle |
| Modification du code | Aucune (conteneurisation et config) | Aucune |
| Risque de migration | Moyen (containerisation) | Faible |
| Vision long terme | Bonne (evolutivite, microservices possibles) | Limitee (dette technique conservee) |

### Recommandation globale

La **recommandation principale** est de retenir l'**Etude 2 (Rehost) comme premier palier de migration**, puis d'evoluer progressivement vers l'**Etude 1 (Replatform)** dans un second temps, une fois l'application stabilisee en production cloud et l'equipe technique formee.

Cette approche par paliers presente plusieurs avantages :

- Elle ouvre le service au public rapidement, avec un risque technique reduit.
- Elle preserve l'enveloppe budgetaire sur les deux premieres annees.
- Elle permet de valider le fonctionnement en conditions reelles avant d'investir dans la conteneurisation.
- Elle laisse le temps de preparer une transition vers K8s de facon sereine.

Si le commanditaire souhaite aller directement vers l'externalisation maximale (Etude 1), la solution reste viable mais necessite de justifier un depassement de l'ordre de 300-400€/mois par rapport a la cible, ce qui reste dans les limites du seuil d'alerte fixe a 4 500€/mois.

### Bilan

- Architecture initiale : **monolithique** PHP stateful sur infrastructure locale.
- Architecture cible retenue (palier 1) : **monolithique** hebergee sur VMs cloud avec services managés.
- Nature de la migration recommandee (palier 1) : **Rehost**.
- Architecture cible a terme (palier 2) : **N-tiers conteneurisee** sur Kubernetes managé.
- Nature de la migration a terme : **Replatform**.

### Points de vigilance

- La gestion des sessions avec etat reste un risque de scalabilite tant que l'application n'est pas refactorisee. Les sticky sessions sont un palliatif, pas une solution definitive.
- La montee en charge lors de l'ouverture publique peut etre rapide et imprevue si la communication institutionnelle genere un pic important.
- Les sauvegardes doivent etre testees en restoration reelle avant la mise en production publique.
- La securite doit etre validee par un test d'intrusion avant l'ouverture au public.
