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

Les biens à protéger dans ce projet sont multiples et variés:
* La base de données: la base de données contient de nombreuses informations telles que les données utilisateurs, les espaces du site, les données de paiement
* Le code et le serveur contiennent les apis vers différents informations menants à la base de données
> Données Utilisateur
* Informations d'identification personnelle: le nom,adresse mail ...
* Données d'authentification:Mots de passe (doivent être hachés), jetons d'authentification (tokens)
> Données de l'application
> Informations sur les espaces
> Données de transaction
> Notifications

## 1.2 Risques
1. Menaces liées à l'authentification et à l'autorisation
* Vol de jetons d'authentification (Tokens): Attaques de type "Token Hijacking" où un attaquant obtient un token valide pour accéder aux ressources.
* Tentatives de deviner des mots de passe en essayant de nombreuses combinaisons.
2. Menaces liées aux données sensibles
* Données sensibles accidentellement rendues accessibles à des utilisateurs non autorisés.
3. Menaces liées aux API et à l'applications Web
* Injection SQL: Insertion de requêtes SQL malveillantes dans les entrées de l'application pour accéder ou manipuler les bases de données.
* Cross-Site Scripting: Injection de scripts malveillants dans les pages web vues par d'autres utilisateurs.
  

## 1.3 Contre-mesures

> Chiffrement

* Chiffrez les données sensibles en transit (utilisez HTTPS) et au repos.
* Utilisez des algorithmes de hachage sécurisés pour les mots de passe (comme bcrypt).

> Contrôles d'accès

* Implémentez une authentification forte.
* Limitez l'accès aux données en fonction des rôles d'où la création d'un compte admin.

> Sécurité des API

* Protégez les endpoints d'API avec des tokens d'authentification.
* Validez toutes les entrées pour éviter les injections SQL.
## 1.4 Suivi de la sécurisation

> Logs et Journaux d'Activité :

* Serveur Web et API : Configurez des journaux détaillés pour toutes les requêtes entrantes et sortantes. Cela inclut les journaux d'accès et les journaux d'erreurs.
* Serveur de Base de Données : Activez les logs pour enregistrer les accès, les erreurs et les requêtes SQL.
* Application : Utilisez des bibliothèques de logging pour enregistrer les erreurs, les événements critiques, les tentatives de connexion et les modifications des données utilisateur.
> Monitoring et Alertes :

* Services de Monitoring : Utilisez des services comme Prometheus, Grafana, Datadog, ou New Relic pour surveiller les performances de l'application, l'utilisation des ressources, et détecter les anomalies.
* Alertes : Configurez des alertes pour les événements anormaux, tels que les taux de requêtes échouées élevés, les pics de trafic inhabituels, les tentatives de connexion multiples échouées, 

## 1.5 Diagramme de flux de données


# 2. Sécurisation

* Chiffrez les données sensibles en transit (utilisez HTTPS) et au repos.
* Utilisez des algorithmes de hachage sécurisés pour les mots de passe (comme bcrypt).
* Protégez les endpoints d'API avec des tokens d'authentification.
* Limitez l'accès aux données en fonction des rôles.

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]
Bien que des mesures de sécurité significatives aient été mises en place, l'application nécessite des améliorations pour atteindre un niveau de sécurité optimal et une conformité légale complète. La mise en œuvre intégrale des mesures de sécurité manquantes et la définition du cadre légal permettront de renforcer la protection des données et de garantir la conformité aux réglementations en vigueur.













