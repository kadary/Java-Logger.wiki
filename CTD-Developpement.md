## 1. Liste des classes et rôle

L'architecture pour chaque classe concrète est telle que : 
>> Interface
>>>> Classe abstraite
>>>>>> Classe concrète

### Package core:
* [AbstractLevel](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/AbstractLevel.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Level.

* [AbstractLogger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/AbstractLogger.java) : Cette classe est une classe abstraite mère étant le modèle pour la classe Logger.

* [DefaultLogger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/DefaultLogger.java) : 

* [Level]((https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/Level.java)) :
 Cette classe décrit le mode d'un log (informative, avertissant, erreur, trace ou debug mode)

* [LogManager](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/LogManager.java) : Comme son nom l'indique, cette classe permet de gérer un 'logger'. Ceci est une classe qui permet l'interaction entre les autres classes.

* [DefaultLogger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/DefaultLogger.java) : 

* [Logger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/Logger.java) : C'est une interface qui permettra de redéfinir à l'avenir des 'loggers' spécifiques qui à la base devront parser le fichier de configuration pour entre autre déterminer le niveau de logs à émettre.

### Package config:
* [AbstractConfigurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/AbstractConfigurator.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Configurator.

* [Configurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/Configurator.java) : 

* [DefaultConfigurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/DefaultConfigurator.java) : 

* [Key](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/Key.java) : 


### Package formater:

* [AbstractFormater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formaterAbstractFormater.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Formater.

* [DefaultFormater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formater/DefaultFormater.java) : 

* [Formater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formater/Formater.java) : 


### Package handler:
* [AbstractHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/AbstractHandler.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Handler.

* [ConsoleHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/ConsoleHandler.java) : Ceci est une classe gérant l'affichage des logs en console.

* [DataBaseHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/DataBaseHandler.java) : Ceci est une classe gérant les logs depuis une base de données (Non réalisé).

* [FileHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/FileHandler.java) : Ceci est une classe gérant les logs au format de fichier (type .log rotatif).

* [Handler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/Handler.java) : Ceci est une interface qui possèdent les méthodes obligatoire qui devront apparaître dans les classes de gestion de logs (suivant les nouvelles cibles).

* [Printer](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/Printer.java) : Ceci est une interface



CONCLUSION