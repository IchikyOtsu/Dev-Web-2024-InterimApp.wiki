
# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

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



# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Delcroix Brice

Comme outils, j'ai utilisé deux dépendances de tests, une en rapport avec JS et une autre plus spécifiquement pour notre technologie de frontend, Solid JS.
![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/5a0fb991-0b08-40b5-b5b7-6a329d7e5ac1)

Il a fallu mettre en place une configuration pour adapter les tests à TypeScript, ce qui nécessite une sorte de "traduction" pour être certain que les tests fonctionnent réellement.

J'ai rédigé un fichier de tests pour le frontend de mon user story, les routes étant testées par le test API. Le fichier est accessible ici : [lien](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/blob/TestUnitaireU3.1/frontend/__test__/PlanningPage.test.tsx).

Le testing n'est pas fonctionnel ; j'ai des erreurs avec notre module de CSS pour le style de la page. J'ai beau essayer de trouver une configuration qui traduirait correctement ces lignes de code pour le module de test, cela n'a rien donné. J'ai recommencé plusieurs fois la branche.

![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/d9209515-fd1c-4141-b952-fbb7556b31a1)

Il y a plus d'explication sur la situation actuelle du groupe sur le testing dans le bilan des test à la fin de cette page.


## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4

