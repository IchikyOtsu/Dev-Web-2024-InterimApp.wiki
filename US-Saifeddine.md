# User Story Personnelle - Ajout et Gestion des Profils Utilisateurs par l'Administrateur (US5.1)

## Nom Correct:
En tant qu'administrateur de la plateforme, je souhaite pouvoir créer et gérer les profils des utilisateurs afin de garantir l'exactitude des informations fournies et de faciliter l'accès pour les nouveaux utilisateurs.

## Code Unique:
US5.1

## Valeur pour le Client:
Cette user story assure aux administrateurs un contrôle total sur les profils des utilisateurs, garantissant ainsi la qualité des informations et simplifiant le processus d'accès pour tous les utilisateurs de la plateforme.

## Description Textuelle Claire et Complète:
L'administrateur aura la capacité d'accéder à une liste de profils utilisateurs existants, de consulter les informations fournies par ces utilisateurs et d'effectuer des actions telles que la création de nouveaux profils en saisissant leurs emails. Lors de la création d'un nouveau profil, un email contenant les instructions pour se connecter, ainsi que les identifiants nécessaires, sera automatiquement envoyé à l'utilisateur.

## Maquettes:

![adminpage](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/121811120/d7fb21ce-b76f-4f47-aaa4-3434db7f0016)
![nouvel util](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/121811120/d0d08ae7-ad31-44b8-94cd-5660508288a3)



## Découpe en US Bien Définie:
Cette user story se concentre sur la fonctionnalité spécifique de création et de gestion des profils utilisateurs par l'administrateur, offrant une fonctionnalité cruciale pour maintenir l'exactitude des informations et faciliter l'accès pour les nouveaux utilisateurs.

## Références aux Autres US Liées:
- US4.2 (Système de Modération des Annonces) : Cette fonctionnalité suit logiquement la gestion des annonces, fournissant un mécanisme pour examiner et approuver les nouvelles annonces avant leur publication.
- US2.2 - Filtrage des Annonces d'Offre d'Emploi : Le filtrage des annonces d'offre d'emploi est une fonctionnalité essentielle qui complète la gestion des annonces, permettant aux utilisateurs de trouver rapidement les annonces pertinentes en fonction de leurs critères spécifiques.

## Critères d'Acceptation Clairs et Complets:
- L'administrateur peut accéder à une liste complète des profils utilisateurs enregistrés sur la plateforme.
- Il peut examiner et vérifier les informations fournies par chaque utilisateur dans son profil.
- L'administrateur peut créer de nouveaux profils utilisateur en saisissant leur adresse e-mail.
- Après la création d'un nouveau profil, un email contenant les instructions de connexion est automatiquement envoyé à l'utilisateur.

## Découpe en Tâches Techniques:

### Backend - Création, Modification et Suppression d'Annonces :
1. Mettre en place des endpoints API RESTful avec Node.js et Express.js pour permettre à l'administrateur de gérer les profils utilisateurs
2. Développer des fonctionnalités permettant à l'administrateur d'accéder à la liste des profils utilisateurs et d'examiner les informations fournies.
3. Implémenter un mécanisme de création de nouveaux profils utilisateurs avec validation des données et envoi automatique d'e-mails d'instructions de connexion.

### Frontend - Interface Utilisateur pour la Gestion des Annonces :
1. Concevoir et développer une interface utilisateur administrative conviviale avec  SolidJS pour permettre à l'administrateur de gérer les profils utilisateurs.
2. Créer des vues claires pour afficher la liste des profils utilisateurs et les détails de chaque profil.
3. Intégrer des fonctionnalités de création de nouveaux profils utilisateurs avec des formulaires guidant l'administrateur tout au long du processus.

### Intégration Backend-Frontend :
1. Connecter les composants frontend aux endpoints API pour permettre à l'administrateur d'interagir avec les fonctionnalités de gestion des profils.
2. Test d'intégration pour s'assurer que les données sont correctement transmises entre le frontend et le backend.
3. Gestion des erreurs de communication entre les deux parties pour assurer une expérience utilisateur fluide.
4. Sécurisation des communications en utilisant des méthodes telles que HTTPS et la gestion des tokens d'authentification.

## Complexité/Durée Estimée:
Estimation initiale de la durée : 8 jours.
Cette estimation inclut le développement frontend et backend, ainsi que des tests approfondis pour garantir la fiabilité et la sécurité de la gestion des profils utilisateurs par l'administrateur.
