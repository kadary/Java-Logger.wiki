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

* [DefaultLogger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/DefaultLogger.java) : C'est une classe de type Logger concrète et celle qui sera employé par défaut.

* [Logger](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/core/Logger.java) : C'est une interface qui définit les caractéristiques nécessaires à un logger, qui devront parser le fichier de configuration pour entre autre déterminer le niveau de logs à émettre.

### Package config:
* [AbstractConfigurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/AbstractConfigurator.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Configurator.

* [Configurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/Configurator.java) : C'est une interface qui permettra de redéfinir à l'avenir des 'configurateurs' qui devront offrir la possibilité à l'utilisateur de modifier le fichier de configuration.

* [DefaultConfigurator](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/DefaultConfigurator.java) : Ceci est un exemple de classe de configurateur qui sera utilisé de base dans le projet.

* [Key](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/config/Key.java) : C'est une énumération de toutes les valeurs possibles que peut prendre un niveau de log, le type de destination(fichier,base,etc..) et le format du log(avec date, sans date, avec niveau, etc..).


### Package formater:

* [AbstractFormater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formaterAbstractFormater.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Formater.

* [DefaultFormater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formater/DefaultFormater.java) : C'est la classe concrète DefaultFormater qui est utilisé comme formateur pour nos exemples (avec le séparateur '|' entre chaque entité d'un même message).

* [Formater](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/formater/Formater.java) : C'est une interface qui définit la base d'un formateur qui est censé gérer la 'mise en page' du message à afficher/écrire.


### Package handler:
* [AbstractHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/AbstractHandler.java) : Ceci est une classe abstraite mère servant de modèle pour la classe Handler.

* [ConsoleHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/ConsoleHandler.java) : Ceci est une classe gérant l'affichage des logs en console.

* [DataBaseHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/DataBaseHandler.java) : Ceci est une classe gérant les logs depuis une base de données (Non réalisé).

* [FileHandler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/FileHandler.java) : Ceci est une classe gérant les logs au format de fichier (type .log rotatif).

* [Handler](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/Handler.java) : Ceci est une interface qui possèdent les méthodes obligatoire qui devront apparaître dans les classes de gestion de logs (suivant les nouvelles cibles).

* [Printer](https://github.com/demkada/Java-Logger/blob/master/src/project/architecture/javaLogger/modules/output/handler/Printer.java) : Ceci est une interface



CONCLUSION
Nous avons pu développer dans les temps, toutes les fonctionnalités pour répondre aux besoins énoncés. A noter, que la gestion de base de données pour les logs n'a pas été implémenter. Néanmoins, l'architecture du framework a été fait de telle sorte que l'on puisse le rajouter ! 

Merci de le partager, et nous faire part d'éventuelles anomalies.

Et maintenant à vous de jouer ;)