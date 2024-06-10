# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

Les tests jouent un rôle crucial dans le développement web en garantissant la qualité, la fiabilité et la performance des applications.# 2. Tests effectués.
Il existe différent type de tests à savoir:
* Les tests unitaires qui vérifient le bon fonctionnement des plus petites unités de code, généralement des fonctions ou des méthodes individuelles.
* Les tests d'intégration qui vérifient les interactions entre plusieurs unités de code, telles que des modules ou des composants.
* Les tests E2E simulent des scénarios utilisateurs complets, vérifiant le fonctionnement de l'application du début à la fin.
## 2.1 Tests unitaires : Outils et Bilan

- l'outil de test: Jest
- le nombre de test: 4 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

l'outil de test: Postman
- le nombre de test: 3 
- la méthodologie pour le choix des valeurs d'input, 
- Le lien vers le code des tests en question[Test sur postman](https://speeding-desert-924630.postman.co/workspace/New-Team-Workspace~508a2de2-e929-420f-930b-505ceb4fa898/request/15477561-5136cba3-05cb-458d-b4f7-01d8feb6578c?action=share&creator=15477561&ctx=documentation&active-environment=15477561-ca3edde5-5f0c-4f4a-ba1b-116a76a556c5)
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les test : Aurelle
- les tableaux input/output utilisés pour construire les tests 



| Test Description                          | Input                                                                                                            | Expected Output                                                                                                 |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Status code is 201                        | None                                                                                                             | Response status code is 201                                                                                     |
| Response time is less than 200ms          | None                                                                                                             | Response time is less than 200ms                                                                                |
| Création d'espace avec champs manquant(s) | Request: POST to `http://localhost:5000/spaces` with body:                                                                 | Response status code is 400<br>Response JSON contains: `{ "success": false }`                                   |
|                                           | ```json                                                                                                          |                                                                                                                 |
|                                           | {                                                                                                                |                                                                                                                 |
|                                           |   "description": "pour cocktail et picnic",                                                                      |                                                                                                                 |
|                                           |   "proprietaire": "aurelle",                                                                                     |                                                                                                                 |
|                                           |   "dimension": 100,                                                                                              |                                                                                                                 |
|                                           |   "cathegorie": "jardin",                                                                                        |                                                                                                                 |
|                                           |   "place_assise": 50,                                                                                            |                                                                                                                 |
|                                           |   "place_debout": 100,                                                                                           |                                                                                                                 |
|                                           |   "ville": "Jette",                                                                                              |                                                                                                                 |
|                                           |   "prix": 200,                                                                                                   |                                                                                                                 |
|                                           |   "imageUrl": ["https://fr.wikipedia.org/wiki/Atlas_(mythologie)#/media/Fichier:MAN_Atlante_fronte_1040572.JPG"] |                                                                                                                 |
|                                           | }                                                                                                                |                                                                                                                 |
|                                           | ```                                                                                                              |                                                                                                                 |



# 3. Rapport de test et interprétation
Les tests implémentés permettaient de tester le status de la réponse, le temps de la réponse, le test avec un champ manquant.
Ces différents tests permettent de s'assurer de la validité de données entrées, des données attenes et de la réponse attendue en cas d'erreurs.
Le premier test nous permet de tester que le code de la requête est celui attendu en cas de bon fonctionnement; le deuxieme test permet de tester le te temps de réponse de notre API et le dernier test permet de tester l'API lorsque les données qui lui sont fournies sont incomplete ou érronées

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1 Aurelle Awountsa

Le test que j'ai réalisé était lié à ma user story personnelle celle de l'ajout d'un espace. Ayant déjà testerle bon fonctionnement de mon API avec postman, j'ai aussi testé les cas de mauvais fonctionnement et de ce fait, j'ai testé l'ajout d'un espace avec un champs manquant, le status de retour de la requête et temps de réponse de la requête.
[Test sur postman](https://speeding-desert-924630.postman.co/workspace/New-Team-Workspace~508a2de2-e929-420f-930b-505ceb4fa898/request/15477561-5136cba3-05cb-458d-b4f7-01d8feb6578c?action=share&creator=15477561&ctx=documentation&active-environment=15477561-ca3edde5-5f0c-4f4a-ba1b-116a76a556c5)
_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_ (Se reférer au tableau précédent)

## 4.2 Etudiant 2 Thierry Laloux

Le test que j'ai réalisé était lié à ma user story personnelle celle de la page de réservation. J'ai juste testé le fonctionnement de mon API avec Postman

## 4.3 Etudiant 3


