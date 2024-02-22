# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**ExpressJS**

## 1.1 Justification du choix 

Ce framework est une surcouche de NodeJS ajoutant pas mal de nouvelles fonctionnalités ainsi que de performances à celui-ci. Il vient régler
		certains problème de redondance de NodeJS, il est plus rapide et surtout est un framework beaucoup plus minimaliste incitant à la 
                productivité. Il permet des conceptions de projets d'envergures tout en maintenant une facilité de compréhension, et il a de plus une 
                grande communauté facilitant son apprentissage. Ce framework permettrait entre autre à faciliter les requêtes à la base de données. Il 
                permettrait également de faire des routes modulaires. Il est également un très bon choix pour le long terme car celui-ci s'inscrit 
                comme PostgreSQL dans une optique de durabilité pour des sites et application web du "futur". Si on le compare à PHP et Apache, 
                ExpressJS permettrait de ne pas changer de langage de programmation pour la partie Backend et éviter le réapprentissage d'un autre 
                langage et une autre technologie complètement différentes. Malgré le fait que PHP avec Apache est considéré comme plus simple à 
                l'apprentissage il permet une moins grande flexibilité au niveau des modules exécutés. De plus un serveur Apache peut necessiter plus 
                de configuration afin d'être performant, tandis ce que ExpressJS se reposant sur NodeJS avec son fonctionnement en asynchrone permet 
                une performance accrue dans de nombreux cas. ExpressJS va permettre beaucoup de flexibilité là où PHP et Apache son privilégié pour la 
                simplicité et la stabilité.

# 2. Backend : base de données

**PostgreSQL**

## 2.1 Justification du choix 
PostgreSQL est un système de gestion de base de données relationnelle objet contrairement à MySQL qui fonctionne avec un système
		purement relationnelle, il est alors intéressant car il permettrait plus de possibilités et maniabilité. Ce framework prend en charge 
                tous les mêmes types de données que MySQL en plus des adresses réseaux géométriques, énumérées, les tableaux, les plages,... Là où 
                MySQL ne répond plus au norme ACID PostgreSQL lui y répond pleinement. Malgré sa courbe d'apprentissage plus pentue que MySQL celui-ci
		est plus performant et plus durable dans le temps pour des maintenances du projets.

# 3. Frontend

1. **SolidJS**
2. **ViteJS**

## 3.1 Justification du choix 
### Solid JS
La où React utilise un DOM Virtuel et un algorythme de comparaison pour mettre à jour le DOM, Solid JS utilise utilise des primitives afin
		de gérer les états des différents objets et utilise son compilateur pour mettre à jour. Ce qui a pour effet de ne pas devoir 
                raffraichir tout le DOM ainsi que cela ne nécessite pas de DOM Virtuel.



### Avantages principaux de Vite JS

1. **Performance améliorée** : Vite JS améliore considérablement le temps de démarrage du serveur de développement en pré-bundling les dépendances avec esbuild, qui est jusqu'à 100 fois plus rapide que les bundlers basés sur JavaScript. Cela réduit le temps d'attente pour le démarrage à froid du serveur de développement et accélère les mises à jour grâce à l'utilisation de modules ES natifs dans le navigateur.

2. **Hot Module Replacement (HMR)** : Vite offre des fonctionnalités HMR avancées, permettant aux développeurs de voir immédiatement les changements effectués dans leur application sans recharger la page entière. Cela maintient l'état de l'application et accélère le cycle de développement.

3. **Prise en charge étendue des langages et des cadres** : Vite prend en charge une variété de langages et de frameworks dès le départ, y compris Vue, React, Preact et Vanilla JS ainsi que **SolidJS**. Il est également facile de configurer et d'étendre grâce à `vite.config.js` ou `vite.config.ts`.

4. **Facilité de démarrage** : Créer un nouveau projet avec Vite est simple grâce à sa CLI, qui permet de scaffold un projet avec des templates pris en charge tels que Vue, React, et bien d'autres.

5. **Optimisation pour la production** : Bien que Vite tire parti des modules ES natifs pour le développement, il utilise Rollup pour les builds de production, assurant ainsi des bundles optimisés, le tree shaking, et le lazy loading pour de meilleures performances en production.

6. **Configuration flexible** : Vite permet une grande flexibilité dans la configuration de notre projet, en offrant la possibilité d'étendre la configuration par défaut pour répondre aux besoins spécifiques de notre application.


# 4. Autres choix
Aucun
