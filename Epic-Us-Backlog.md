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

## User Stories de l'Epic 4 : Communication Proxideal

### US4.1 - Notifications de Nouveaux Shifts
- **Titre :** Recevoir des notifications pour les nouveaux shifts correspondant à mon profil.
- **Code Unique :** US4.1
- **Valeur pour le client :** Permet de rester informé des nouvelles opportunités professionnelles et de postuler rapidement.
- **Description :** L'utilisateur reçoit une notification dès qu'un nouveau shift compatible avec son profil est disponible, facilitant ainsi la prise de décision et la candidature rapide.
- **Critères d'acceptation :**
  - Les notifications sont envoyées en temps réel.
  - Les détails du shift sont inclus dans la notification.
  - Un lien direct vers le shift est disponible pour une candidature rapide.

### US4.2 - Notifications de Validation de Shifts
- **Titre :** Être notifié lorsque mes candidatures sont validées par l'employeur.
- **Code Unique :** US4.2
- **Valeur pour le client :** Garantit que l'utilisateur est informé des changements dans son emploi du temps et des shifts confirmés.
- **Description :** L'utilisateur reçoit une notification dès qu'un shift pour lequel il a postulé est validé par l'employeur, lui fournissant ainsi une mise à jour en temps réel de son emploi du temps.
- **Critères d'acceptation :**
  - Les notifications sont envoyées dès que le statut du shift change.
  - Les détails du shift validé sont inclus dans la notification.
  - Les notifications sont claires et faciles à comprendre.

### US4.3 - Notifications de Nouveaux Messages
- **Titre :** Recevoir des notifications pour les nouveaux messages dans la fonction de chat.
- **Code Unique :** US4.3
- **Valeur pour le client :** Assure une communication rapide et efficace avec les employeurs et les collègues.
- **Description :** L'utilisateur reçoit une notification dès qu'il reçoit un nouveau message dans la fonction de chat de l'application, lui permettant ainsi de répondre rapidement aux demandes ou aux questions.
- **Critères d'acceptation :**
  - Les notifications sont envoyées en temps réel.
  - Les messages sont clairement identifiés dans la notification.
  - Un accès direct à la conversation est disponible depuis la notification.

### US4.4 - Personnalisation des Notifications
- **Titre :** Pouvoir activer ou désactiver les notifications selon mes préférences.
- **Code Unique :** US4.4
- **Valeur pour le client :** Offre une expérience utilisateur personnalisée et adaptée à ses besoins.
- **Description :** L'utilisateur peut choisir quels événements déclenchent des notifications et les activer ou désactiver selon ses préférences.
- **Critères d'acceptation :**
  - Une interface conviviale permet à l'utilisateur de gérer ses préférences de notification.
  - Les modifications des préférences sont prises en compte immédiatement.
  - Les différentes catégories de notification sont clairement présentées.

### US4.5 - Consultation des Notifications
- **Titre :** Accéder à toutes les notifications dans une section dédiée de l'application.
- **Code Unique :** US4.5
- **Valeur pour le client :** Permet de retrouver facilement les informations importantes concernant les shifts et les communications.
- **Description :** L'utilisateur peut consulter toutes ses notifications dans une section dédiée de l'application, offrant ainsi une vue d'ensemble de ses activités récentes.
- **Critères d'acceptation :**
  - Les notifications sont organisées de manière chronologique.
  - Un accès direct aux détails des événements associés est disponible.
  - Les notifications peuvent être marquées comme lues ou archivées.

### US4.6 - Ouverture Automatique de Conversations Chat
- **Titre :** Lancer une conversation chat automatiquement après la validation d'un shift.
- **Code Unique :** US4.6
- **Valeur pour le client :** Facilite la communication et la coordination avant le début d'un shift.
- **Description :** Une fois qu'un shift est validé, une conversation chat est automatiquement ouverte avec les employés concernés et l'intermédiaire ou le business.
- **Critères d'acceptation :**
  - La conversation chat est créée avec les participants pertinents.
  - Les utilisateurs sont notifiés de l'ouverture de la conversation.
  - Un accès direct à la conversation est disponible depuis la notification.

### US4.7 - Notifications de Rappel pour les Shifts
- **Titre :** Recevoir une notification de rappel avant le début d'un shift.
- **Code Unique :** US4.7
- **Valeur pour le client :** Évite les oublis et assure une présence ponctuelle aux engagements professionnels.
- **Description :** L'utilisateur reçoit une notification de rappel avant le début d'un shift pour lequel il a été sélectionné, l'aidant ainsi à se préparer et à être présent à temps.
- **Critères d'acceptation :**
  - La notification est envoyée à temps pour permettre une préparation adéquate.
  - Les détails du shift sont inclus dans la notification.
  - Les utilisateurs peuvent définir le moment de la notification de rappel.


