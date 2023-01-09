Cette section nous guidera à travers un exemple d'utilisation de GoFSH pour transformer des artefacts FHIR en définitions FSH. Cette partie nécessite l’installation de GoFSH.
### Étape 1 : Téléchargement des exemples d'artefacts FHIR
Pour commencer avec quelques exemples d'artefacts FHIR, il faut télécharger le didacticiel « GoFSH » dans le lien suivant <https://fshschool.org/docs/gofsh/tutorial/gofsh-tutorial.zip> et le décompresser dans un répertoire de notre choix.

Une fois le fichier décompressé, nous devrions voir deux artefacts FHIR : 

- **StructureDefinition-mcode-genetic-specimen.json** 
- **StructureDefinition-mcode-laterality.json**

### Étape 2 : Exécution de GoFSH
Maintenant que GoFSH est installé et que nous échantillonnions des artefacts FHIR, il faut ouvrir une fenêtre de commande et accéder au répertoire contenant les artefacts que nous avons téléchargés. L’exécutions de GoFSH sur ces fichiers se fait par la commande :

|$ gofsh .|
| :- |
  
L'exécution de GoFSH va créer un répertoire **gofsh** et le sous-répertoire **input/fsh** , un répertoire contenant plusieurs fichiers qui définissent les fichiers d'entrée d'origine. Dans **input/fsh** , il y aura deux sous-répertoires, **profiles et extensions**. 
  
Si nous ouvrons **profiles/GeneticSpecimen.fsh** , nous devrions voir une définition FSH pour un Profile appelé «GeneticSpecimen», et si nous ouvrons **extensions/Laterality.fsh** , nous devrions voir une Extension appelé «**Laterality**».
  
### Étape 3 : Exécution de SUSHI (facultatif)
Maintenant que nous avons généré des définitions FSH, nous pouvons exécuter SUSHI sur ces définitions pour recréer notre entrée d'origine dans GoFSH. 
  
Tout d'abord, assurons-nous que SUSHI est installé . Ensuite, naviguons on ligne de commande vers le répertoire **gofsh/** et exécutons :

|$ sushi .|
| :- |
  
Cette commande va exécuter **SUSHI** sur le contenu de **input/fsh** et va générer la sortie de ce FSH dans un répertoire appelé **fsh-generated/resources**. nous pouvons ensuite comparer la sortie de l'exécution de **GoFSH** puis de **SUSHI** aux fichiers originaux **StructureDefinition-mcode-genetic-specimen.json et StructureDefinition-mcode-laterality.json**.
  
Alternativement, nous pouvons exécuter automatiquement SUSHI sur la sortie de GoFSH en utilisant l'option **-f**. 

La commande est la suivante va exécuter SUSHI sur la sortie de GoFSH et va générer un fichier de comparaison dans **gofsh/fshing-trip-comparison.html** qui affiche les différences entre l'entrée d'origine et la sortie de SUSHI :

|$ gofsh . -f|
| :- |
  
[![precedent.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Ex%C3%A9cution-de-GoFSH)
[![suivant.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Conclusion)
