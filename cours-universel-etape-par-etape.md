# Cours universel - Traiter un rapport d'audit technique cloud etape par etape

---

## Avant de commencer : lire le sujet avec methode

Ne commencez pas a ecrire avant d'avoir relu le sujet deux fois. A la premiere lecture, reparez les informations suivantes et notez-les.

**Les 6 informations a extraire du sujet :**

1. Le nom et le domaine de l'application
2. La situation actuelle : qui l'utilise, combien ils sont, sur quelle infrastructure
3. Le changement qui motive l'etude : ouverture au public, croissance, securite
4. Le volume cible : combien d'utilisateurs ou de transactions par mois
5. Le budget : montant total, duree en annees, seuil d'alerte mensuel
6. Les deux etudes demandees : quelle contrainte pour chacune

Ces 6 points sont la base de tout votre rapport. Chaque section que vous ecrirez devra en deriver.

---

## Etape 1 - Identifier et nommer l'architecture initiale

C'est le premier element evalue. Vous devez nommer explicitement l'architecture parmi les familles suivantes.

**Monolithique** : l'application est deployee en un seul bloc. Tout est dans un seul code : le rendu web, la logique metier, les acces aux donnees. C'est le cas le plus frequent dans les sujets. Signal dans le sujet : "application PHP", "application Java Spring Boot", "deploiement unique", "couplage fort entre les composants".

**N-tiers** : l'application est organisee en couches separees (presentation, logique metier, acces aux donnees). Signal dans le sujet : "couches separees", "frontend distinct du backend", "separation entre rendu et logique metier".

**Modulaire** : l'application est deployee en un seul bloc mais organisee en modules internes bien separes. Signal dans le sujet : "modules fonctionnels", "bien structure en interne", "separation des responsabilites dans le code".

**Hexagonale** : le coeur metier est isole par des ports et des adaptateurs. Signal dans le sujet : "independance de la logique metier", "ports et adaptateurs", "domaine metier protege des dependances techniques".

**Microservices** : les services sont autonomes, deployes et scalables independamment. Signal dans le sujet : "services independants", "deploiements decouples", "API entre chaque service".

**Serverless** : les fonctions sont executees a la demande. Signal dans le sujet : "fonctions Lambda", "execution sans serveur", "facturation a la requete".

**Evenementielle** : les composants communiquent par messages asynchrones. Signal dans le sujet : "file de messages", "bus d'evenements", "traitement asynchrone".

**Ce qu'il faut ecrire dans le rapport :**

"L'application actuelle releve d'une architecture [type] : [une phrase expliquant pourquoi, en s'appuyant sur des elements du sujet]."

---

## Etape 2 - Transformer les constats en besoins

Un constat est un fait observe. Un besoin est ce qu'il faut atteindre pour corriger ce fait. Ne confondez pas les deux.

**Methode :**

Pour chaque probleme mentionne dans le sujet, posez-vous la question : "qu'est-ce que ce probleme m'oblige a faire ?"

Exemples de transformations :

Le sujet dit "sessions gerees cote serveur avec etat". Le besoin est : "permettre la scalabilite horizontale en traitant la problematique de l'etat serveur".

Le sujet dit "deploiements manuels via SSH". Le besoin est : "industrialiser les deploiements pour reduire les risques d'erreur et gagner en traçabilite".

Le sujet dit "supervision partielle". Le besoin est : "mettre en place une observabilite complete permettant de detecter les incidents avant qu'ils impactent les utilisateurs".

Le sujet dit "sauvegardes sur bande non testees". Le besoin est : "securiser la reprise apres incident avec des sauvegardes verifiees et des restaurations testees".

**Presentez vos constats et besoins dans un tableau :**

