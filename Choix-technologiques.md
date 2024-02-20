# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend
## 1.1 Justification du choix 
### Avantages de Node.js :

### Temps Réel : 
Node.js est particulièrement adapté aux applications en temps réel, ce qui peut être crucial pour la mise à jour instantanée des annonces, des réservations et des notifications.

### Événementiel et Non-bloquant : 
Node.js utilise un modèle événementiel et non bloquant, idéal pour les applications en temps réel. Cela le distingue des frameworks basés sur des modèles d'entrées-sorties bloquantes, comme ceux en Python (Django/Flask).

### Évolutivité : 
La nature non bloquante et événementielle de Node.js est bénéfique pour gérer simultanément de nombreuses connexions, ce qui peut être important dans un site où de nombreux utilisateurs interagissent en même temps.

###  JavaScript Universel :
L'utilisation du même langage (JavaScript) côté serveur et côté client peut simplifier le partage de code et la maintenance.

## Comparaison avec Python (Django/Flask) :

Node.js vs Django : Node.js peut être plus adapté aux applications en temps réel, tandis que Django offre une structure plus conventionnelle pour des applications plus standard.

Node.js vs Flask : Flask est minimaliste et simple, idéal pour des projets plus petits, tandis que Node.js offre une évolutivité importante pour des applications plus complexes.

Node.js vs Flask: La comparaison entre les 2, c'est que Node.js est plus facilement évoluable et qu'il est également plus perfomante que Flask vu que son modèle E/S n'est pas bloquante. 

Node.js possède aussi un large éventail de framework alors que Flask a moins d'option, mais prend en charge diverse extension facilitant l'ajout de fonctionnalité d'app. 

Node.js possède aussi une énorme communauté permettant d'ajouter des fonctionnalités et des améliorations à ce que tu fais.

Node.js est meilleur pour le développement d'app en temps réel ultra-rapides alors que Flask sera plus pour le developpement d'app web nécessitant pas de fonctionnalité spéciale ou d'optimisation de performances

![node-vs-python](https://github.com/siwar142001/dev3-2024/assets/72788299/4f2cb762-40b9-4ab7-865f-1cac042573ec)
![1_K4072LSacsHvm7m870BArg](https://github.com/siwar142001/dev3-2024/assets/72788299/110727da-eb52-4626-a2a3-14e620594dd5)







# 2. Backend : base de données
## 2.1 Justification du choix 
### Avantages de MongoDB :

### Base de Données NoSQL :
 MongoDB offre une flexibilité accrue avec un modèle orienté document, adapté aux applications où le schéma de données peut évoluer fréquemment.

### Modèle de Données Flexible :
 MongoDB, en tant que base de données NoSQL orientée document, offre une flexibilité adaptée à des annonces où le schéma de données peut varier d'une annonce à l'autre.

### Performances en Lecture/Écriture Rapides : 
Les performances de MongoDB sont généralement bonnes, ce qui est crucial pour un site où les utilisateurs publient fréquemment des annonces et effectuent des réservations.

### Évolutivité Horizontale : 
MongoDB est conçu pour être facilement scalable horizontalement, adapté à la gestion de grandes quantités de données.
Comparaison avec d'autres bases de données :

### MongoDB vs MySQL/PostgreSQL (SQL) : 
MongoDB est plus flexible en termes de schéma, tandis que les bases de données SQL peuvent offrir des fonctionnalités de transaction plus strictes.

### MongoDB vs Firebase (NoSQL) : 
Firebase est également NoSQL, mais intégré à une plateforme cloud, offrant des fonctionnalités de temps réel et d'authentification prêtes à l'emploi.


# 3. Frontend
## 3.1 Justification du choix 

## React :

Créé en 2013 par Facebook, React a été développé pour répondre à des problématiques de performance que rencontrait le site à l'époque. C’est un framework qui est donc léger et optimisé pour gérer un trafic très important.

### Avantages de React :

Virtual DOM : Le Virtual DOM de React permet des mises à jour d'interface plus efficaces.

Composants Réutilisables : La modularité des composants facilite la réutilisation du code, contrairement à Angular qui utilise un système de composants plus rigide.

Interface Utilisateur Dynamique : React permet de créer des interfaces utilisateur dynamiques et réactives, offrant une expérience utilisateur fluide et réactive lors de la recherche, de la visualisation et de la réservation des biens.

Composants Réutilisables : La modularité de React facilite la création de composants réutilisables, ce qui peut être utile pour des éléments d'interface communs tels que les formulaires de réservation, les listes d'annonces, etc.

### Comparaison avec Angular :

React vs Angular : React offre une courbe d'apprentissage plus douce et une plus grande flexibilité, tandis qu'Angular fournit une structure plus robuste et prédéfinie qui peut être avantageuse pour des projets plus importants avec des équipes plus grandes.

![loved](https://github.com/siwar142001/dev3-2024/assets/72788299/01db227e-004b-4a7d-966d-80e2e686da79)

Ce schéma est issue de l’étude annuelle de 2021 sur l’année 2020 par StackOverflow -plus grande communauté de développeurs au monde-, elle est miss à jour chaque année. Ici on peut voir que React est très apprécié par les développeurs qui l’utilisent. Vue.js est juste derrière et Angular un petit peu plus loin.

Les limites de ce type de sondages c’est que les courbes d’apprentissage de ces frameworks sont très différentes et que Vue.js et React sont réellement très faciles à prendre en main contrairement à Angular qui nécessite un peu plus d’efforts. On notera également qu’ils regroupent Angular et Angular.js qui n’ont rien à voir ce qui fausse également les résultats.


En résumé, le choix de Node.js, React, et MongoDB semble approprié pour un projet nécessitant une évolutivité, une réactivité, et une flexibilité significative.

