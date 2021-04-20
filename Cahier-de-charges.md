# Objectifs

Développement de projet de programmation **non WEB**.
Mise en place d’une architecture incluant 

- Gestion des données (base de données, fichier à plat ...)
- Programmation et échange réseau (client / serveur, protocole associé ...)
- Mise en place d’interface graphique client
- Mise en place de la partie d’administration côté serveur◦Gestion des utilisateurs.

# Sujets

Développement d’une plateforme de e-learning

Mise en place :

- D’inscriptions enseignant / étudiant
- De création d’activités pédagogiques (définition de la notion d’activité)
- De suivi d’activités pédagogiques (enseignant)
- De réalisation (étudiant) d’activités pédagogiques 

Possibilité de rajouter : une solution de notation, dépôt de travaux...

# Fonctionnalités

## Activités Pédagogiques
- les activités pédagogiques sont faites d'un cours et d'exercices.
    - Les cours sont des fichiers que les professeurs mettent en ligne. Les étudiant doivent pourvoir les télécharger et les lires.
    - Les exercices sont des fichiers que les professeurs mettent en ligne. Ils devront aussi accéder au travail réalisé par les étudiants sur ces 
    exercices. Les étudiants doivent eux pouvoir accéder aux exercices et pouvoir déposer leur travail.

-Les activités pédagogiques sont rattachées à un cours. Il peut y avoir plusieurs activités par cours.:
## Rôles d'utilisateurs 

- Administrateurs : gère les autres utilisateurs, notamment la validation de l'inscription des enseignants et des élèves.


## Backoffice

Un panel d'administration pour permettre à l'administrateur de gérer les données enregistrées et réaliser des actions CRUD (create, read, update, delete) sur elles.

Accepter ou refuser les inscriptions des utilisateurs.

## Rôles d'utilisateurs 

- Administrateurs : 
    - gère les autres utilisateurs, notamment la validation de l’inscription des enseignants et des élèves.
    - peut accèder à ses dernières mise à jour, les comptes à valider etc
- Enseignants : 
    - poste des activités( cours + exercice)
    - accède au travail des étudiants
    - note le travail des étudiants 
- Etudiants : 
    - Peut voir les cours
    - Peut voir les activités
    - Peut déposer leur travail pour les activités
    - Peut voir leurs notes

## Backoffice

Un panel d'administration pour permettre à l'administrateur de gérer les données enregistrer et réaliser des actions CRUD (create, read, update, delete) sur elles.

# Architecture (Client/Serveur)

Choix d'une architecture MVC (Modele View Controller) avec :

- **Modèle** : la BD avec une implémentation ORM (une classe pour une entité)
- **View** : une vue côté client, peut-être une interface graphique ( à voir en dernier)
- **Controller** : le serveur qui servira de controller en traitant les requêtes du client pour les sauvegarder dans le modèle ou retourner ce qui est demandé par le client.

# Implémentations d'architecture

Les échanges de données entre le serveur et le clients se feront en JSON avec sérialisation des données complexes.

## Serveur

- Accepte les requête des clients sur un port données et sur un protocole données (TCP)
- Gestion de sessions
   - Autorisation d'un client avec des identifiants
- Connexion à la BD
- Exécution des requête vers la BD
- Implémentation d'un ORM (ou utilisation d'une librairie) pour avoir une cartographie des tables de la BD en objets d'un langage de programmation
- Implémentation de controllers, 

## Client

On considère le client comme la "partie front" de l'application

- **CLI** pour le back-office administrateurs, doit pouvoir :
    - exécuter des commandes pour agir sur l'application
    - avoir accès aux dernières actions à réaliser, comme les dernières inscriptions à valider
    - ...

- **GUI** pour les autres utilisateurs :
    - une vue pour la réalisation des différentes fonctionnalités

### Nécessite

- Gestion des requêtes vers le serveurs
- Connexion avec identifiants
- Affichage des données en CLI et GUI selon la situation
- Sérialisation et dé-sérialisation des données

# Technologies utilisées

- Le serveur et le client seront développés en Java, avec Gradle comme outils de gestion de builds et de versions des applications.
- Le client en particulier, ou plutôt l'interface graphique du client sera fait avec du JavaFX.
- Une orientation vers SQLite comme choix de SGBDR pour la base de données .








