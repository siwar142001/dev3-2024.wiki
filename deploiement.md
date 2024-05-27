# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

Afin de déployer ce site, nous avons dans un premier temps utilisé un système de déploiement en utilisant un VPS. Cette méthode ne s'est pas avérée être la bonne car nous avons rencontré de nombreuses difficultés et avons finalement opté pour une solution plus simple : **HEROKU**.

[Heroku](https://www.heroku.com/) est une plateforme en tant que service très répandue qui permet aux développeurs de déployer, de mettre à l’échelle et de gérer leurs applications sans problème. Heroku propose une formule gratuite et une formule Hobby, toutes deux à partir de 0 $. Ce sont les plans les plus simples et les plus adaptés aux déploiements d’applications non commerciales. Le fournisseur nous garantit un site web déployé, sécurisé et disponible.

## 32. Technique de déploiement
L'utilisation de ce serveur nécessite une configuration simple et compréhesible. 

Du côté du code, elle nécessite un  script de démarrage `package.json` côté serveur
![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/4268e1a5-f076-468a-af8c-17e652ebba65)
De plus, une création de compte est nécessaire ainsi qu'un compte github dans notre cas .
Nous avons mis en place un déploiement automatique auquel nous avons lié notre compte github et à chaque fois du code **correct** sera pushé sur la branche principale, le site se mettra à jour en tenant compte des modifications apportées.
#### Les étapes de déplloiement
* avoir un code qui tourne **correctement** en local
* avoir un compte heroku
* avoir un compte github
* Afin de déployer le frontend et le backend de l'application, nous avons ajouté le dossier contenant le frontend dans le dossier contenant le backend
* Une fois cela fait, nous faisons un push du projet sur un github que nous relierons avec notre compte heroku
* il suffura de créer un application sur heroku, suivre les instructions et si tout se passe bien, nous avons un site déployé 

![image](https://github.com/HaAymar/Admin-R-seau-2-2022-2023/assets/64193958/bd8635c7-2396-4718-8be6-1da60d112baf)


## 4. Automatisation (CI/CD)


