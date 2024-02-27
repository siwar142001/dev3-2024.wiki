# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend
## 1.1 Justification du choix 
### Avantages de Node.js :

### Temps Réel : 

**Besoin du Projet :** Le projet implique des mises à jour instantanées des annonces, des réservations et des notifications.

**Lien :** Node.js excelle dans les applications en temps réel, offrant une solution idéale pour la gestion instantanée des interactions, répondant ainsi directement aux besoins de mise à jour en temps réel du projet.

### Événementiel et Non-bloquant : 

**Besoin du Projet :** La plateforme doit gérer de nombreuses connexions simultanées.

**Lien :** L'architecture événementielle et non bloquante de Node.js permet une gestion efficace des connexions simultanées, offrant une performance optimale dans un environnement où de nombreux utilisateurs interagissent simultanément.

### Évolutivité : 

**Besoin du Projet :** L'évolutivité est cruciale pour une plateforme de location d'espaces avec une potentielle croissance rapide.

**Lien :** La nature non bloquante et événementielle de Node.js facilite la gestion de plusieurs connexions, assurant ainsi une évolutivité significative, une caractéristique essentielle pour la croissance anticipée de la plateforme.

###  JavaScript Universel :

**Besoin du Projet :** Simplifier le partage de code entre le côté serveur et le côté client.

**Lien :** L'utilisation de JavaScript des deux côtés (côté serveur et côté client) simplifie la maintenance et le partage de code, contribuant à une gestion plus fluide du projet dans son ensemble.

## Comparaison avec Python (Django/Flask) :

Node.js vs Django : Node.js peut être plus adapté aux applications en temps réel, tandis que Django offre une structure plus conventionnelle pour des applications plus standard.

Node.js vs Flask : Flask est minimaliste et simple, idéal pour des projets plus petits, tandis que Node.js offre une évolutivité importante pour des applications plus complexes.

Node.js vs Flask: La comparaison entre les 2, c'est que Node.js est plus facilement évoluable et qu'il est également plus perfomante que Flask vu que son modèle E/S n'est pas bloquante. 

Node.js possède aussi un large éventail de framework alors que Flask a moins d'option, mais prend en charge diverse extension facilitant l'ajout de fonctionnalité d'app. 

Node.js possède aussi une énorme communauté permettant d'ajouter des fonctionnalités et des améliorations à ce que tu fais.

Node.js est meilleur pour le développement d'app en temps réel ultra-rapides alors que Flask sera plus pour le developpement d'app web nécessitant pas de fonctionnalité spéciale ou d'optimisation de performances

