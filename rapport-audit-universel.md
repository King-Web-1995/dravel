# Rapport d'audit technique et strategie de migration cloud
## [Nom de l'application] - [Domaine metier de la collectivite ou de l'entreprise]

---

## 1. Analyse du contexte

### Contexte metier

[Nom de l'organisation] exploite l'application [Nom de l'application], utilisee pour [finalite principale de l'application]. Jusqu'a present, l'application etait reservee a [nombre et profil des utilisateurs internes actuels]. Son usage restait interne, avec une charge faible et des exigences limitees en matiere de disponibilite et de montee en charge.

L'organisation souhaite desormais [decrire le changement : ouverture au public, croissance du nombre d'utilisateurs, exposition sur Internet, integration de nouveaux services]. Ce changement modifie profondement le contexte d'exploitation, avec une augmentation potentiellement forte du nombre d'utilisateurs simultanes, notamment lors de [decrire les periodes de pic : heures de pointe, evenements, periodes saisonnieres].

Le volume cible retenu pour l'etude est estime a [X] utilisateurs ou transactions par mois.

L'organisation souhaite conduire une etude d'audit afin d'identifier les limites de l'existant, les besoins futurs et une strategie de migration vers le cloud adaptee a ce nouveau perimetre.

### Role de l'application

[Nom de l'application] remplit deux fonctions distinctes.

La fonction actuelle couvre : [liste des fonctionnalites existantes].

La fonction cible permettra : [liste des nouvelles fonctionnalites apres ouverture ou evolution].

### Acteurs concernes

| Acteur | Usage |
|---|---|
| [Type d'acteur 1] | [Usage 1] |
| [Type d'acteur 2] | [Usage 2] |
| [Type d'acteur 3] | [Usage 3] |
| [Utilisateurs externes] | [Usage public ou partenaire] |

### Type d'architecture initiale

L'application actuelle releve d'une architecture **[monolithique / n-tiers / modulaire / hexagonale / serverless / evenementielle / microservices]** : [description en une ou deux phrases du mode de fonctionnement actuel, du langage utilise, du mode de deploiement et des caracteristiques principales de l'architecture].

### Principaux constats

| Constat observe | Besoin formule |
|---|---|
| [Constat 1 : probleme technique observe] | [Besoin 1 : ce qu'il faut resoudre] |
| [Constat 2] | [Besoin 2] |
| [Constat 3] | [Besoin 3] |
| [Constat 4] | [Besoin 4] |
| [Constat 5] | [Besoin 5] |

---

## 2. Analyse des besoins

### Besoins actuels

Les besoins actuels correspondent aux problemes que le systeme doit resoudre immediatement, independamment de l'ouverture future :

- [Besoin actuel 1 : exemple : securiser l'infrastructure en eliminant le point unique de defaillance]
- [Besoin actuel 2 : exemple : fiabiliser les sauvegardes et valider les procedures de restauration]
- [Besoin actuel 3 : exemple : industrialiser les deploiements]
- [Besoin actuel 4 : exemple : renforcer la supervision]

### Besoins futurs

Les besoins futurs correspondent aux evolutions que le systeme devra supporter apres la transformation :

- [Besoin futur 1 : exemple : absorber X millions d'interactions par mois]
- [Besoin futur 2 : exemple : exposer le service sur Internet de maniere securisee]
- [Besoin futur 3 : exemple : permettre la scalabilite horizontale]
- [Besoin futur 4 : exemple : garantir la disponibilite pour les usagers mobiles]
- [Besoin futur 5 : exemple : preparer l'integration avec des services partenaires]

### Contraintes

| Contrainte | Impact sur la solution |
|---|---|
| Budget exploitation cloud de [X €] sur [N] ans (~[X/N*12] €/mois) | Limite le perimetre des solutions retenues |
| Equipe technique de [N] personnes | Favorise les services managés pour reduire la charge d'exploitation interne |
| [Contrainte technique : exemple : sessions cote serveur avec etat] | [Impact : exemple : scalabilite horizontale contrainte sans adaptation] |
| [Contrainte metier : exemple : continuite du service interne] | [Impact : exemple : la migration ne doit pas interrompre les usages existants] |
| [Contrainte reglementaire : exemple : RGPD, souverainete] | [Impact : exemple : hebergement sur cloud souverain, mesures de conformite] |

---

## 3. Etude n°1 - Cible avec externalisation maximale

### Type d'architecture cible

Architecture **[type d'architecture cible : n-tiers conteneurisee / modulaire conteneurisee / microservices / etc.]** : [description en une phrase de la logique de cette architecture dans ce contexte].

### Nature de la migration

**[Replatform / Rearchitect]** : [explication en deux ou trois phrases de ce qui change et de ce qui est conserve. Preciser si le code est modifie ou non, quels composants sont remplaces par des services managés, et pourquoi cette strategie est choisie plutot qu'une autre].

### Services managés retenus et justification

| Service | Justification |
|---|---|
| [Service 1 : exemple : Kubernetes managé] | [Raison : exemple : orchestration automatique, scaling sans gestion des noeuds] |
| [Service 2 : exemple : BDD PostgreSQL HA managee] | [Raison : exemple : point nevralgique, HA deleguee au fournisseur] |
| [Service 3 : exemple : Cache managé Redis] | [Raison : exemple : sessions partagees et donnees frequentes en cache] |
| [Service 4 : exemple : CDN managé] | [Raison : exemple : distribution des contenus statiques, reduction de la charge] |
| [Service 5 : exemple : WAF managé] | [Raison : exemple : protection obligatoire pour tout service expose sur Internet] |
| [Service 6 : exemple : Supervision avancee] | [Raison : exemple : observabilite complete sans outil a installer] |
| [Service 7 : exemple : Coffre-fort de secrets] | [Raison : exemple : credentials securises, aucun secret en clair] |
| [Service 8 : exemple : Sauvegardes managees] | [Raison : exemple : protection automatique sans intervention manuelle] |

### Reduction de la charge d'exploitation interne

Avec cette architecture, l'equipe interne n'a plus a gerer [liste des responsabilites transferees au fournisseur cloud]. Elle se concentre uniquement sur [ce qui reste a la charge de l'equipe interne].

---

## 4. Etude n°2 - Cible avec minimum de modification de code

### Type d'architecture cible

Architecture **[monolithique / n-tiers / etc.]** hebergee sur VMs cloud : [description en une phrase].

### Nature de la migration

**Rehost** (lift and shift) complete d'un leger **Replatform** pour [les composants adaptes sans modifier le code : BDD managee, stockage objet, etc.] : [explication de ce qui change et de ce qui ne change pas. Confirmer que le code applicatif n'est pas modifie].

### Traitement des sessions serveur avec etat

[Si l'application a des sessions cote serveur, ce paragraphe est obligatoire.]

Le mecanisme de session cote serveur constitue le principal frein a la scalabilite horizontale. Dans cette etude, deux mesures sont mises en place sans modifier le code applicatif.

La premiere mesure est la configuration des **sticky sessions** sur le load balancer : chaque utilisateur est systematiquement redirige vers la meme instance applicative pendant toute la duree de sa session. Cette configuration est entierement realisee au niveau du load balancer, sans toucher au code.

La seconde mesure est l'externalisation des sessions vers Redis via la configuration applicative ([exemple : `session.save_handler = redis` dans `php.ini`, ou `spring.session.store-type=redis` dans `application.properties`]), sans modifier aucune ligne du code metier.

La scalabilite reste limitee dans cette etude : la montee en charge verticale (augmentation des ressources de la VM) est l'option principale en cas de pic.

### Services retenus et justification

| Service | Justification |
|---|---|
| [VM Linux taille adaptee : production] | Hebergement de l'application sans modification du code |
| [VM Linux taille reduite : preprod] | Environnement de test separe de la production |
| [BDD PostgreSQL managee : taille adaptee] | Fiabilite et sauvegardes automatiques, patchs delegues au fournisseur |
| [Stockage objet si applicable] | Remplacement du stockage local par un support scalable |
| [Load balancer managé] | Repartition de la charge et gestion de l'etat serveur via sticky sessions |
| [WAF managé] | Protection obligatoire pour toute exposition Internet |
| [Pare-feu managé] | Filtrage reseau perimetrique |
| [Supervision standard] | Alertes et metriques de base |
| [Bastion d'administration] | Acces securise aux VMs |
| [Coffre-fort de secrets] | Credentials et cles d'acces securises |
| [Certificats managés] | HTTPS automatique |
| [Sauvegardes managees] | Protection des donnees |

---

## 5. Rationalisation et couts

### Principaux postes de cout

[Identifier les deux ou trois postes les plus importants dans le budget, en precisant leur montant mensuel et leur poids relatif dans l'enveloppe totale.]

Le premier poste est [exemple : la base de donnees managee (X €/mois)], qui represente le composant le plus critique et dont le cout est justifie par [raison].

Le second poste est [exemple : la securite perimetrique (WAF + pare-feu = X €/mois)], incompressible pour un service expose sur Internet.

Le troisieme poste est [exemple : la supervision (X €/mois)], dont le niveau peut etre adapte selon la phase de demarrage.

### Pistes de rationalisation

- [Piste 1 : exemple : privilegier le stockage objet plutot que le stockage bloc pour les fichiers statiques]
- [Piste 2 : exemple : commencer avec la supervision standard, evoluer vers la supervision avancee apres stabilisation]
- [Piste 3 : exemple : definir une politique de retention des donnees pour limiter la croissance du stockage]
- [Piste 4 : exemple : ne deployer qu'une seule instance applicative au lancement et ajouter la seconde lors des premiers pics identifies]

### Arbitrages

[Justifier les choix effectues entre performance, disponibilite et cout. Par exemple : pourquoi avoir choisi la BDD taille moyenne plutot que HA, ou pourquoi avoir conserve la supervision standard en phase initiale.]

---

## 6. Budget previsionnel

### Hypotheses de calcul

- Tarifs [nom du fournisseur cloud] tels que fournis dans le sujet.
- Volume de stockage retenu : [X Go] pour [type de donnees].
- Sauvegardes : [X Go] a [tarif]/Go = [montant] €/mois.
- Budget projet initial de [X €] non inclus dans le calcul d'exploitation.
- Plafond mensuel disponible : ([budget total] - [cout projet]) / 48 = [montant] €/mois.

### Etude 1 - Budget mensuel

| Ressource | Prix mensuel |
|---|---|
| [Service 1] | [X €] |
| [Service 2] | [X €] |
| [Service 3] | [X €] |
| [Service 4] | [X €] |
| [Service 5] | [X €] |
| [Service 6] | [X €] |
| [Service 7] | [X €] |
| [Service 8] | [X €] |
| **Total mensuel** | **[X €]** |
| **Total sur 48 mois** | **[X €]** |

[Commenter la coherence avec l'enveloppe disponible. Si depassement, justifier ou proposer une version optimisee.]

### Etude 2 - Budget mensuel

| Ressource | Prix mensuel |
|---|---|
| [Service 1] | [X €] |
| [Service 2] | [X €] |
| [Service 3] | [X €] |
| [Service 4] | [X €] |
| [Service 5] | [X €] |
| **Total mensuel** | **[X €]** |
| **Total sur 48 mois** | **[X €]** |

[Commenter la coherence avec l'enveloppe disponible et la marge degagee.]

---

## 7. Securite cloud

### Mesures prioritaires

| Risque | Mesure retenue |
|---|---|
| Attaques applicatives sur le service expose (injection, XSS, bots) | WAF managé en amont de l'application |
| Acces non autorise aux donnees | IAM, segregation reseau, acces restreint par composant |
| Credentials en clair dans les fichiers de configuration | Coffre-fort de secrets |
| Interception des echanges reseau | HTTPS avec certificats managés et renouvellement automatique |
| Perte ou corruption des donnees | Sauvegardes managees quotidiennes testees en restauration |
| Acces direct aux VMs depuis Internet | Bastion d'administration, pas d'acces SSH direct |
| Absence de traçabilite en cas d'incident | Journalisation centralisee de tous les acces et evenements |
| Donnees non chiffrees au repos | Chiffrement des volumes BDD et de stockage objet |

[Si des donnees personnelles sont mentionnees dans le sujet, ajouter un paragraphe specifique RGPD avec : politique de retention, URL temporaires pour les fichiers sensibles, mentions legales, journalisation des acces aux donnees personnelles.]

---

## 8. Conclusion d'audit

### Comparaison des deux trajectoires

| Critere | Etude 1 | Etude 2 |
|---|---|---|
| Architecture initiale | [type] | [type] |
| Architecture cible | [type] | [type] |
| Strategie de migration | [8R choisi] | [8R choisi] |
| Budget mensuel estime | [X €] | [X €] |
| Budget sur 48 mois | [X €] | [X €] |
| Scalabilite | [forte / moyenne / limitee] | [forte / moyenne / limitee] |
| Externalisation exploitation | [maximale / partielle] | [maximale / partielle] |
| Modification du code | [aucune / configuration / partielle] | [aucune / configuration / partielle] |
| Risque de migration | [faible / moyen / eleve] | [faible / moyen / eleve] |
| Vision long terme | [bonne / moyenne / limitee] | [bonne / moyenne / limitee] |

### Recommandation globale

La recommandation est de retenir [l'etude 1 ou 2] comme premier palier de migration. Cette trajectoire permet [benefice 1] et [benefice 2], tout en respectant le budget de [X €/mois] et en limitant le risque technique a court terme. L'evolution vers [l'autre etude] est envisageable a moyen terme, une fois [condition de passage : stabilisation en production, formation de l'equipe, disponibilite budgetaire, etc.].

### Bilan

- Architecture initiale : [type nomme explicitement].
- Architecture cible (palier 1) : [type nomme explicitement].
- Strategie de migration recommandee (palier 1) : [8R nomme explicitement].
- Architecture cible a terme (palier 2) : [type nomme explicitement].
- Strategie de migration a terme (palier 2) : [8R nomme explicitement].

### Points de vigilance

- [Point de vigilance 1 specifique au contexte : exemple : les pics de charge saisonniers doivent etre anticipes dans le dimensionnement]
- [Point de vigilance 2 : exemple : les sauvegardes doivent etre testees en restauration avant la mise en production]
- [Point de vigilance 3 : exemple : un test de penetration est recommande avant l'ouverture publique]
- [Point de vigilance 4 : exemple : la conformite RGPD doit etre completement mise en place avant l'ouverture publique]
