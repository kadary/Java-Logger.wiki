Pour utiliser rapidement le Java Logger, vous devez suivre cette procédure dans votre IDE - Environnement de développement. Dans cette documentation, **Eclipse sera utilisé comme IDE** d'exemple.

#### Téléchargez la dernière release

https://github.com/demkada/Java-Logger/releases

Récupérez uniquement les deux fichiers _java-logger-X.x.jar_ et _javaLogger.properties_

#### Prérequis dans votre projet

Sur le nom de votre projet Java, faites un clic droit > Build Path > Add External Archives...
Choisissez la librairie _java-logger-X.x.jar_ sur votre ordinateur

Copiez le fichier de configuration _javaLogger.properties_ à la racine de votre projet au même niveau que les répertoires _bin_ et _src_.

#### Exemple d'utilisation

Par défaut le Java Logger écrit dans la console de l'IDE et dans un fichier log.

Au début d'une classe existante, insérez ce code :

```java
LogManager logMgtA = new LogManager();
Logger logA = logTMgtA.getLogger();
```

Pour une méthode nécessitant un suivi :

```java
// Niveau de log INFO (très verbeux)
logA.info("Connection to prod3.edu database");
```

Vous devriez obtenir ceci dans votre console

```php
23-02-15 15:00:00 | com.edu.tp   | INFO  | Connection to prod3.edu db
```

Et vous devriez obtenir un fichier de log dans un nouveau répertoire à la racine de votre projet.

#### Suite : Personnaliser le logger

https://github.com/demkada/Java-Logger/wiki/DOC-Fichier-de-configuration
