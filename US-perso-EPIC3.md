# US3.3 - Notifications de Statut pour Offres Acceptées

## Nom Correct
"En tant qu'étudiant, je souhaite recevoir des notifications sur le statut de mes offres acceptées afin de rester informé des prochaines étapes."

## Code Unique
US3.3
> **Note:** L'ordre de priorité peut être ajusté en fonction de l'importance relative des autres US dans le projet.

## Valeur pour le Client
Cette US assure que les étudiants sont constamment informés de l'évolution de leurs offres acceptées, leur permettant ainsi de mieux gérer leur emploi du temps et leurs attentes vis-à-vis des opportunités professionnelles saisies.

## Description Textuelle Claire et Complète
Après l'acceptation d'une offre d'emploi par l'étudiant via la plateforme, un système de notifications est mis en place pour informer l'étudiant des mises à jour relatives à cette offre. Ces mises à jour peuvent inclure la confirmation de l'offre par l'entreprise, des informations sur les documents à fournir, des rappels concernant les dates de début, etc. La fonctionnalité doit être intuitive et fournir des informations précises et opportunes pour aider l'étudiant à s'organiser.

## Maquettes
![image](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/5eeb2739-f39b-4dc4-98b9-fe5e1840c9b2)

## Découpe en US Bien Définie
Cette US se concentre uniquement sur le système de notifications pour les offres acceptées, un ajout fonctionnel clair et distinct qui enrichit l'expérience utilisateur sur la plateforme.

## Références aux Autres US Liées
- **US3.1 (Acceptation d'Offres par les Étudiants):** Préalable nécessaire pour que les notifications de statut soient pertinentes.
- **US3.4 (Intégration des Engagements dans le Planning des Étudiants):** Suit logiquement après la réception de notifications, car l'étudiant organisera son emploi du temps en conséquence.

## Critères d'Acceptation Clairs et Complets
1. L'étudiant reçoit une notification immédiatement après que l'entreprise a confirmé l'offre acceptée.
2. Les notifications incluent des informations claires sur les actions suivantes requises de la part de l'étudiant.
3. L'étudiant a accès à un historique des notifications pour suivre toutes les communications reçues.
4. En cas d'erreur ou d'absence de notification, un mécanisme de feedback est disponible pour l'étudiant signaler le problème.

## Découpe en Tâches Techniques
- **Prérequis:** Système d'authentification et base de données des offres d'emploi.
- **Endpoints API:** Endpoint pour récupérer le statut des offres acceptées, endpoint pour envoyer des notifications.
- **Tables de la DB:** Table des offres d'emploi, table des étudiants, table des notifications.
- **Librairies utilisées:** Bibliothèque pour gérer les notifications en temps réel (par exemple, WebSocket pour une communication en temps réel).

## Complexité/Durée Estimée
- Estimation initiale de la durée : 3 jours.
- Cette estimation inclut le développement front-end et back-end, ainsi que des tests initiaux pour s'assurer de la fiabilité des notifications.
