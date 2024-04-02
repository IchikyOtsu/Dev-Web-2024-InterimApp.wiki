# User Story Personnelle - Gestion des Annonces d'Offre d'Emploi (US2.1)

## Nom Correct:
En tant que recruteur, je souhaite pouvoir gérer les annonces d'offre d'emploi afin de publier, mettre à jour et retirer les annonces en toute simplicité.

## Code Unique:
US2.1

## Valeur pour le Client:
Cette user story assure aux recruteurs une plateforme facile à utiliser pour gérer leurs annonces d'emploi, améliorant ainsi leur efficacité et leur productivité dans le processus de recrutement.

## Description Textuelle Claire et Complète:
Après avoir accédé à leur tableau de bord, les recruteurs peuvent ajouter de nouvelles annonces, modifier les annonces existantes et supprimer les annonces obsolètes. La fonctionnalité doit être intuitive et fournir des options de filtrage et de recherche pour une gestion efficace des annonces.

## Maquettes:
![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/edaa9882-1cb6-407f-ac0f-b40bdbd0493d)

## Découpe en US Bien Définie:
Cette user story se concentre sur la fonctionnalité spécifique de gestion des annonces, offrant une expérience utilisateur distincte et utile.

## Références aux Autres US Liées:
- US4.2 (Système de Modération des Annonces) : Cette fonctionnalité suit logiquement la gestion des annonces, fournissant un mécanisme pour examiner et approuver les nouvelles annonces avant leur publication.
- US2.2 - Filtrage des Annonces d'Offre d'Emploi : Le filtrage des annonces d'offre d'emploi est une fonctionnalité essentielle qui complète la gestion des annonces, permettant aux utilisateurs de trouver rapidement les annonces pertinentes en fonction de leurs critères spécifiques.

## Critères d'Acceptation Clairs et Complets:
- Les recruteurs peuvent ajouter, modifier et supprimer des annonces sans difficulté.
- Les annonces sont présentées de manière claire et organisée dans le tableau de bord du recruteur.
- Un mécanisme de sauvegarde automatique est disponible pour éviter toute perte de données en cas de dysfonctionnement du système.

## Découpe en Tâches Techniques:

### Backend - Création, Modification et Suppression d'Annonces :
1. Développer une API RESTful avec Express.js permettant aux utilisateurs autorisés de créer, modifier et supprimer des annonces d'offre d'emploi.
2. Gérer les requêtes HTTP POST, PUT et DELETE pour la création, la modification et la suppression des annonces.
3. Assurer que les données des annonces sont correctement validées avant d'être enregistrées dans la base de données PostgreSQL.
4. Créer une table adverts dans PostgreSQL pour stocker les offres d'emploi, avec les champs appropriés tels que id, title, description, company, location, salary, date_posted, etc.

### Frontend - Interface Utilisateur pour la Gestion des Annonces :
1. Concevoir et développer une interface utilisateur conviviale avec SolidJS permettant aux entreprises et aux administrateurs de gérer les annonces d'offre d'emploi.
2. Fournir des formulaires intuitifs pour la création et la modification des annonces, avec des champs correspondant aux données nécessaires à l'offre d'emploi.
3. Inclure des options pour supprimer les annonces existantes avec une confirmation de l'utilisateur.
4. Assurer que l'interface utilisateur communique efficacement avec le backend via des requêtes HTTP pour réaliser les opérations CRUD (Create, Read, Update, Delete).

### Intégration Backend-Frontend :
1. Connexion du frontend au backend en utilisant les endpoints API définis.
2. Test d'intégration pour s'assurer que les données sont correctement transmises entre le frontend et le backend.
3. Gestion des erreurs de communication entre les deux parties pour assurer une expérience utilisateur fluide.
4. Sécurisation des communications en utilisant des méthodes telles que HTTPS et la gestion des tokens d'authentification.

## Complexité/Durée Estimée:
Estimation initiale de la durée : 5 jours.
Cette estimation inclut le développement front-end et back-end, ainsi que des tests initiaux pour garantir le bon fonctionnement de la gestion des annonces.