![node-vs-python](https://github.com/siwar142001/dev3-2024/assets/72788299/4f2cb762-40b9-4ab7-865f-1cac042573ec)
![1_K4072LSacsHvm7m870BArg](https://github.com/siwar142001/dev3-2024/assets/72788299/110727da-eb52-4626-a2a3-14e620594dd5)


### Conclusion :

Node.js se distingue comme le choix optimal pour le backend du projet de location d'espaces, offrant une combinaison de performances en temps réel, évolutivité, et une facilité de partage de code grâce à son utilisation universelle de JavaScript. La comparaison avec d'autres technologies renforce la pertinence de Node.js pour les besoins spécifiques de la plateforme.





# 2. Backend : base de données
## 2.1 MongoDB :
### Avantages de MongoDB :

### Base de Données NoSQL et Flexibilité du Modèle de Données :

**Besoin du Projet :** Votre projet implique la gestion d'annonces pour la location d'espaces variés, avec des informations pouvant varier d'une annonce à l'autre.

**Lien :** MongoDB, en tant que base de données NoSQL, offre une flexibilité exceptionnelle avec un modèle orienté document. Cela permet une gestion aisée des différentes structures de données associées à chaque annonce sans imposer de schéma rigide, répondant ainsi parfaitement à la variabilité attendue dans les informations relatives aux espaces à louer.

### Performances en Lecture/Écriture Rapides : 

**Besoin du Projet :** La plateforme impliquera une activité fréquente de publication d'annonces et de réservations d'espaces.

**Lien :** MongoDB est reconnu pour ses performances élevées en lecture/écriture, ce qui est essentiel pour assurer une expérience utilisateur fluide sur le site. Les utilisateurs pourront publier rapidement leurs annonces, et les réservations seront traitées efficacement, garantissant une réactivité optimale de la plateforme.

### Évolutivité Horizontale : 

**Besoin du Projet :** Avec la croissance attendue de la plateforme et la gestion d'un grand nombre d'annonces et d'utilisateurs, l'évolutivité est cruciale.

**Lien :** MongoDB est conçu pour être facilement scalable horizontalement, permettant ainsi de gérer sans problème l'augmentation de la charge de données. Cette capacité d'évolutivité assure une gestion fluide même avec l'expansion du nombre d'annonces et d'utilisateurs sur la plateforme.

![image](https://github.com/siwar142001/dev3-2024/assets/72788299/e88b7bd7-c49a-4e30-90b9-b7e9fc60f154)

https://insights.stackoverflow.com/survey/2020?ref=blog.dyma.fr#technology-most-loved-dreaded-and-wanted-databases-wanted4

### Comparaison avec d'autres bases de données :

![image](https://github.com/siwar142001/dev3-2024/assets/72788299/0b30746e-ef1c-407a-a652-ff6531517fb8)

https://db-engines.com/en/ranking_trend


### MongoDB vs MySQL/PostgreSQL (SQL) : 

MongoDB est plus flexible en termes de schéma, tandis que les bases de données SQL peuvent offrir des fonctionnalités de transaction plus strictes.

**Le type de réplication autorisée : ** MySQL permet la réplication « Maître-Esclave » et « Maître-Maître ». En effet, il permet une réplication multi-source. MongoDB prend en charge la réplication et le partitionnement intégrés. De plus, MongoDB permet un processus appelé « élection automatique ». Cela  permet de configurer une base de données secondaire, qui prend automatiquement le relais en cas de panne de la base de données principale.

**Langage de requête :** PostgreSQL utilise SQL pour les requêtes, tandis que MongoDB utilise JavaScript.
**Conformité « ACID » :** MySQL est conforme à l'ACID, mais MongoDB ne l'est pas. 
**Normalisation :** Les concepts fondamentaux des SGBDR exigent que les concepteurs de bases de données éliminent la duplication des données. Les concepteurs de bases de données doivent « normaliser » les données. MongoDB est une base de données NoSQL, elle n'impose donc pas de telles restrictions.

https://devathon.com/blog/sql-vs-nosql-mysql-vs-postgresql-vs-mongodb-vs-cassandra/

### MongoDB vs Firebase (NoSQL) : 

Avant de parler des différences entre Firebase et MongoDB, commençons par les similitudes entre les deux systèmes. Les deux solutions sont des bases de données post-relationnelles avec des modèles et des schémas de données orientés documents similaires à JSON. Elles sont toutes deux conçues pour faciliter le développement d'applications et l'évolutivité horizontale. Firebase et MongoDB permettent aux développeurs de démarrer rapidement et d'itérer sur leurs structures de données au fur et à mesure de leur création. Les deux solutions séparent les données en « collections » pour une répartition facile sur des clusters de bases de données évolutifs.

**Firebase** comprend deux bases de données : Real-Time Database et Cloud Firestore, chacunes optimisées pour le développement d'applications différentes.

Real-Time Database est en réalité davantage un système de publish-subscribe (pubsub) conçu pour une absorption et un traitement rapides des données, tandis que Cloud Firestore est conçu pour le stockage et la récupération de données à long terme. Cloud Firestore fournit une interface de programmation pour récupérer des données basées sur des « références », avec une syntaxe de requête de type SQL conçue pour le traitement asynchrone.

**MongoDB** est une base de données orientée documents plus robuste connue pour ses hautes performances et sa meilleure sécurité, et présente plusieurs avantages par rapport à Firebase. Par exemple, MongoDB peut être exploité avec un logiciel classique ou en mode SaaS (à l'aide de MongoDB Atlas ou MongoDB Cloud), tandis que Firebase est purement un service de base de données cloud.

Le Langage de Requête MongoDB (ou LRM) est conçu dès le départ pour effectuer des requêtes avancées et des mises à jour sur les structures de documents de type JSON au cœur de ces deux bases de données. LRM utilise la même syntaxe JSON que les documents et API MongoDB, et permet d'assembler facilement des requêtes extrêmement puissantes et complexes manuellement ou à l’aide d’un programme.
Comparaison des performances de Firebase et de MongoDB
Firebase et MongoDB sont tous deux conçus pour fonctionner correctement à grande échelle, mais étant donné la configurabilité de MongoDB et le niveau de rendement d'Atlas, il est logique de dire que MongoDB arrive en tête en termes de performances pures. De nombreux sites tiers concluent régulièrement que MongoDB surpasse Firebase, bien que cela dépende bien sûr de vos problématiques d’espace et de votre mode d’utilisation.

Il est assez logique de voir MongoDB plus performant : il est conçu pour gérer le même type de traitement de transactions en ligne que les entrepôts relationnels de données, avec des applications en temps réel et des pipelines de données à évolution rapide.

### Quand utiliser Firebase vs MongoDB ?

En règle générale, pour créez un petit projet ou une application mobile dédiée et qu’être lié à un fournisseur cloud n’est pas un problème, Firebase est alors un excellent point de départ. Si on recherche une solution de données plus générale, des performances à grande échelle et des requêtes avancées, MongoDB saura répondre au mieux à ses besoins.


https://www.mongodb.com/fr-fr/firebase-vs-mongodb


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

![image](https://github.com/siwar142001/dev3-2024/assets/72788299/4f808d6a-9685-423f-a9de-040684e1b507)

Ce schéma est issue de l’étude annuelle par StackOverflow -plus grande communauté de développeurs au monde-, elle est miss à jour chaque année. Ici on peut voir que React est très apprécié par les développeurs qui l’utilisent. Vue.js est juste derrière et Angular un petit peu plus loin.

https://insights.stackoverflow.com/survey/2020?ref=blog.dyma.fr#most-loved-dreaded-and-wanted


Les limites de ce type de sondages c’est que les courbes d’apprentissage de ces frameworks sont très différentes et que Vue.js et React sont réellement très faciles à prendre en main contrairement à Angular qui nécessite un peu plus d’efforts. On notera également qu’ils regroupent Angular et Angular.js qui n’ont rien à voir ce qui fausse également les résultats.


En résumé, le choix de Node.js, React, et MongoDB semble approprié pour un projet nécessitant une évolutivité, une réactivité, et une flexibilité significative.

