# Cours : Comment traiter un sujet de rapport d'audit technique et strategie cloud

---

## Introduction

Un rapport d'audit technique cloud n'est pas une liste de technologies. C'est une demonstration de votre capacite a raisonner : partir d'un constat observe, formuler un besoin, identifier les contraintes, comparer des solutions et justifier une recommandation.

Ce cours vous donne la methode pour traiter n'importe quel sujet de ce type, quelle que soit l'application ou le contexte.

---

## Partie 1 - Comprendre ce qu'on vous demande

Avant d'ecrire quoi que ce soit, lisez le sujet en repondant a ces cinq questions :

1. Quelle est l'application concernee et quel est son metier ?
2. Quelle est la situation actuelle (infrastructure, architecture, usage) ?
3. Quel est l'evenement declencheur (ouverture au public, croissance, securite) ?
4. Quelles sont les deux etudes attendues (le sujet en precise toujours la nature) ?
5. Quel est le budget et ses contraintes ?

Ces cinq questions delimitent le perimetre de votre reponse. Ne repondez pas a cote.

---

## Partie 2 - Les huit sections attendues dans tout rapport d'audit

Tout sujet de ce type attend les memes grandes parties. Voici leur contenu et leur logique.

---

### Section 1 - Analyse du contexte

**Objectif** : poser le cadre de la situation actuelle.

Ce que vous devez ecrire :

- Le contexte metier en 3 a 5 lignes : pourquoi l'application existe, qui l'utilise aujourd'hui, quel evenement motive l'etude.
- Le role de l'application : ce qu'elle fait aujourd'hui et ce qu'elle devra faire demain.
- Les acteurs concernes : un tableau avec le type d'acteur et son usage est toujours plus lisible qu'un paragraphe.
- Les principaux constats reformules en besoins : transformez chaque probleme observe en besoin a traiter.
- Le type d'architecture initiale nomme explicitement parmi : monolithique, n-tiers, modulaire, hexagonale, serverless, evenementielle, microservices.

**Regle cle** : le type d'architecture initiale doit toujours etre nomme explicitement. C'est un critere d'evaluation direct (C19.1).

**Comment identifier le type d'architecture initiale :**

| Signal dans le sujet | Architecture initiale probable |
|---|---|
| Application PHP ou Java en un seul bloc deploye | Monolithique |
| Separation en couches (presentation, metier, donnees) | N-tiers |
| Services independants deployes separement | Microservices |
| Fonctions executees a la demande sans serveur | Serverless |
| Communication par evenements asynchrones | Evenementielle |
| Modules internes bien separes mais deploiement unique | Modulaire |
| Coeur metier isole avec ports et adaptateurs | Hexagonale |

---

### Section 2 - Analyse des besoins

**Objectif** : distinguer les besoins actuels des besoins futurs et identifier les contraintes.

**La regle des trois colonnes :**

Pour chaque probleme observe, completez ce tableau :

| Constat observe | Besoin formule | Actuel ou futur |
|---|---|---|
| Application lente | Ameliorer les performances | Actuel |
| Serveur unique | Supprimer le point unique de defaillance | Actuel |
| 10 M visites prevues | Mettre en place la scalabilite horizontale | Futur |
| Exposition Internet | Renforcer la securite perimetrique | Futur |

**Les contraintes a identifier systematiquement :**

- Budget : quel est le montant disponible par mois et sur combien d'annees ?
- Equipe : combien de personnes techniques ? Cette information oriente vers les services managés.
- Code : peut-on modifier l'application ou non ?
- Conformite : RGPD, hebergement souverain, obligations legales ?
- Continuite : le service doit-il rester disponible pendant la migration ?

---

### Section 3 - Etude n°1 : cible avec externalisation maximale

**Objectif** : proposer une architecture qui delegue au maximum l'exploitation au fournisseur cloud.

Ce que vous devez faire :

