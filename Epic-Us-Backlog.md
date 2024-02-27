# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

* Secrétaire: [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2. EPICs

## Epic 3 : Candidature et Sélection 

**Objectif Principal :** Optimiser le processus par lequel les étudiants répondent aux offres d'emploi, de l'acceptation de l'offre à l'intégration de l'engagement dans leur planning. Cet Epic vise à simplifier et accélérer le recrutement en permettant une interaction directe et efficace entre les étudiants et les entreprises.

**Fonctionnalités Clés :**

- **Acceptation ou Refus des Offres :** Permet aux étudiants de répondre directement aux offres d'emploi en acceptant ou en refusant, selon leur intérêt et disponibilité. Le refus correspond simplement à ignorer l'offre.

- **Notifications de Statut pour les Offres Acceptées :** Fournit des notifications instantanées aux étudiants et aux entreprises sur le statut des offres acceptées, garantissant que les deux parties sont informées en temps réel.

- **Intégration des Engagements dans le Planning :** Les offres acceptées sont automatiquement intégrées dans le planning de l'étudiant, permettant une gestion efficace de leur temps et engagements.

**Valeur pour les Clients :**

- **Étudiants :** Ils bénéficient d'un moyen rapide et facile d'accepter des offres d'emploi, avec la capacité de gérer leurs engagements professionnels dans un seul endroit. Les notifications assurent qu'ils restent informés de tout changement ou mise à jour concernant leurs offres acceptées.

- **Entreprises :** Elles obtiennent une réponse rapide à leurs offres d'emploi, avec une visibilité claire sur les étudiants qui ont accepté les offres. Cela permet une planification plus efficace et une mise en œuvre rapide des projets ou des tâches temporaires.

## Epic 4 : Communication

**Objectif Principal :**
Faciliter la communication entre les étudiants, les employeurs et les intermédiaires tout au long du processus de recrutement et d'intégration, en fournissant des notifications en temps réel et des outils de messagerie intégrés.

**Fonctionnalités Clés :**

1. **Notifications de Nouveaux Shifts :** Les utilisateurs reçoivent des notifications dès qu'un nouveau shift correspondant à leur profil est disponible, ce qui leur permet de postuler rapidement et efficacement.

2. **Notifications de Validation de Shifts :** Les utilisateurs sont informés dès qu'un shift pour lequel ils ont postulé est validé par l'employeur, assurant ainsi une mise à jour instantanée de leur emploi du temps.

3. **Notifications de Nouveaux Messages :** Les utilisateurs reçoivent des notifications dès qu'ils reçoivent un nouveau message dans la fonctionnalité de chat de l'application, ce qui leur permet de répondre rapidement aux demandes ou aux questions des employeurs ou des collègues.

4. **Personnalisation des Notifications :** Les utilisateurs ont la possibilité d'activer ou de désactiver les notifications pour différents événements tels que les nouveaux shifts, les shifts validés et les nouveaux messages, afin de personnaliser leur expérience de notification selon leurs préférences.

5. **Section Dédiée aux Notifications :** Toutes les notifications sont regroupées dans une section dédiée de l'application, permettant aux utilisateurs de retrouver facilement les informations importantes concernant leurs shifts et leurs communications.

6. **Ouverture Automatique de Conversations Chat :** Une fois qu'un shift est validé par l'employeur, une conversation chat est automatiquement ouverte avec les employés concernés et l'intermédiaire ou le business, facilitant ainsi la communication et la coordination avant le début du shift.

7. **Notifications de Rappel pour les Shifts :** Les utilisateurs reçoivent une notification de rappel avant le début d'un shift pour lequel ils ont été sélectionnés, évitant ainsi les oublis et assurant une meilleure gestion de leurs engagements professionnels.

**Valeur pour les Clients :**

- **Étudiants :** Ils bénéficient d'une communication fluide et instantanée tout au long du processus de recrutement et d'intégration, ce qui leur permet de rester informés et réactifs aux changements dans leur emploi du temps et aux demandes des employeurs.

- **Employeurs :** Ils peuvent facilement communiquer avec les étudiants et les intermédiaires, garantissant ainsi une coordination efficace avant et pendant les shifts, ce qui se traduit par une meilleure planification et une exécution plus fluide des projets.


# 3. User Stories

## User Stories de l'Epic 3 : Candidature et Sélection

### US3.1 - Acceptation d'Offres par les Étudiants
- **Titre :** En tant qu'étudiant, je souhaite accepter une offre d'emploi afin d'intégrer cet engagement dans mon planning.
- **Code Unique :** US3.1
- **Valeur pour le client :** Permet aux étudiants de sélectionner facilement les opportunités professionnelles qui correspondent à leurs disponibilités et préférences.
- **Description :** L'étudiant reçoit une offre d'emploi via la plateforme et a la possibilité d'accepter l'offre directement. L'acceptation de l'offre déclenche une mise à jour de statut visible par l'entreprise et l'intégration de l'engagement dans le planning de l'étudiant.
- **Critères d'acceptation :**
  - L'étudiant peut visualiser les détails de l'offre.
  - Un bouton "Accepter l'offre" est disponible et fonctionnel.
  - L'acceptation de l'offre met à jour le statut de l'offre et notifie l'entreprise.
  - L'engagement est automatiquement intégré dans le planning de l'étudiant.

### US3.2 - Refus d'Offres par les Étudiants
- **Titre :** En tant qu'étudiant, je souhaite ignorer une offre d'emploi qui ne m'intéresse pas afin de ne pas l'intégrer dans mon planning.
- **Code Unique :** US3.2
- **Valeur pour le client :** Offre aux étudiants la flexibilité de refuser les offres qui ne correspondent pas à leurs intérêts ou disponibilités sans impact négatif.
- **Description :** L'étudiant a la possibilité d'ignorer une offre d'emploi, ce qui équivaut à un refus sans nécessité de notifier explicitement l'entreprise.
- **Critères d'acceptation :**
  - Les offres peuvent être ignorées sans action explicite de refus.
  - Ignorer une offre ne l'intègre pas dans le planning de l'étudiant.
  - Aucune notification de refus n'est envoyée à l'entreprise.

### US3.3 - Notifications de Statut pour Offres Acceptées
- **Titre :** En tant qu'étudiant, je souhaite recevoir des notifications sur le statut de mes offres acceptées pour rester informé des prochaines étapes.
- **Code Unique :** US3.3
- **Valeur pour le client :** Assure que les étudiants restent informés de l'état de leurs engagements et de toute action requise de leur part.
- **Description :** Après avoir accepté une offre, l'étudiant reçoit des notifications concernant le statut de l'offre, y compris la confirmation de l'entreprise et toute information supplémentaire nécessaire.
- **Critères d'acceptation :**
  - Les notifications sont envoyées en temps réel.
  - Les notifications fournissent des informations claires sur les prochaines étapes ou confirmations.
  - L'étudiant peut accéder à un historique des notifications reçues.

### US3.4 - Intégration des Engagements dans le Planning des Étudiants
- **Titre :** En tant qu'étudiant, je souhaite que mes engagements acceptés soient automatiquement intégrés dans mon planning.
- **Code Unique :** US3.4
- **Valeur pour le client :** Simplifie la gestion du temps et assure que les étudiants ont une vue d'ensemble claire de leurs engagements professionnels.
- **Description :** Une fois une offre acceptée, les détails de l'engagement, y compris les dates et heures de travail, sont automatiquement ajoutés au planning de l'étudiant sur la plateforme.
- **Critères d'acceptation :**
  - L'intégration dans le planning est automatique après l'acceptation de l'offre.
  - Le planning mis à jour est immédiatement visible par l'étudiant.
  - L'étudiant peut visualiser et gérer ses engagements à partir de son planning.