| Constat observe | Besoin formule |
|---|---|
| [probleme du sujet] | [ce qu'il faut faire] |

**Distinguez besoins actuels et besoins futurs :**

Les besoins actuels sont ceux qui existent deja et qui doivent etre corriges maintenant.
Les besoins futurs sont ceux qui apparaitront apres la transformation (ouverture au public, montee en charge, integration de nouveaux services).

---

## Etape 3 - Identifier les contraintes

Une contrainte n'est pas un besoin. Une contrainte limite les solutions que vous pouvez proposer.

**Les quatre types de contraintes a identifier systematiquement :**

La contrainte budgetaire : quel est le plafond mensuel disponible ? Calculez-le : (budget total - cout projet initial) / nombre de mois. Ce plafond s'applique a toutes vos propositions.

La contrainte organisationnelle : combien de personnes composent l'equipe technique ? Une equipe de 1 a 2 personnes ne peut pas gerer une infrastructure complexe. Cela oriente systematiquement vers les services managés.

La contrainte technique : l'application a-t-elle des sessions avec etat ? Peut-on modifier le code ou non ? Quelle est la dette technique ? Chaque element technique qui limite vos choix est une contrainte.

La contrainte reglementaire : y a-t-il du RGPD, une obligation de souverainete des donnees, une obligation d'hebergement en France ? Ces elements s'imposent a la solution.

---

## Etape 4 - Choisir l'architecture cible et la strategie de migration

C'est le coeur de l'exercice. Vous devez choisir deux couples architecture + strategie, un pour chaque etude.

**Rappel des 8 strategies de migration (les 8 R) :**

Retain : conserver l'application en l'etat, reporter la migration. A utiliser quand le budget ou les ressources ne permettent pas encore de migrer.

Relocate : deplacer l'environnement entier vers le cloud sans modifier l'application. A utiliser quand on change d'hyperviseur.

Rehost : migrer l'application telle quelle sur des VMs cloud. Aucune modification du code. C'est le "lift and shift". A utiliser quand la contrainte est "minimum de modification de code".

Replatform : adapter certains composants d'infrastructure sans modifier le code metier. On remplace la BDD locale par une BDD managee, on ajoute un cache managé, on deploie sur un service cloud. Le code reste intact. A utiliser quand on veut tirer parti du cloud sans refondre l'application.

Refactor : modifier une partie du code pour mieux l'adapter au cloud. A utiliser pour une modernisation ciblee d'un module ou d'une fonctionnalite.

Rearchitect : repenser l'architecture en profondeur, par exemple passer d'un monolithe a des microservices. Cout et risque eleves. A utiliser quand le budget et les competences le permettent et que la dette technique est trop importante.

Repurchase : abandonner l'application et la remplacer par une solution du marche. A utiliser quand l'application n'a plus de valeur differenciante.

Retire : supprimer un composant devenu inutile. A utiliser pour rationaliser le SI avant ou pendant la migration.

**Regles d'association aux etudes :**

Etude 1 (externalisation maximale) : choisissez Replatform si le code ne peut pas etre modifie, ou Rearchitect si la transformation profonde est possible.

Etude 2 (minimum de modification de code) : choisissez toujours Rehost, eventuellement complete d'un leger Replatform pour la BDD uniquement.

**Choix de l'architecture cible :**

Pour l'etude 1 (externalisation maximale) : l'architecture cible est en general n-tiers conteneurisee ou modulaire conteneurisee si on conteneurise l'application, ou microservices si on la refonde entierement.

Pour l'etude 2 (minimum de code) : l'architecture cible est la meme que l'architecture initiale, simplement hebergee sur VMs cloud. Si l'initiale est monolithique, la cible est monolithique sur VMs cloud.

---

## Etape 5 - Traiter la question des sessions avec etat

Si le sujet mentionne des sessions cote serveur, des "sessions stateful" ou une "dependance forte a la persistance de session", vous devez traiter ce point explicitement dans l'etude 2.

**Trois solutions, classees par niveau d'intervention :**

Solution 1 - Sticky sessions sur le load balancer : le load balancer dirige toujours le meme utilisateur vers la meme instance. Aucune modification du code ni de la configuration de l'application. Limite : la scalabilite reste contrainte, car un utilisateur est toujours lie a une seule instance.

Solution 2 - Externalisation des sessions via configuration applicative : on configure l'application pour stocker les sessions dans un cache Redis partage. Pour PHP, cela se fait dans `php.ini` (directive `session.save_handler = redis`). Pour Java Spring Boot, cela se fait dans `application.properties` (directive `spring.session.store-type=redis`). Aucune ligne de code metier n'est modifiee. Cela constitue une configuration, pas une modification du code.

Solution 3 - Refactorisation du code de session : le code est modifie pour implementer des sessions stateless (JWT). Cette option est hors perimetre de l'etude 2 "minimum de code".

**Dans l'etude 2, la reponse standard est :** sticky sessions sur le load balancer + externalisation via configuration applicative.

**Dans l'etude 1, la reponse standard est :** externalisation vers Redis via configuration, ce qui permet le scaling horizontal sans sticky sessions.

---

## Etape 6 - Selectionner et justifier les services managés

Pour chaque service que vous ajoutez dans votre proposition, ecrivez une ligne qui explique pourquoi vous l'avez choisi. Ne jamais lister un service sans justification.

**Services a inclure systematiquement dans toute proposition exposee sur Internet :**

WAF managé : toujours, car tout service expose sur Internet est cible par des attaques automatisees.

HTTPS avec certificats managés : toujours, car le chiffrement des echanges est une obligation minimale.

Pare-feu managé : toujours, car il faut separer les zones reseau (public, applicatif, base de donnees).

Bastion d'administration : toujours quand il y a des VMs, car les VMs ne doivent jamais etre accessibles directement par SSH depuis Internet.

Coffre-fort de secrets : toujours, car aucun credential ne doit apparaitre en clair dans le code ou les fichiers de configuration deployes.

Sauvegardes managees : toujours, car une sauvegarde non testee est potentiellement inutilisable.

**Services a inclure selon le contexte :**

Cache managé Redis : si l'application a des sessions avec etat, des donnees frequemment lues ou des calculs repetitifs.

CDN managé : si l'application expose des contenus statiques a une audience large et geographiquement distribuee.

BDD haute disponibilite (HA) : si le service est critique et que toute interruption de la base entraine une interruption totale du service public.

Kubernetes managé : si l'application est conteneurisee et que la charge justifie l'orchestration automatique.

Stockage objet : si l'application stocke des fichiers, des images, des exports ou des documents sur un volume NFS ou disque local.

Supervision avancee : si le service public a un SLA eleve ou si les incidents doivent etre detectes en temps reel avec retention d'historique.

---

## Etape 7 - Calculer le budget et verifier la coherence

**Methode de calcul en 5 etapes :**

Etape 7.1 : identifiez le budget total disponible (donne dans le sujet).

Etape 7.2 : deduisez le cout projet initial (refonte, interface, recette). Ce montant n'est pas disponible pour l'exploitation cloud.

Etape 7.3 : divisez par 48 mois (4 ans) pour obtenir le plafond mensuel.
Formule : plafond mensuel = (budget total - cout projet) / 48

Etape 7.4 : listez tous les services de votre proposition avec leur prix mensuel (tarifs du sujet) et faites la somme.

Etape 7.5 : comparez votre total mensuel au plafond.
- Si vous etes en dessous : mentionnez la marge disponible et expliquez comment elle peut etre utilisee.
- Si vous depassez legèrement : justifiez en expliquant pourquoi le depassement est necessaire et verifiez que vous restez sous le seuil d'alerte.
- Si vous depassez significativement : proposez une version rationalisee en supprimant ou en remplacant les services les plus couteux.

**Calcul du total sur 4 ans :**

Multipliez le total mensuel par 48. Comparez ce chiffre a l'enveloppe disponible (pas au budget total, mais au budget total moins le cout projet).

---

## Etape 8 - Rediger les mesures de securite

Ne presentez pas la securite comme une liste de technologies. Presentez-la comme une reponse a des risques identifies.

**Format recommande :**

Pour chaque risque, indiquez la mesure qui le couvre. Un tableau avec deux colonnes suffit : risque / mesure.

**Les risques a identifier systematiquement :**

Les attaques applicatives depuis Internet (injections SQL, XSS, bots) -> WAF managé.
L'acces non autorise aux donnees -> IAM, segregation reseau.
Les credentials en clair -> coffre-fort de secrets.
L'interception des echanges reseau -> HTTPS.
La perte de donnees -> sauvegardes testees.
L'acces direct aux serveurs depuis Internet -> bastion d'administration.
L'absence de traçabilite en cas d'incident -> journalisation centralisee.
Les donnees non protegees au repos -> chiffrement des volumes.

**Si le sujet mentionne des donnees personnelles (RGPD) :**

Ajoutez systematiquement ces quatre elements : politique de retention des donnees (suppression apres un delai legal), URL temporaires signees pour les fichiers sensibles, information des utilisateurs sur la collecte, journalisation des acces aux donnees personnelles.

---

## Etape 9 - Rediger la conclusion

La conclusion est la section ou vous synthetisez tout. Elle doit tenir en une page et contenir obligatoirement les elements suivants.

**Un tableau de comparaison des deux etudes** avec les colonnes : architecture initiale, architecture cible, strategie de migration, budget mensuel, budget sur 48 mois, scalabilite, externalisation, modification du code, risque, vision long terme.

**Une recommandation claire** qui designe l'une des deux etudes comme premier palier, en expliquant pourquoi en deux ou trois phrases. Mentionnez le budget, le risque technique et la valeur apportee.

**Le rappel obligatoire de trois elements :**
- Le type d'architecture initiale, nomme explicitement.
- Le type d'architecture cible retenu, nomme explicitement.
- La strategie de migration retenue parmi les 8 R, nommee explicitement.

**Les points de vigilance** : deux ou trois risques specifiques au contexte du sujet qui doivent etre surveilles lors de la mise en oeuvre.

---

## Recapitulatif de la methode

| Etape | Ce que vous faites | Ce que vous ecrivez |
|---|---|---|
| 1 | Lire le sujet et extraire les 6 informations cles | Notes preparatoires |
| 2 | Identifier et nommer l'architecture initiale | "L'application releve d'une architecture [type]" |
| 3 | Transformer les constats en besoins | Tableau constat / besoin |
| 4 | Identifier les contraintes | Tableau des contraintes et impacts |
| 5 | Choisir architecture cible et strategie 8R | "Architecture cible : [type]. Migration : [8R]." |
| 6 | Traiter les sessions avec etat si concerne | Paragraphe sticky sessions + config Redis |
| 7 | Selectionner et justifier les services managés | Tableau service / justification |
| 8 | Calculer le budget | Tableau chiffre + total sur 48 mois |
| 9 | Lister les mesures de securite | Tableau risque / mesure |
| 10 | Comparer et recommander | Tableau comparatif + recommandation + 3 rappels obligatoires |

---

## Les erreurs qui font perdre des points

Ne pas nommer le type d'architecture initiale explicitement : c'est un critere d'evaluation direct. Il ne suffit pas de le decrire, il faut le nommer parmi les familles du cours.

Ne pas nommer la strategie de migration parmi les 8 R : ecrire "on migre vers le cloud" sans preciser Rehost ou Replatform est insuffisant.

Proposer la meme architecture et la meme strategie pour les deux etudes : les deux etudes doivent etre distinctes.

Ne pas traiter la question des sessions avec etat quand elle est mentionnee dans le sujet : c'est un point technique attendu explicitement.

Presenter un budget sans le comparer a l'enveloppe disponible sur 48 mois : le calcul sur la duree totale est obligatoire.

Lister des services sans justification : chaque service doit etre accompagne d'une raison.

Confondre besoin et contrainte : un besoin est ce qu'on doit atteindre, une contrainte est ce qu'on doit respecter.

Ignorer le RGPD quand des donnees personnelles sont mentionnees dans le sujet.

---

## Lexique de reference

**Architecture monolithique** : application deployee en un seul bloc sans separation forte entre les composants.

**Architecture n-tiers** : application organisee en couches separees (presentation, metier, donnees).

**Architecture modulaire** : application organisee en modules internes bien separes mais deploiement unique.

**Architecture microservices** : services autonomes deployes et scalables independamment.

**Rehost** : migration de l'application telle quelle sur des VMs cloud, sans modification du code.

**Replatform** : migration avec adaptation de certains composants d'infrastructure (BDD managee, cache, CDN) sans modifier le code metier.

**Rearchitect** : refonte profonde de l'architecture applicative.

**Service managé** : service dont la gestion operationnelle est entierement deleguee au fournisseur cloud (mises a jour, sauvegardes, haute disponibilite).

**Scalabilite horizontale** : capacite a augmenter les performances en ajoutant des instances plutot qu'en augmentant les ressources d'une seule machine.

**Session stateful** : session dont l'etat est conserve sur le serveur. Frein a la scalabilite horizontale.

**Sticky sessions** : configuration du load balancer qui dirige toujours le meme utilisateur vers la meme instance, pour preserver l'etat serveur sans modifier le code.

**WAF** : pare-feu applicatif qui protege contre les attaques web (injection SQL, XSS, DDoS applicatif, bots).

**HA (Haute Disponibilite)** : configuration garantissant la continuite du service en cas de panne d'un composant.

**CDN** : reseau de distribution de contenus rapprochant les fichiers statiques des utilisateurs.

**IAM** : gestion des identites et des droits d'acces par composant et par utilisateur.