1. Nommer explicitement le type d'architecture cible.
2. Nommer explicitement la strategie de migration (parmi les 8 R).
3. Lister les services managés retenus avec leur justification.
4. Expliquer en quoi cette cible reduit la charge interne.

**Les 8 R de la migration cloud :**

| Strategie | Principe | Quand l'utiliser |
|---|---|---|
| Retain | Conserver temporairement sans migrer | En attente d'une decision ou d'un budget |
| Relocate | Deplacer l'environnement sans modification | Migration rapide d'un hyperviseur vers le cloud |
| Rehost | Migrer l'application telle quelle sur VMs cloud | Migration rapide, minimum de changement |
| Replatform | Adapter certains composants sans refondre | Ajouter BDD managee, cache, CDN sans toucher au code |
| Refactor | Modifier une partie du code pour mieux exploiter le cloud | Modernisation ciblee d'un module |
| Rearchitect | Repenser l'architecture en profondeur | Transformation majeure vers microservices |
| Repurchase | Remplacer par une solution du marche | Remplacement par un SaaS |
| Retire | Supprimer ce qui n'est plus utile | Elimination de composants obsoletes |

**Pour une cible avec externalisation maximale, les strategies les plus adaptees sont :**

- **Replatform** : on conserve l'application mais on substitue les composants d'infrastructure par des services managés (BDD managee, cache managé, CDN, Kubernetes managé).
- **Rearchitect** : si le budget et les competences le permettent, on refond vers des microservices ou du serverless.

**Services managés a privilegier pour reduire l'exploitation interne :**

- Base de donnees managee (fini les patches, les sauvegardes manuelles, la HA a configurer).
- Cache managé (Redis) pour les sessions et les donnees frequentes.
- CDN pour les contenus statiques.
- Kubernetes managé pour l'orchestration des conteneurs.
- Supervision managee pour l'observabilite sans outil a installer.
- Sauvegardes managees.
- WAF et pare-feu managés.

---

### Section 4 - Etude n°2 : cible avec minimum de modification de code

**Objectif** : proposer une migration qui conserve le code tel quel.

Ce que vous devez faire :

1. Nommer explicitement le type d'architecture cible.
2. Nommer explicitement la strategie de migration (parmi les 8 R).
3. Traiter explicitement la question de l'etat serveur (sessions).
4. Expliquer ce qui change et ce qui ne change pas.

**Pour une cible avec minimum de code, la strategie est presque toujours :**

- **Rehost** (lift and shift) : on deplace l'application telle quelle sur des VMs cloud. Rien dans le code ne change. On peut ajouter un leger Replatform pour la base de donnees (migration vers un service managé sans toucher au code).

**La question des sessions avec etat :**

C'est un point critique souvent mentionne dans les sujets. Voici comment le traiter :

| Solution | Modification du code ? | Avantage | Limite |
|---|---|---|---|
| Sticky sessions sur le load balancer | Non (configuration LB) | Zero changement applicatif | Scalabilite limitee : un utilisateur = un serveur |
| Externalisation vers Redis via php.ini ou application.properties | Non (configuration applicative) | Sessions partagees entre instances | Necessite que le framework le supporte via config |
| Refactorisation du code de session | Oui | Solution propre et scalable | Hors perimetre "minimum de code" |

Pour un sujet demandant "minimum de modification de code", la reponse est : sticky sessions + externalisation via configuration (pas de code).

---

### Section 5 - Rationalisation et couts

**Objectif** : identifier comment optimiser le budget.

Ce que vous devez faire :

1. Identifier les trois ou quatre postes de cout les plus importants.
2. Proposer des alternatives pour chaque poste.
3. Justifier les arbitrages.

**Les postes de cout les plus frequents et leurs leviers de reduction :**

