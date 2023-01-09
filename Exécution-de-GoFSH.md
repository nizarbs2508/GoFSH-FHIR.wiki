## Exécution
« GoFSH » est exécuté à partir de la ligne de commande. La forme générale de la commande d'exécution GoFSH est la suivante :

|$ gofsh **{**input-directory**}** **{**options**}**|
| :- |

Pendant que « GoFSH » est en cours d'exécution, il imprimera au fur et à mesure les messages d'état lors du traitement des fichiers du projet. Les sections suivantes donnent plus de détails sur l'utilisation de certaines options.

**--alias-file** 
Nous utilisons cette option pour fournir à « GoFSH » un fichier d'alias existant. 

Le <path>peut être relatif ou absolu. En règle générale, « GoFSH » génère automatiquement un fichier **aliases.fsh** en fonction du contenu et des URL rencontrés lors du traitement. 

À l'aide de l' option **--alias-file( -a)**, l'utilisateur peut spécifier un fichier FSH (.fsh) existant contenant les alias souhaités définis par l'utilisateur.

Example usage:

|gofsh /path/to/my/ig --alias-file /different/path/to/aliases.fsh|
| :- |

**--style**  

L' **style** option a quatre valeurs : 

- **file-per-definition**: Chaque définition FSH autonome est écrite dans un fichier individuel qui est regroupé dans un dossier en fonction du type de définition FSH dont il s'agit. Seuls les alias sont combinés dans un seul fichier **aliases.fsh**. C'est le choix par défaut. 
  
- **group-by-fsh-type**: Les définitions sont écrites dans des fichiers en fonction du type de définition FSH dont elles sont constituées (alias, profil, extension, etc.). 
  
- **group-by-profile**: Les profils sont écrits chacun dans un fichier individuel. Les instances et les invariants qui se rapportent uniquement à un certain profil sont alors inclus dans le même fichier que ce profil. Les définitions restantes sont regroupées comme dans l' **group-by-fsh-type** option.   
  
- **single-file**: Toutes les définitions sont écrites dans un seul fichier.
###
**--fshing-trip**   
Il faut utiliser cet indicateur si on souhaite s’assurer que GoFSH ne manque rien, en faisant un aller-retour de FHIR à FSH et vise versa.  
  
Lorsque cet indicateur est présent, après l'exécution de GoFSH, SUSHI s'exécutera sur la sortie de GoFSH. La sortie de SUSHI sera ensuite comparée à l'entrée d'origine de GoFSH (FHIR est comparé à FHIR), et une visualisation des différences entre l'entrée d'origine et la sortie SUSHI sera créée dans **<output-folder>/fshing-trip-comparison.html**.   
  
Si l'indicateur **--installed-sushi** est défini, ce processus utilisera la version de SUSHI que nous avons globalement installée. Sinon, GoFSH utilisera sa propre version intégrée de SUSHI (qui peut ne pas être la dernière version disponible).
  
###
**--indent**    
Lorsque l' option **--indent** est spécifiée, la sortie FSH tirera parti des règles d'indentation, le cas échéant. Cela amènera également les **CodeSystem** définitions à utiliser l'indentation dans les codes hiérarchiques , les **Concept** désignations et **Concept** les propriétés, le cas échéant.
  
###
**--meta-profile**  

L'option **--meta-profile** peut être utilisée pour contrôler la manière dont les valeurs de **meta.profile** présentent dans les instances FHIR sont appliquées au mot clé **-InstanceOf** dans FSH.   
  
Dans FHIR, la valeur de **meta.profile** représente une affirmation selon laquelle l'instance est conforme au(x) profil(s) donné(s). Une interprétation de **meta.profile** est que l'instance FSH générée est un **InstanceOf** profil, ce qui entraînerait ensuite la vérification de SUSHI pour s'assurer que l'instance suivait les règles de ce profil.   
  
Une complication potentielle est que ce **meta.profile** peut avoir plusieurs valeurs, mais dans FSH, une instance peut être **InstanceOf** au plus d’un profil. Une interprétation différente est qu'il **meta.profile** ne s'agit que d'un indice qui n'ajoute aucune information concrète, et donc l'instance FSH doit ignorer **meta.profile** et doit être **InstanceOf** une ressource FHIR native.   
  
Les deux interprétations sont autorisées dans FHIR.
  
## Entrées GoFSH
GoFSH prend en entrée les définitions de structure FHIR et d'autres définitions de conformité FHIR (par exemple, ValueSets, CodeSystems). 
  
GoFSH exige que ces fichiers soient JSON. Chaque fichier JSON contenu dans le répertoire d'entrée, ou ses sous-répertoires, sera traité par GoFSH en FSH. 
  
GoFSH ne nécessite aucune configuration, mais si les artefacts FHIR d'entrée dépendent d'artefacts FHIR non contenus dans FHIR R4, ces dépendances doivent être spécifiées avec l' **-d** indicateur. Par exemple, le profil **mcode-cancer-patient** du **mCODE Implementation** Guide est dérivé du profil 
**us-core-patient** du **US Core Implementation Guide**.   
  
Si nous souhaitons utiliser GoFSH pour convertir le profil **mcode-cancer-patient** en FSH, nous devons spécifier US Core comme dépendance :

|$ gofsh ./mcode-definitions -d <hl7.fhir.us.core@3.1.0>|
| :- |
  
## Sorties GoFSH
GoFSH remplit un répertoire de sortie, appelé **gofsh** par défaut. Ce répertoire contiendra un répertoire **input/fsh**. Le répertoire **input/fsh** contiendra plusieurs fichiers **.fsh** organisés selon le **file-per-definition** style décrit ci- dessus.   
  
De plus, le répertoire **input/fsh** contiendra un fichier **index.txt** qui décrit quel fichier contient chaque définition.     
  
Le répertoire **gofsh** contiendra également un fichier **sushi-config.yaml**.   
  
Si l'entrée de **GoFSH** inclut une ressource ImplementationGuide, elle est utilisée pour générer la configuration. Sinon, la configuration est générée en déduisant des valeurs à partir de l'entrée, ou en utilisant des valeurs par défaut raisonnables si aucune valeur ne peut être déduite.   
  
Ces définitions et configuration sont prêtes à être utilisées avec **SUSHI**, tout ce que nous avons à faire est de lancer SUSHI.

[![precedent.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/API)
[![suivant.png](https://github.com/nizarbs2508/GoFSH-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/GoFSH-FHIR/wiki/Exemple-GoFSH-avec-FHIR)
