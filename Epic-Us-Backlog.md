# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs


* Administrateur : un super-user,il a la possibilité d'éffectuer des tâches qu'un client peut effectuer et plus encore c'est-à-dire la gestion et la mise à jour du site. Il a un droit de modification global exepté sur les informations relatives aux clients. IL peut supprimer des utilisateurs et des annonces.

* Proprietaire : un utilisateur du site qui souhaite mettre en ligne un bien à louer
* Locataire : un utilisateur du site qui souhaite louer temporairement un logement
* Visiteur:Personne non connecté et ou non inscrite se trouvant sur le site et qui a la possibilité de voir les biens disponibles sur le site

# 2. EPICs
**Epics : Authentification (Thierry)**

**Description:** 
l'Epic consiste à la réalisation de la page d'inscription et de connexion sur le site. Cette fonctionnalité permettra à l'utilisateur de créer un profil et de se connecter avec des informations existante. Cette fonctionnalité t'ouvrira une page sur ton profil personnel.

**User story associée:**

* En tant que nouveau client, avoir la possibilité de se créer un compte sur le site. <br> ![image](https://github.com/siwar142001/dev3-2024/assets/125589600/237ad2e2-cee6-4989-a137-a36452dd1dc0)

* En tant que locataire/propriétaire, avoir la possibilité de se connecté à son compte sur une page spécifique sur le site. <br> ![image](https://github.com/siwar142001/dev3-2024/assets/125589600/15be9ce0-31b7-4425-8b4c-69e0923fd2f5)


* En tant que locataire/propriétaire, avoir la possibilité de voir et modifier des informations sur ton profil. <br> ![image](https://github.com/siwar142001/dev3-2024/assets/125589600/cd0d4284-7a20-443a-840d-af87cc8aa953)


Epic: Gestion de reservasion (Aurelle)

Description:L'épic consiste à développer les pages de gestion des réservations sur le site. Cette fonctionnalité permettra à l'utilisateur, une fois qu'il a trouvé l'espace qui correspond à ses attentes, de le réserver pour la période de son choix. De plus, cette fonctionnalité informera le propriétaire que son bien sera mis en location et pour quelle période.

User story associée:
* En tant que propriétaire, j'aimerais avoir la possibilité de mettre un espace en location sur le site.<br>  ![image](https://github.com/siwar142001/dev3-2024/assets/64193958/6b0aa5dd-d308-420a-9623-318af328e02b)

* En tant que locataire, j'aimerais avoir la possibilité de louer un espace afin de satisfaire le besoin pour lequel j'aimerais l'avoir.
* En tant que propriétaire, j'aimerais avoir la possibilité de confirmer une réservation afin d'établir le gage de location.
* En tant que locataire, j'aimerais avoir la possibilité d'annuler une réservation en cas de désistement.
* En tant que propriétaire, j'aimerais avoir la possibilité de modifier une annonce afin de la mettre à jour.<br> ![image](https://github.com/siwar142001/dev3-2024/assets/64193958/b204e7ec-26b3-40e3-9d1f-dd63768263ab)

* En tant que locataire, j'aimerais avoir la possibilité de modifier une réservation, notamment la période de location, afin de mettre à jour ma réservation.
* En tant que locataire, j'aimerais avoir la possibilité de consulter mon historique de réservation afin d'avoir une vue sur mes activités sur le site.<br> ![image](https://github.com/siwar142001/dev3-2024/assets/64193958/7d175739-cbd5-46df-8e8c-50fe75f15f39)

* En tant que propriétaire, j'aimerais avoir la possibilité de voir mon historique d'annonces afin d'avoir une vue sur mes différents biens sur le site. <br>![image](https://github.com/siwar142001/dev3-2024/assets/64193958/b5b49ea3-47a8-42b8-9be1-739745d7da7a)
* En tant que locataire/visiteur, j'aimerai avoir la possibilité de faire des tris sur les reservasions afin d'afiner mes recherches
* En tant que visiteur, j'aimerai avoir la possibilité de voir les différentes annonces sur  le site afin de savoir si les services de ce site m'interessent<br> ![image](https://github.com/siwar142001/dev3-2024/assets/64193958/410e62f8-1d4b-4693-9619-63ce897e3a55)






### Epic 3: Management Administrateur (Siwar)

**Objectif de l'Epic :**

L'objectif principal de cet Epic est de fournir aux administrateurs de la plateforme les outils nécessaires pour gérer efficacement les utilisateurs, les annonces, et assurer la modération appropriée.

Fonctionnalités Clés :

**1. **Tableau de Bord Administrateur :****

**Description :** Un tableau de bord intuitif offrant une vue consolidée des activités, des statistiques et des notifications pertinentes.

**Fonctionnalités :**
* Statistiques globales (utilisateurs actifs, annonces en cours, réservations effectuées).
* Notifications en temps réel sur les activités importantes.
* Accès facile aux outils de gestion des utilisateurs et des annonces.

**2. Gestion des Utilisateurs :**

**Description :** Un ensemble complet d'outils pour examiner et administrer les comptes des utilisateurs.

**Fonctionnalités :**
* Recherche avancée et filtrage des utilisateurs.
* Détails de profil complet avec historique d'activité.
* Possibilité de suspendre, réactiver ou supprimer des comptes.
* Vue d'ensemble des rapports et signalements des utilisateurs.

**3. Gestion des Annonces :**

**Description :** Des fonctionnalités pour superviser et maintenir les annonces sur la plateforme.

**Fonctionnalités :**
* Recherche et filtrage avancés des annonces.
* Vue détaillée des informations de chaque annonce.
* Possibilité de suspendre, réactiver ou supprimer des annonces.
* Outils de modération pour examiner et résoudre les signalements d'annonces inappropriées.

**4. Outils de Modération et de Signalement :**

**Description :** Des fonctionnalités pour garantir une expérience utilisateur sûre et conforme.

**Fonctionnalités :**
* Interface de signalement pour les utilisateurs.
* Outils de modération pour enquêter sur les signalements.
* Possibilité de prendre des mesures telles que la suspension temporaire ou la suppression définitive.
* Historique des actions de modération pour la transparence.


# 3. User Stories

1. Tableau de Bord Administrateur :
* En tant qu'administrateur, je veux pouvoir accéder à un tableau de bord centralisé pour surveiller l'activité de la plateforme.
* En tant qu'administrateur, je veux avoir un accès rapide aux outils de gestion des utilisateurs et des annonces depuis le tableau de bord.

2. Gestion des Utilisateurs :
* En tant qu'administrateur, je veux pouvoir rechercher des utilisateurs en fonction de critères tels que le nom, l'email ou le statut du compte.
* En tant qu'administrateur, je veux pouvoir suspendre temporairement ou supprimer définitivement des comptes d'utilisateurs.

3. Gestion des Annonces :
* En tant qu'administrateur, je veux pouvoir rechercher et filtrer les annonces en fonction de critères tels que la localisation, la catégorie ou le statut de l'annonce.
* En tant qu'administrateur, je veux pouvoir suspendre temporairement ou supprimer définitivement des annonces.

4. Outils de Modération et de Signalement :
* En tant qu'administrateur, je veux avoir accès à un système de signalement où les utilisateurs peuvent signaler des comportements inappropriés ou des contenus non conformes.
* En tant qu'administrateur, je veux pouvoir enquêter sur les signalements et prendre des mesures appropriées.








[Liste des user stories](https://github.com/users/aurelle-awountsa/projects/3/views/1)



