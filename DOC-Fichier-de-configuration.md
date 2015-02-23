La release actuelle du Java Logger permet d'écrire l'ensemble des logs dans un fichier texte en local.

#### Fichier texte _properties_

Le Java Logger gère la rotation des fichiers par taille. A chaque utilisation de la librairie, la taille du fichier log est vérifiée et l'ensemble des messages précédents sont déplacés dans un nouveau fichier avec comme suffixe __1.log_ (exemple Java_1.log).