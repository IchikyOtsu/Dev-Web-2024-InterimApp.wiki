# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**[Technologies choisies avec justification]**

## 1.1 Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

# 2. Backend : base de données

1. **PostgreSQL**
2. **ExpressJS**

## 2.1 Justification du choix 
1. PostgreSQL est un système de gestion de base de données relationnelle objet contrairement à MySQL qui fonctionne avec un système
		purement relationnelle, il est alors intéressant car il permettrait plus de possibilités et maniabilité. Ce framework prend en charge 
                tous les mêmes types de données que MySQL en plus des adresses réseaux géométriques, énumérées, les tableaux, les plages,... Là où 
                MySQL ne répond plus au norme ACID PostgreSQL lui y répond pleinement. Malgré sa courbe d'apprentissage plus pentue que MySQL celui-ci
		est plus performant et plus durable dans le temps pour des maintenances du projets.

2. Ce framework est une surcouche de NodeJS ajoutant pas mal de nouvelles fonctionnalités ainsi que de performances à celui-ci. Il vient régler
		certains problème de redondance de NodeJS, il est plus rapide et surtout est un framework beaucoup plus minimaliste incitant à la 
                productivité. Il permet des conceptions de projets d'envergures tout en maintenant une facilité de compréhension, et il a de plus une 
                grande communauté facilitant son apprentissage. Ce framework permettrait entre autre à faciliter les requêtes à la base de données. Il 
                permettrait également de faire des routes modulaires. Il est également un très bon choix pour le long terme car celui-ci s'inscrit 
                comme PostgreSQL dans une optique de durabilité pour des sites et application web du "futur".

# 3. Frontend

1. **SolidJS**
2. **ViteJS**

## 3.1 Justification du choix 
1. La où React utilise un DOM Virtuel et un algorythme de comparaison pour mettre à jour le DOM, Solid JS utilise utilise des primitives afin
		de gérer les états des différents objets et utilise son compilateur pour mettre à jour. Ce qui a pour effet de ne pas devoir 
                raffraichir tout le DOM ainsi que cela ne nécessite pas de DOM Virtuel.

2. ViteJS permet de démarrer rapidement un serveur grâce à des modules natifs dans le navigateur. Le rechargement de la page est également très
		rapide car il utilise un rechargement à chaud, il change les éléments directement dans le DOM sans nécessité de rechargement. De
		plus cette outil est très versatile et configurable à souhait sans avoir une courbe d'apprentissage trop longue. Il utilise également
		Rollup pour les builds en production, il optimise le code et réduit la taille du bundle pour permettre une rapidité et une
		maintenance plus durable. Il supporte également Typescript ainsi que JSX et le CSS, ainsi que Sass ce qui en fait un bon choix pour
		éviter d'avoir trop de dépendances de cette technologie. Il possède également une grande croissance et énormément de plugins pour
		étendre ses fonctionnalités.

# 4. Autres choix
Aucun
