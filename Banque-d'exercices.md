### Vue arborescente

Chaque exercice possède plusieurs caractéristiques, représentées par des données visuelles différentes. Ainsi l'exercice cité ci-dessus apparaît dans la vue arborescente comme :

  > <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.png" alt="Type" width="20"> Méthode d'Euler et équation de diffusion ★★★


Ces données, listées de gauche à droite, sont les suivantes.
 - <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.png" alt="Type" width="20"> : type d’exercice ;
 - Méthode d'Euler et équation de diffusion : nom de l’exercice ;
 - ★★★ : difficulté de l’exercice (nombre d’étoiles illimitée).

Le type d'exercices précise de quel nature ou à quel usage se destine l'exercice. Les types d'exercices disponibles sont : 
- capacité numérique en python : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.png" alt="Type" width="20">
- exercice de TD : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/pencil_dark.png" alt="Type" width="20">
- exercice de colle : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/chalkboard_dark.png" alt="Type" width="20">
- devoir ou partie d’un devoir : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/paper_dark.png" alt="Type" width="20">
- résolution de problème : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/gear-solid_dark.png" alt="Type" width="20">

### Fichiers latex

Les exercices sont déclarés dans les fichiers latex associés au chapitre et contenu dans le dossier pointé par la variable ```banque.path```.
Chaque exercice est déclaré par l’environnement ```exo``` dont la syntaxe est la suivante : 
>     \begin{exo}[difficulté:entier][type:caractères]{nom:caractères}
>
>     Introduction
>
>     \begin{questions}
>
>     \item Question 1.
>
>     \item Question 2.
>
>     ...
>     
>     \end{questions}
> 
>     \end{exo}

Les variables ```difficulté``` et ```type``` sont optionnelles, leurs valeurs par défaut étant ```1``` et ```TD``` respectivement. La variable ```nom``` est obligatoire.
L’exercice précédent cité comme exemple est ainsi déclaré dans le fichier ```/recueil/thermodynamique/conduction thermique.tex``` et défini par la syntaxe
> \begin{exo}[1][python]{Méthode d'Euler et équation de diffusion}
>
> ...
>
> \end{exo}

### Création d’un exercice

Il est possible de créer un nouvel exercice de trois façons différentes.
 - En cliquant sur l’icône <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/plus-solid_dark.svg" alt="Type" width="20"> dans la vue arborescente sur la ligne indiquant le chapitre.
 - En cliquant sur l’icône <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/plus-solid_dark.svg" alt="Type" width="20"> dans la vue arborescente sur la ligne indiquant le chapitre, de sorte à ouvrir le fichier source latex, puis : 
   - en commançant à taper ```exo``` puis en validant l’auto-complétion ;
   - en définissant manuellement l’exercice par sa difficulté, son type, et son nom, suivant la syntaxe indiquée plus haut.