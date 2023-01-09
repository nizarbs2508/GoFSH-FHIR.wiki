Cette section décrit les instructions d'utilisation de l'API de GoFSH dans un projet «JavaScript (JS)/TypeScript(TS)»

GoFSH expose une fonction «fhirToFsh» qui peut être utilisée pour convertir FHIR en FSH.
## Syntaxe

|fhirToFsh**(**fhir**[,** options**])**|
| :- |
##
## Paramètres  
  
**fhir-** Un tableau de ressources FHIR, représentées sous forme de chaînes ou de JSON. 
  
**options-** Un objet qui peut avoir n'importe quelle combinaison des attributs suivants : 

- **dependencies-** Un tableau de chaînes utilisé pour spécifier les dépendances requises pour le traitement du FHIR. Les dépendances doivent utiliser le format : <packageId>@<version>(exemple : <hl7.fhir.us.core@3.0.1>).  
  
- **logLevel-** Une chaîne qui spécifie le niveau de journalisation à utiliser lors du traitement de FHIR. Les options sont **silent**, **debug**, **info**, **warn** et **error**.   
  
- **style-** Une chaîne représentant le style de la sortie renvoyée. Les options sont : 
  
- **string-** Le FSH généré sera retourné en une seule chaîne. C'est la valeur par défaut. 
  
- **map-** Le FSH généré sera renvoyé sous forme d'objet. Les attributs de l'objet sont : 
  
1. **aliases-** Une chaîne contenant toutes les **Alias** définitions. 
  
1. **profiles-** Une **Map** contenant toutes les **Profile** définitions sous forme de valeurs. 
  
1. **extensions-** Une **Map** contenant toutes les **Extension** définitions sous forme de valeurs. 
  
1. **codeSystems-** Une **Map** contenant toutes les **CodeSystem** définitions sous forme de valeurs. 
  
1. **valueSets-** Une **Map** contenant toutes les **ValueSet** définitions sous forme de valeurs. 
  
1. **instances-** Une **Map** contenant toutes les **Instance** définitions sous forme de valeurs. 
  
1. **invariants-** Une **Map** contenant toutes les **Invariant** définitions sous forme de valeurs. 
  
1. **mappings-** Une **Map** contenant toutes les **Mapping** définitions sous forme de valeurs.
  
Pour chaque **Map**, les clés sont le nom de la définition FSH. Par exemple, si la définition était :

|<p>Profile: MyPatient</p><p>Parent: Patient</p>|
| :- |

La clé serait MyPatient.
## Valeur de retour
Une **Promise** qui se résout en un objet avec les attributs suivants : 

- **fsh**- Le FSH généré, stylisé selon le **style** paramètre. 
- **configuration**- Un objet représentant le **sushi-config.yaml** fichier qui serait généré si GoFSH s'exécutait dans une interface de ligne de commande. 
- **errors**- Un tableau de chaînes contenant toutes les erreurs détectées lors du traitement.
- **warnings**- Un tableau de chaînes contenant tous les avertissements détectés lors du traitement.
## Usage
Pour utiliser **fhirToFsh**, on doit d'abord installer **gofsh** en tant que dépendance de notre projet :

|$ npm install gofsh|
| :- |


Une fois **gofsh** installée en tant que dépendance de notre projet, nous pouvons importer et utiliser cette fonction comme indiqué :

|<p>**import** **{** gofshClient **}** from 'gofsh'**;**</p><p></p><p>*// Example basic usage*</p><p>gofshClient</p><p>`  `**.**fhirToFsh**([**'{ Your FHIR here }'**])**</p><p>`  `**.**then**((**results**)** **=>** **{**</p><p>`    `*// handle results*</p><p>`  `**})**</p><p>`  `**.catch((**err**)** **=>** **{**</p><p>`    `*// handle thrown errors*</p><p>`  `**});**</p><p></p><p>*// Example usage with options*</p><p>gofshClient</p><p>`  `**.**fhirToFsh**([**'{ Your FHIR here }'**],** **{**</p><p>`    `dependencies**:** **[**"hl7.fhir.us.mcode@1.0.0"**],**</p><p>`    `style**:** "map"**,**</p><p>`    `logLevel**:** "silent"**,**</p><p>`  `**})**</p><p>`  `**.**then**((**results**)** **=>** **{**</p><p>`    `*// handle results*</p><p>`  `**})**</p><p>`  `**.catch((**err**)** **=>** **{**</p><p>`    `*// handle thrown errors*</p><p>`  `**});**</p>|
| :- |


[![precedent.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Installation)
[![suivant.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Ex%C3%A9cution-de-GoFSH)