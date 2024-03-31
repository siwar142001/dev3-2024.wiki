# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
L'API contient des points de terminaisons pour les utilisateurs et les espaces. Les Points de terminaison ci-dessous déclenchent des requêtes vers la base de données. Dans le cas d'un problème, L'API renvoie une erreur 400. Ci-dessous, les différents points de terminaison. Nous avons choisis d'utiliser Express comme module Node JS car il est idéal pour le développement de l'api dont nous avons besoin pour notre site. Express JS est un Framework basé sur NodeJS, c'est le principal framework pour le développement de serveur en Node.js . De plus, cette API se base sur les principes de nommage et les conventions décrit dans cette [article](https://guide-api-rest.marmicode.fr/conventions-et-bonnes-pratiques/nommage)
## Requêtes

| Description                          | Endpoint                | Méthode | Réponse                                                        |
|--------------------------------------|-------------------------|---------|----------------------------------------------------------------|
| Obtenir la liste des utilisateurs    | /users                  | GET     | Retourne la liste des utilisateurs sous forme de tableau JSON  |
| Obtenir un utilisateur par ID        | /users/:id              | GET     | Retourne les détails de l'utilisateur avec l'ID spécifié       |
| Créer un nouvel utilisateur          | /users                  | POST    | Crée un nouvel utilisateur avec les données fournies           |
| Mettre à jour un utilisateur par ID  | /users/:id              | PUT     | Met à jour les détails de l'utilisateur avec l'ID spécifié     |
| Supprimer un utilisateur par ID      | /users/:id              | DELETE  | Supprime l'utilisateur avec l'ID spécifié                      |
| Obtenir la liste des espaces         | /spaces/getallspaces    | GET     | Retourne la liste des espaces sous forme de tableau JSON       |
| Obtenir un espace par ID             | /spaces/:id             | GET     | Retourne les détails de l'espace avec l'ID spécifié            |
| Créer un nouvel espace               | /spaces/addsapace       | POST    | Crée un nouvel espace avec les données fournies                |
| Mettre à jour un espace par ID       | /spaces/:id             | PUT     | Met à jour les détails de l'espace avec l'ID spécifié          |
| Supprimer un espace par ID           | /articles/:id           | DELETE  | Supprime l'espace avec l'ID spécifié                           |
| Obtenir la liste des notifications   | /notifications          | GET     | Renvoie la liste des notifications pour un utilisateur donné   |                 
| Marquer une notification comme lue   | /notifications/:id/markRead| PUT  |  Marque une notification spécifique comme lue                  |
| Supprimer une notification           | /notifications/:id      |  DELETE | Supprime une notification spécifique                           |



## 2. Documentation de l'API
Afin de documenter notre API, nous avons opté pour l'utilisation de Postman. Grace à postman, nous pouvons documenter les APIs et les tester. Pour créer une documentation [Lien Postman](https://api.postman.com/collections/15477561-27be7020-c38c-4e4d-b2c8-9ebe972161ab?access_key=PMAT-01HSAS3ZY9WVMHHN8QT6APC65Y)
## 3. Outils utilisés pour développer et tester l'API 
Afin de tester notre API nous utilisons l'outil Postman, qui a l'avantage de regrouper les test et la documentation. Il permet également de sauvegarder des requêtes afin de les effectués rapidement. [Lien Postman](https://api.postman.com/collections/15477561-27be7020-c38c-4e4d-b2c8-9ebe972161ab?access_key=PMAT-01HSAS3ZY9WVMHHN8QT6APC65Y)