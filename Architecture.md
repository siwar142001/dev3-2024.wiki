# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

![Capture d'écran 2024-03-04 210755](https://github.com/siwar142001/dev3-2024/assets/72788299/fdff77bf-c34d-4c6e-8870-d54a8dbd3663)


* Un Utilisateur peut proposer plusieurs annonces, mais une Annonce est proposée par un seul Utilisateur. Cardinalité : 1 (Utilisateur) à N (Annonces)

* Un Utilisateur peut effectuer plusieurs réservations, mais une Réservation est effectuée par un seul Utilisateur. Cardinalité : 1 (Utilisateur) à N (Réservations)

* Un Utilisateur peut proposer plusieurs espaces, mais un Espace est proposé par un seul Utilisateur. Cardinalité : 1 (Utilisateur) à N (Espaces)

* Un Administrateur peut gérer plusieurs annonces, mais une Annonce est gérée par un seul Administrateur. Cardinalité : 1 (Administrateur) à N (Annonces)





## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

![Capture d'écran 2024-03-04 160732](https://github.com/siwar142001/dev3-2024/assets/72788299/3ee3736e-7d18-4a0e-921e-2673b895ee58)

Ce diagramme permet de représenter les fonctionnalités de l'application et les acteurs qui interagiront avec elle.


# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

