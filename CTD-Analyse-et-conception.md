## 1. Cas et scénarios d’utilisation

Voici un schéma qui reprends ce que le développeur doit pouvoir faire avec notre framework : 
![scheme](https://cloud.githubusercontent.com/assets/9051428/6381135/2bd4b706-bd3f-11e4-87e8-edb4742e3ea8.png)

* Cas 1 : 

Nom : Emettre des messages de suivi de programme

Acteur(s) : Développeur

Description : L'émission des messages doit être possible pour le développeur en important le framework.

Pré-conditions : L’utilisateur doit télécharger le framework au préalable.

Démarrage : L’utilisateur importe le package du framework lors de son développement et doit définir dans le fichier des propriétés (les informations tel que le niveau de log, la destination des logs, etc..).


* Cas 2 : 

Nom : Configurer le framework

Acteur(s) : Développeur

Description : C'est la possibilité pour le développeur à l'avenir de pouvoir rajouter la gestion d'autres cibles par exemple.

Pré-conditions : Etendre la classe qui se charge des cibles.

Démarrage : -


## 2. Modèle conceptuel des données
![mcd1](https://cloud.githubusercontent.com/assets/9051428/6380973/14bd545c-bd3e-11e4-85ba-ccdfb80d0159.png)

## 3. Diagramme des classes
Ci-dessus, un diagramme général de l'ensemble du projet pour avoir un aperçu de tous les packages existants :
![Diagramme général des packages](http://i58.tinypic.com/23wtm9y.jpg)

Les diagrammes suivants correspondent à un diagramme détaillée et lisible par package : 

* [Package core](https://github.com/demkada/Java-Logger/tree/master/src/project/architecture/javaLogger/core) [(Taille réelle)](https://cloud.githubusercontent.com/assets/9051428/6347064/36395cae-bc15-11e4-89c6-1f9305d47771.png) : 
![core](https://cloud.githubusercontent.com/assets/9051428/6347064/36395cae-bc15-11e4-89c6-1f9305d47771.png)

* [Package config](https://github.com/demkada/Java-Logger/tree/master/src/project/architecture/javaLogger/modules/config) [(Taille réelle)](https://cloud.githubusercontent.com/assets/9051428/6347060/32974322-bc15-11e4-99cd-6c7604d00a55.png) :
![config](https://cloud.githubusercontent.com/assets/9051428/6347060/32974322-bc15-11e4-99cd-6c7604d00a55.png)

* [Package handler](https://github.com/demkada/Java-Logger/tree/master/src/project/architecture/javaLogger/modules/output/formater) [(Taille réelle)](https://cloud.githubusercontent.com/assets/9051428/6347068/395d2e24-bc15-11e4-95e6-4036719e71cc.png) :
![handler](https://cloud.githubusercontent.com/assets/9051428/6347068/395d2e24-bc15-11e4-95e6-4036719e71cc.png)

* [Package formater](https://github.com/demkada/Java-Logger/tree/master/src/project/architecture/javaLogger/modules/output/formater) [(Taille réelle)](https://cloud.githubusercontent.com/assets/9051428/6347066/37e227a2-bc15-11e4-9a2a-0b56261f9a9e.png) : 
![formater](https://cloud.githubusercontent.com/assets/9051428/6347066/37e227a2-bc15-11e4-9a2a-0b56261f9a9e.png)

## 4. Spécificités techniques
Logiciels utilisés : 
* modélisation : Visual Paradigm
* développement : eclipse