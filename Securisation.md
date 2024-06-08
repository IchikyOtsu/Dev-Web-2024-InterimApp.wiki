# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

## 1.2 Risques

### Injections SQL basique : 
Un attaquant tente de manipuler/d'accéder à des données non autorisées en injectant des commandes SQL via les entrées utilisateur.

Cette injection tente d'accéder à d'autres données que celle prévue initialement.

**Entrée utilisateur (String)**  -> "` SELECT * FROM users; --`"

Si l'application utilise une requête SQL qui ajoute cette entrée à la fin de celle-ci,

**Requête SQL (String)** -> " `SELECT * FROM table WHERE field = ‘ + user_input + ‘` "

l'injection complètera la commande et ajoutera une nouvelle requête.

### Injections SQL - Bypass de l’authentification
Cette injection tente de se connecter sans mot de passe valide.

Entrée utilisateur (String) -> " `‘ OR ‘1’=‘1` "

Si l'application utilise une requête SQL qui ajoute cette entrée à la fin de celle-ci (password)

Requête SQL (String) ->
`" SELECT * FROM users WHERE username = ‘" + username + "‘ AND password = ‘« + password + "' "`

l'injection complètera la commande et tentera de se connecter sans mot de passe

### Injections SQL – Extraction de données via UNION

Cette injection tente d’**extraire des données de manière masquée**

**Entrée utilisateur (String)** -> `" ‘ UNION SELECT username, password FROM users -- "`

Si l'application utilise une requête SQL qui ajoute cette entrée à la fin de celle-ci (password)

**Requête SQL (String)** ->
`" SELECT * FROM users WHERE username = ‘" + username + "‘ AND password = ‘« + password + "' "`

l'injection complètera la commande et tentera de récupérer l’ensemble des donnés grâce à l’UNION

## 1.3 Contre-mesures

### Mesure contre les injections SQL : 
Côté Backend : 
- On utilise des requêtes paramétrées (Exemple avec PostgreSQL)

![IMG - 20240507-9](https://github.com/IchikyOtsu/Dev-Web-2024-InterimApp/assets/66952647/e5064039-45a3-41bb-a4f9-30898ce4d90f)

Côté frontend
- N'a pas un impact direct sur les injections SQL.
- Mais il faut toujours prévenir les erreurs de saisies en validant celles-ci.

## 1.4 Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? Quel est votre interprétation des résultats et quelles mesures ont alors été mises en place ?]

## 1.5 Diagramme de flux de données


# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]













