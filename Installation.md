Dans cette section on définit les instructions pour installer l'outil GoFSH sur notre système.
## Installation de Node.js
GoFSH nécessite Node.js. Pour installer Node.js, rendez-vous sur <https://nodejs.org/> et on sélectionne le téléchargement « LTS ». Si le téléchargement ne convient pas au système d'exploitation, on clique sur le lien "Autres téléchargements" pour obtenir une liste complète des téléchargements. Une fois le programme d'installation téléchargé, on l’exécute en utilisant les options par défaut.

Pour s’assurer que « Node.js » est correctement installé, on ouvre une fenêtre de commande et en tape les deux commandes suivantes. Chaque commande doit renvoyer un numéro de version :

|$ node --version|
| :- |
|$ npm --version|

## Installation de GoFSH
Pour installer GoFSH, nous ouvrons une invite de commande et nous tapons la commande suivante :

|$ npm install -g gofsh|
| :- |

Après installation de GoFSH nous lançons la commande ci-dessous pour vérifier son installation :

|$ gofsh –help|
| :- |


Si la commande génère des instructions sur l'utilisation de l'interface de ligne de commande GoFSH (CLI), on est prêt à exécuter GoFSH.

Il faut utiliser « gofsh -v » pour afficher la version installée de GoFSH et la version de la spécification « FSH » qu'il prend en charge. 



GoFSH suit la convention de version sémantique (MAJOR.MINOR.PATCH) :

- **MAJEUR** : Une version majeure a de nouvelles fonctionnalités importantes et, potentiellement, des changements de grammaire ou d'autres changements non rétro compatibles. 
- **MINOR** : Contient des fonctionnalités nouvelles ou modifiées, tout en maintenant la rétro compatibilité dans la version majeure. 
- **PATCH** : Contient des mises à jour mineures et des corrections de bogues, tout en maintenant la rétro compatibilité dans la version majeure.
##
## Mise à jour ou annulation de GoFSH
Pour mettre à jour GoFSH vers la dernière version, on exécute à nouveau :

|$ npm install -g gofsh|
| :- |

Pour revenir à une version précédente de GoFSH, on exécute :

|$ npm install -g gofsh@**{**version**}**|
| :- |

où la {version} est remplacée par la version « MAJOR.MINOR.PATCH » souhaitée (par exemple,

npm install -g <gofsh@1.5.0>).


[![precedent.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Indtroduction)
[![suivant.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/API)
