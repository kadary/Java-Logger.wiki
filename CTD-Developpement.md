## 1. Liste des classes et rôle

• AbstractLevel.java : Ceci est une classe mère servant de modèle pour la classe Level 
• AbstractLogger.java : 
• DefaultLogger.java : 
• Level.java : Cette classe décrit le mode d'un log (informative, avertissant, erreur, trace ou debug mode) 
• LogManager.java : Comme son nom l'indique, cette classe permet de gérer un 'logger'. Ceci est une classe qui permet l'interaction entre les autres classes.
• DefaultLogger.java : 
• Logger.java : C'est une interface qui permettra de redéfinir à l'avenir des 'loggers' spécifiques qui à la base devront parser le fichier de configuration pour entre autre déterminer le niveau de logs à émettre.


CONCLUSION