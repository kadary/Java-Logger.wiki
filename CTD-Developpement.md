## 1. Liste des classes et rôle

* AbstractLevel : Ceci est une classe abstraite mère servant de modèle pour la classe Level.

* AbstractLogger : Cette classe est une classe abstraite mère étant le modèle pour la classe Logger.

* DefaultLogger : 

* Level : Cette classe décrit le mode d'un log (informative, avertissant, erreur, trace ou debug mode) 

* LogManager : Comme son nom l'indique, cette classe permet de gérer un 'logger'. Ceci est une classe qui permet l'interaction entre les autres classes.

* DefaultLogger : 

* Logger : C'est une interface qui permettra de redéfinir à l'avenir des 'loggers' spécifiques qui à la base devront parser le fichier de configuration pour entre autre déterminer le niveau de logs à émettre.




* AbstractConfigurator : 

* Configurator : 

* DefaultConfigurator : 

* Key : 




* AbstractFormater : 

* DefaultFormater : 

* Formater : 



* AbstractHandler : 

* ConsoleHandler : Ceci est une classe gérant l'affichage des logs en console.

* DataBaseHandler : Ceci est une classe gérant les logs depuis une base de données (Non réalisé).

* FileHandler : Ceci est une classe gérant les logs au format de fichier (type .log rotatif).

* Handler : Ceci est une interface qui possèdent les méthodes obligatoire qui devront apparaître dans les classes de gestion de logs (suivant les nouvelles cibles).

* Printer : Ceci est une interface



CONCLUSION