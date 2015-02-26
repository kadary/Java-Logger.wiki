Directement dans votre projet Java, vous pouvez configurer plusieurs paramètres.

Prenons comme base l'exemple du wiki :
```java
LogManager logMgtA = new LogManager();
Logger logA = logTMgtA.getLogger();
```

Avec l'objet **logA** il est possible de changer un certains nombre de paramètres : niveaux, affichage, exportation).

**Restreindre le niveau de log**

Pour choisir le niveau des messages de suivi (log)

```java
logA.setLevel(Level.INFO)
```

