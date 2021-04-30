# Base de données

## Architecture

[HyperSQL](http://hsqldb.org/) comme gestionnaire de base de données, en mode embarqué à l'application serveur.

Quelque raison justifiant le choix

> HyperSQL is the only open-source relational database management system with a high-performance dedicated lob storage system, suitable for gigabytes of lob data. It is also the only relational database that can create and access large comma delimited files as SQL tables.

En plus d'être développé en Java, HSQL s'intégrera donc parfaitement à notre environnement de développement.

> Each HyperSQL database is called a catalog. There are three types of catalog depending on how the data is stored.

Nous prendrons le catalog `file` : _stored in file system_

> A `file`: catalog consists of between 2 to 6 files, all named the same but with different extensions, located in the same directory. For example, the database named "testdb" consists of the following files:
> - `testdb.properties` : contains a few settings about the database
> - `testdb.script` : contains the definition of tables and other database objects, plus the data for memory tables.
> - `testdb.log` :  contains recent changes to the database.
> - `testdb.data` : contains the data for cached tables
> - `testdb.backup` : used to revert to the last known consistent state of the data file
> - `testdb.lobs` : ...

> In addition to those files, a HyperSQL database may link to any formatted text files, such as CSV lists, anywhere on the disk.

Cela nous évite d'avoir un serveur dédié à la base de données et les contraintes de gestion qui viennent avec.

## ORM

Utilisation d'une implémention de JPA (Java Persistence API), _EclipseLink_, avec le pattern DAO (Data Access Object).

> Le modèle DAO propose de regrouper les accès aux données persistantes dans des classes à part, plutôt que de les disperser. Il s'agit surtout de ne pas écrire ces accès dans les classes "métier", qui ne seront modifiées que si les règles de gestion métier changent.

Cette architecture minimaliste d'un ORM permet d'avoir un code assez propre et organiser tout en restant solide sur le plan applicatif.

## Modélisation

...

# Controleur

## Architecture

Le serveur agit comme un contrôleur et redirige chaque requête reçu à la classe correspondante au moment de la création d'un nouveau thread.

```java
//ServiceThread.java
private void registerControllers() {
        for (DataTypeEnum value : DataTypeEnum.values()) {
            switch (value) {
                case USER -> this.controllers.put(value, new UserController());
                case STUDENT -> this.controllers.put(value, new StudentController());
                case TEACHER -> this.controllers.put(value, new TeacherController());
                case EXERCISE -> this.controllers.put(value, new ExerciseController());
                //others controllers
                default -> this.controllers.put(value, null);
            }
        }
    }
```

Et chaque contrôleur, exécute les actions demandé par le client grâce aux DAOs qui font le lien avec la base de données.

## Authentification

Le premier lancement de l'application client initie la connexion et la première requête doit contenir les informations d'identifications (email et mot de passe).

Le mot de passe est hashé en SHA-512 avec un salt par utilisateur codé en Base64 à l'inscription.

Ce processus est géré par [Apache Shiro](https://shiro.apache.org/), la librairie a été intégré à l'architecture avec un singleton que nous gérons en interne.
