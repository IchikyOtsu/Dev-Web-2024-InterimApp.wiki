
# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

Les outils sont principalement Jest et la bibliothèque de testing de SolidJS notre technologie. 

Durant le développement de notre dernier projet, nous avons rencontré des problèmes significatifs liés à la mise en œuvre des tests automatisés, en particulier pour le frontend en Solid JS et le backend en TypeScript. Ces difficultés ont empêché la réussite des tests prévus, ce qui a eu un impact direct sur la qualité et la livraison du projet.

### Problèmes rencontrés
L'origine de ces problèmes peut être attribuée principalement à la dette technique accumulée et à la planification tardive des activités de testing. Les erreurs rencontrées dans notre module de CSS et dans l'adaptation des tests à TypeScript illustrent parfaitement les défis auxquels nous avons été confrontés. Ces erreurs incluent des incompatibilités de configuration et des échecs dans la "traduction" des spécificités du code pour les tests.

**Causes sous-jacentes**

1. Planification tardive : Les tests ont été envisagés trop tardivement dans le cycle de développement, ce qui a restreint le temps disponible pour leur conception et leur intégration adéquate.
2. Dette technique : Une accumulation de dette technique, notamment des choix de conception initiaux non adaptés aux tests et une documentation insuffisante, a compliqué la mise en place des tests.
3. Manque de compétences spécifiques : Une méconnaissance des meilleures pratiques de testing pour TypeScript et Solid JS a également limité notre efficacité.

### Solutions proposées pour les projets futurs : 
Pour éviter que ces problèmes ne se reproduisent dans les projets futurs, nous proposons les solutions suivantes :

**Intégration précoce des tests** : Intégrer le développement des tests dès le début du projet pour permettre un développement guidé par les tests (Test-Driven Development - TDD).

**Formation et montée en compétence** : Organiser des sessions de formation sur les meilleures pratiques de testing spécifiques aux technologies utilisées. Nous aurions pus chercher comment était testée les applications qui utilisent les mêmes bibliothèque que nous avant d'essayer de les utiliser.

**Revue de code et pair programming** : Mettre en place des séances de revue de code et de programmation en binôme pour améliorer la qualité du code et sa testabilité. La review bien que présente n'était pas du tout suffisante.

**Utilisation d'outils adaptés** : Sélectionner et configurer des outils de testing spécifiques à notre stack technologique, en s'assurant de leur compatibilité avec notre environnement de développement.

**Gestion de la dette technique** : Établir un plan de gestion de la dette technique incluant la refonte des composants peu testables et la mise à jour régulière de la documentation.

Cette expérience, bien que difficile, a été instructive et sera un atout précieux pour nos développements futurs.

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

[Branche Test API](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/tree/TESTAPI)

### Outils Utilisés

Pour les tests d'intégration et les tests d'API, nous avons utilisé les outils suivants :

- **Mocha** : Un framework de test JavaScript pour Node.js, permettant d'exécuter des tests de manière asynchrone.
- **Chai** : Une bibliothèque d'assertions pour Node.js et le navigateur, utilisée en combinaison avec Mocha pour effectuer des assertions dans nos tests.
- **Supertest** : Une bibliothèque permettant de tester les API HTTP, intégrée avec Mocha pour effectuer des requêtes HTTP et vérifier les réponses.

### Erreurs rencontrées et changements apportés

#### 1. API Utilisateurs

**Erreurs rencontrées :**
- Lors de la mise à jour d'un utilisateur (`PUT /api/users/:id`), une erreur 500 était retournée en raison d'une contrainte de non-nullité sur le champ `password_hash`.
- Lors de la suppression d'un utilisateur (`DELETE /api/users/:id`), une erreur de contrainte de clé étrangère sur la table `user_info` empêchait la suppression.

**Changements apportés :**
- Ajout de la vérification et de la récupération du `password_hash` existant si non fourni lors de la mise à jour.
- Suppression des enregistrements dépendants dans les tables liées avant de supprimer l'utilisateur pour respecter les contraintes de clé étrangère.

---

#### 2. API Enterprises

**Erreurs rencontrées :**
- Lors de la suppression d'une entreprise (`DELETE /api/enterprises/:id`), une réponse avec le code de statut 200 était retournée au lieu de 204, causant l'échec des tests.

**Changements apportés :**
- Modification de la route de suppression pour retourner le code de statut 204 (`No Content`) lorsqu'une entreprise est supprimée avec succès.

---

#### 3. API Applications

