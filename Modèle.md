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



## Modélisation

...

# Niveau entité