| Poste | Levier de reduction |
|---|---|
| Base de donnees | Choisir taille moyenne plutot que HA si la disponibilite n'est pas critique |
| Supervision | Commencer par la supervision standard, passer a la supervision avancee apres stabilisation |
| Infrastructure de calcul | Utiliser des VMs a la place de K8s si l'equipe n'est pas formee |
| Stockage | Privilegier le stockage objet (0,03€/Go) plutot que le stockage SSD (0,14€/Go) pour les fichiers non critiques |
| Kubernetes managé | Remplacer par des VMs avec Docker si la charge ne justifie pas l'orchestration |

---

### Section 6 - Budget previsionnel

**Objectif** : presenter un tableau chiffre coherent avec l'enveloppe disponible.

**Methode de calcul :**

1. Listez chaque service retenu avec son prix mensuel (tarifs fournis dans le sujet).
2. Faites la somme mensuelle.
3. Multipliez par 48 mois pour obtenir le total sur 4 ans.
4. Comparez avec l'enveloppe disponible.
5. Si vous depassez, justifiez ou proposez une version optimisee.

**Regles importantes :**

- Calculez toujours le budget sur 48 mois pour comparer avec l'enveloppe globale.
- Le budget projet initial (refonte, interface, recette) n'est pas dans l'enveloppe cloud. Deduisez-le d'abord.
- Si une solution depasse le seuil d'alerte, justifiez-le par les benefices concrets (reduction de la charge interne, disponibilite du service, etc.).

**Format de tableau recommande :**

| Ressource | Quantite | Prix unitaire | Total mensuel |
|---|---|---|---|
| VM Linux 4 vCPU | 2 | 180€ | 360€ |
| BDD PostgreSQL HA | 1 | 1450€ | 1450€ |
| ... | ... | ... | ... |
| **Total mensuel** | | | **XXXX€** |
| **Total 48 mois** | | | **XXXX€** |

---

### Section 7 - Securite cloud

**Objectif** : montrer que la solution protege les acces, les donnees et la continuite du service.

**Les mesures de securite incontournables pour un service expose sur Internet :**

| Mesure | Pourquoi |
|---|---|
| WAF (Web Application Firewall) | Protege contre les injections SQL, XSS, scraping, DDoS applicatif |
| HTTPS avec certificats managés | Chiffre les echanges entre l'utilisateur et le service |
| Pare-feu managé | Filtre le trafic reseau entrant et sortant |
| IAM et controle d'acces | Chaque composant n'a acces qu'a ce dont il a besoin |
| Coffre-fort de secrets | Les credentials ne doivent jamais etre en clair dans le code ou les configs deployees |
| Bastion d'administration | Les VMs et les bases ne sont jamais accessibles directement depuis Internet |
| Sauvegardes testees | Une sauvegarde non testee est une sauvegarde potentiellement inutilisable |
| Journalisation centralisee | Traçabilite de tous les acces et evenements |
| Chiffrement au repos | Volumes de BDD et de stockage chiffres |

**Si des donnees personnelles sont mentionnees dans le sujet (RGPD) :**

- Mentionnez la minimisation des donnees collectees.
- Mentionnez la politique de retention (suppression apres un delai).
- Mentionnez la journalisation des acces aux donnees personnelles.

---

### Section 8 - Conclusion d'audit

**Objectif** : comparer les deux trajectoires, formuler une recommandation globale et la justifier.

**Ce que votre conclusion doit imperativement contenir :**

1. Un tableau de comparaison des deux etudes.
2. Une recommandation claire avec la strategie principale.
3. Les benefices attendus.
4. Les points de vigilance.
5. Le rappel explicite de : architecture initiale / architecture cible / strategie de migration.

**Format recommande pour le tableau de comparaison :**

| Critere | Etude 1 | Etude 2 |
|---|---|---|
| Architecture cible | ... | ... |
| Migration | ... | ... |
| Budget mensuel | XX€ | XX€ |
| Scalabilite | ... | ... |
| Modification du code | ... | ... |
| Vision long terme | ... | ... |

**Formule de recommandation type :**

