## 1. Cas et scénarios d’utilisation

* Cas 1 : 
Nom : Emettre des messages de suivi de programme

Acteur(s) : Développeur

Description : L'émission des messages du catalogue doit être possible pour un client ainsi que pour les commerciaux de l’entreprise.

Pré-conditions : L’utilisateur doit être authentifié en tant que client ou commercial (Cas d’utilisation « S’authentifier » – package « Authentification »)
Démarrage : L’utilisateur a demandé la page « Consultation catalogue »

* Cas 2 : 
Nom : 
Acteur(s) : 

Description : 

Pré-conditions : L’utilisateur doit être authentifié en tant que client ou commercial (Cas d’utilisation « S’authentifier » – package « Authentification »)
Démarrage : L’utilisateur a demandé la page « Consultation catalogue »

## 2. Modèle conceptuel des données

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