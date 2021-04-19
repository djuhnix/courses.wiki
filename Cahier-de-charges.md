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

## Rôles d'utilisateurs 

- Administrateurs : gère les autres utilisateurs, notamment la validation de l'insciption des enseignants et des élèves.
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

Un panel d'administration pour permettre à l'administrateur de gérer les données enregistrées et réaliser des actions CRUD (create, read, update, delete) sur elles.

Accepter ou refuser les inscriptions des utilisateurs.

# Architecture (Client/Serveur)

Choix d'une architecture MVC (Modele View Controller) avec :

- **Modèle** : la BD avec une implémentation ORM (une classe pour une entité)
- **View** : une vue côté client, peut-être une interface graphique ( à voir en dernier)
- **Controller** : le serveur qui servira de controller en traitant les requêtes du client pour les sauvegarder dans le modèle ou retourner ce qui est demandé par le client.

# Implémentations

## Serveur

- Gestion de sessions
- Connexion à la BD
- 


## Client