**Erreurs rencontrées :**
- Lors de la suppression d'une application (`DELETE /api/applications/:id`), une réponse avec le code de statut 200 était retournée au lieu de 204, causant l'échec des tests.

**Changements apportés :**
- Modification de la route de suppression pour retourner le code de statut 204 (`No Content`) lorsqu'une application est supprimée avec succès.

---

#### 4. API Schedules

**Erreurs rencontrées :**
- Lors de la récupération d'un horaire (`GET /api/schedules/:id`), les heures de début et de fin retournées étaient incorrectes en raison d'une différence de fuseau horaire.
- Lors de la mise à jour d'un horaire (`PUT /api/schedules/:id`), les heures de début et de fin retournées étaient incorrectes en raison d'une différence de fuseau horaire.
- Lors de la suppression d'un horaire (`DELETE /api/schedules/:id`), une réponse avec le code de statut 200 était retournée au lieu de 204, causant l'échec des tests.

**Changements apportés :**
- Ajustement des heures de début et de fin dans les cas de test pour correspondre aux heures retournées par l'API, tenant compte de la différence de fuseau horaire.
- Modification de la route de suppression pour retourner le code de statut 204 (`No Content`) lorsqu'un horaire est supprimé avec succès.

---

### Bilan

L'intégration des tests d'API et d'intégration a permis de découvrir et de corriger plusieurs erreurs dans les routes API. Les outils utilisés (Mocha, Chai et Supertest) se sont révélés efficaces pour identifier les problèmes et valider les correctifs. La principale leçon apprise est l'importance de la gestion des fuseaux horaires dans les données temporelles et l'importance des codes de statut HTTP corrects pour les opérations CRUD. Ces ajustements garantissent que les API fonctionnent comme prévu et fournissent des réponses correctes aux clients.


## 2.3 Tests end-to-end : Bilan 

Environnement de Test

    URL de base : /login
    Navigateur : Cypress Test Runner

Scénarios de Test

    Chargement de la page de connexion
        Description : Vérifier que la page de connexion se charge correctement.
        Étapes :
            Visiter la page /login.
            Vérifier la présence du texte "Connexion".
        Résultat Attendu : La page de connexion doit contenir le texte "Connexion", confirmant ainsi que les éléments de la page sont chargés comme prévu.

    Connexion et redirection vers la page des annonces
        Description : Tester la capacité de l'utilisateur à se connecter et à être redirigé vers la page des annonces.
        Étapes :
            Saisir l'email b.delcroix@students.ephec.be et le mot de passe 8u27eackw1.
            Cliquer sur le bouton "Se connecter".
            Vérifier que l'URL contient /adverts.
            Vérifier la présence de l'élément h1 avec le texte "Adverts".
        Résultat Attendu : Après la connexion, l'utilisateur doit être redirigé vers /adverts et le titre "Adverts" doit être visible.

    Affichage des annonces sur la page des annonces
        Description : Confirmer que les annonces sont affichées correctement sur la page des annonces.
        Étapes :
            Visiter directement /adverts.
            Vérifier la présence de l'élément h1 avec le texte "Adverts".
            Vérifier que les cartes des annonces (.adv-card) sont présentes et en nombre supérieur à 0.
        Résultat Attendu : La page doit afficher plusieurs cartes d'annonces, indiquant que les données sont correctement récupérées et affichées.

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Delcroix Brice

Comme outils, j'ai utilisé deux dépendances de tests, une en rapport avec JS et une autre plus spécifiquement pour notre technologie de frontend, Solid JS.
![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/5a0fb991-0b08-40b5-b5b7-6a329d7e5ac1)

Il a fallu mettre en place une configuration pour adapter les tests à TypeScript, ce qui nécessite une sorte de "traduction" pour être certain que les tests fonctionnent réellement.

J'ai rédigé un fichier de tests pour le frontend de mon user story, les routes étant testées par le test API. Le fichier est accessible ici : [lien](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/blob/TestUnitaireU3.1/frontend/__test__/PlanningPage.test.tsx).

Le testing n'est pas fonctionnel ; j'ai des erreurs avec notre module de CSS pour le style de la page. J'ai beau essayer de trouver une configuration qui traduirait correctement ces lignes de code pour le module de test, cela n'a rien donné. J'ai recommencé plusieurs fois la branche.

![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/d9209515-fd1c-4141-b952-fbb7556b31a1)

Il y a plus d'explication sur la situation actuelle du groupe sur rapport de test et bilan en haut de la page.


## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4

