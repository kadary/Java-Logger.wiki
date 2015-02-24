La release actuelle du Java Logger permet d'écrire l'ensemble des logs dans un fichier texte en local.

### Fichier texte _properties_

La configuration est stockée dans un fichier texte _javaLogger.properties_ avec des couples clé/valeur.

Exemple de paramètres
```php
# Activation du fichier de log
FileHandler=true

# Emplacement du fichier de log
LogFilePath=C:/logs/javaLogger.log
```

**Configuration par défaut**

Le début du fichier de configuration contient des paramètres qui sont utilisés si aucune autre configuration est utilisée. Cette partie ne doit pas être supprimée même si vous utilisez vos paramètres personnalisés.

```php
# Choix des niveaux à afficher (console ET fichier)
LevelINFO=true
LevelDEBUG=true
LevelWARN=rtue
LevelERROR=true
LevelTrace=true

# Fichier de sortie. Activation et emplacement. Si il n'existe pas, les répertoires D/logs seront créés à la racine du projet.
FileHandler=true
LogFilePath=D:/logs/javaLogger.log

# Rotation des fichiers à chaque fois que le fichier atteint la taille mentionnée ci-dessous (en Kilo octets).
LogFileSize=4

# Activation des logs en console
ConsoleHandler=true

# !Non supporté actuellement! Enregistrement des logs dans une base de donnée
DataBaseHandler=false

# Affichage des informations d'un mesage log : date, classe, niveau et caractère(s) séparateur(s)
ShowLEVEL=true
ShowDATE=true
ShowFQCN=true
Separator=|
```

**Configuration personnalisée**

Vous pouvez créer plusieurs configurations que vous pourrez instancier par leur nom dans votre code.

en cours...

```php
# Instance(s) de configuration
loggers=module1,module2

#
module1.Name=fr.esiea.JavaLogger
module1.Level=WARN
module1.Handlers=project.architecture.javaLogger.modules.output.handler.ConsoleHandler, module1.architecture.javaLogger.modules.output.handler.FileHandler
module1.LogFilePath=D:/logs/log_esiea.log
module1.LogFileSize=3
module1.Formater=project.architecture.javaLogger.modules.output.formater.DefaultFormater
```

**Détails sur la rotation des fichiers de log**

Le Java Logger gère la rotation des fichiers par taille. A chaque utilisation de la librairie, la taille du fichier log est vérifiée et l'ensemble des messages précédents sont déplacés dans un nouveau fichier avec comme suffixe **_1.log** (exemple Java_1.log). Puis le numéro du prochain fichier généré est incrémenté.

Exemple de fichier de logs
```php
// JavaProject/logs/
23 fév 18:28 javaLogger.log
23 fév 18:17 javaLogger_1.log
23 fév 18:18 javaLogger_2.log
23 fév 18:20 javaLogger_3.log
23 fév 18:23 javaLogger_4.log
```