"La recommandation est de retenir [Etude X] comme premier palier, car elle [benefice 1] et [benefice 2], tout en respectant le budget de [X€/mois]. L'evolution vers [Etude Y] est envisageable a moyen terme apres [condition]."

---

## Partie 3 - Les erreurs a eviter

| Erreur | Consequence | Comment l'eviter |
|---|---|---|
| Ne pas nommer le type d'architecture | Critere C19.1 non valide | Toujours nommer explicitement parmi les familles du cours |
| Ne pas nommer la strategie de migration (8 R) | Critere non valide | Choisir parmi retain / relocate / rehost / replatform / refactor / rearchitect / repurchase / retire |
| Proposer une solution hors budget sans justification | Critere C20.2 non valide | Toujours verifier le total sur 48 mois et justifier tout depassement |
| Ignorer la question des sessions avec etat | Critere C19.1 partiel | Traiter explicitement : sticky sessions, externalisation via config |
| Lister des technologies sans les justifier | Reponse insuffisante | Pour chaque service retenu, ecrire pourquoi en une ligne |
| Confondre besoin, contrainte et solution | Analyse incoherente | Besoin = ce qu'on doit atteindre / Contrainte = ce qu'on doit respecter / Solution = ce qu'on retient |
| Proposer la meme solution pour les deux etudes | Hors sujet | Les deux etudes doivent avoir des architectures et des strategies distinctes |

---

## Partie 4 - Tableau de synthese des architectures

| Architecture | Caracteristique principale | Signal d'identification dans le sujet | Scalabilite | Complexite d'exploitation |
|---|---|---|---|---|
| Monolithique | Un seul bloc deploye | "application PHP/Java", "deploiement unique" | Faible | Faible |
| N-tiers | Couches separees (presentation / metier / donnees) | "3 couches", "frontend et backend distincts" | Moyenne | Moyenne |
| Modulaire | Modules internes bien separes, deploiement unique | "modules fonctionnels", "bien structure en interne" | Moyenne | Faible |
| Hexagonale | Coeur metier isole avec ports et adaptateurs | "independance du metier", "ports et adaptateurs" | Moyenne | Moyenne |
| Serverless | Fonctions executees a la demande | "fonctions Lambda", "sans serveur" | Tres forte | Faible |
| Evenementielle | Communication par evenements asynchrones | "files de messages", "bus d'evenements", "traitement asynchrone" | Forte | Elevee |
| Microservices | Services autonomes deployes independamment | "services independants", "deploiements decouples" | Tres forte | Elevee |

---

## Partie 5 - Checklist de relecture avant de rendre votre rapport

Avant de soumettre votre rapport, verifiez chaque point :

- Le type d'architecture initiale est nomme explicitement.
- Les besoins actuels et futurs sont distincts.
- Les contraintes (budget, equipe, code, conformite) sont identifiees.
- L'etude 1 et l'etude 2 proposent des architectures et des strategies differentes.
- Le type d'architecture cible de chaque etude est nomme explicitement.
- La strategie de migration (8 R) de chaque etude est nommee explicitement.
- La question des sessions avec etat est traitee si le sujet la mentionne.
- Un tableau budget est present pour chaque etude.
- Le total sur 48 mois est calcule et compare a l'enveloppe disponible.
- Les mesures de securite incluent au minimum : WAF, HTTPS, pare-feu, IAM, secrets, sauvegardes.
- La conclusion compare les deux etudes et formule une recommandation claire.
- La conclusion rappelle : architecture initiale / architecture cible / strategie de migration.

---

## Conclusion

La qualite d'un rapport d'audit ne se mesure pas a sa longueur. Elle se mesure a la coherence du raisonnement : chaque constat produit un besoin, chaque besoin guide une solution, chaque solution est justifiee par rapport au contexte et aux contraintes.

Une bonne copie est celle ou le correcteur comprend, pour chaque choix technique, pourquoi vous l'avez fait.
