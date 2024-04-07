# US2.1 : Création, modification et suppression d’annonces

## Nom correct

En tant qu'entreprise et administrateur, je veux pouvoir créer, modifier et supprimer des annonces d'offres d'emploi.

## Code unique

US2.1

## Valeur pour le client

Cette User Story permet aux entreprises de proposer des offres d'emploi aux étudiants et autres professionnels du milieu. Elle permet également à l'administrateur de supprimer ou de modifier à sa guise les offres qui ne respecteraient pas certaines règles, par exemple.

## Description textuelle claire et complète

Il s'agit d'une page où l'on peut trouver des sortes de cartes/publications pour créer des offres d'emploi qui seront ainsi répertoriées par date dans un fil d'actualité. Sur chaque carte, il y a des informations à propos du gain possible, des dates et heures de prestation, du lieu, et du nom de l'entreprise. Chaque carte peut être modifiée par l'entreprise qui l'a créée et par l'administrateur. Chaque carte peut être sélectionnée afin d'obtenir des informations supplémentaires.

## Maquette

[Détails de la maquette]

## Découpe en User Stories bien définies

Cette User Story apporte l'une des fonctionnalités principales à la plateforme, qui est de créer des offres pour les demandeurs, et de permettre aux entreprises de proposer des emplois à travers un mécanisme bien connu des réseaux sociaux : les annonces.

## Référence aux User Stories liées

- US2.2 : l'application de filtres sur les annonces peut se faire uniquement s'il y a des offres qui sont générées.
- US2.3 : la lecture de plus de détails à propos d'une offre d'emploi afin de connaître ses critères d'acceptation peut se faire uniquement après qu'elle soit créée.

## Critères d'acceptation clairs et complets

- Il doit y avoir au minimum les champs requis remplis pour pouvoir créer une annonce.
- Il faut être enregistré avec un compte entreprise ou être administrateur pour pouvoir créer, modifier ou supprimer une annonce.

## Découpe en tâches techniques

- Prérequis : Base de données des offres d'emplois ainsi que système de login.
- Endpoint API : Endpoint pour ajouter, modifier et retirer des données de la table des offres d'emplois.
- Tables de la base de données : Table des offres d'emplois
- Librairies utilisées : Jundao design pour une base solide au niveau aspect visuel.

## Complexité et durée estimée

Estimation plutôt variable mais estimée à 3-4 jours afin d'avoir cette User Story entièrement fonctionnelle avec un aspect visuel sobre et suffisant pour une première itération ainsi qu'un fonctionnement de base en lien avec la base de données.
