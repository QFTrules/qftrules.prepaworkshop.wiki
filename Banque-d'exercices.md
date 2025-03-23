Cette vue arborescentes affiche l'ensemble des exercices présents dans le dossier recueil dont le chemin d'accès est défini par la variable ```banque.path```. La valeur par défaut de cette variable est le dossier local de l'extension ```./recueil```, qui contient quelques sous-dossiers thématiques et fichiers latex de chapitres d'exercices pour l'exemple. 

### Organisation de la vue arborescente

La vue arborescente est organisée de la façon suivante *(exemple entre parenthèse)* : 
 - thème *(THERMODYNAMIQUE)*
   - chapitre *(conduction thermique)*
     - exercice *(Résolution numérique de la diffusion thermique)*

Cette vue arborescente correspond à une architecture réelle du dossier recueil de la forme : 
 - dossier *(thermodynamique)*
   - fichier latex *(conduction thermique.tex)*
      - environnement ```exo``` *(Résolution numérique de la diffusion thermique)*

### Données affiliées aux exercices

Chaque exercice possède plusieurs caractéristiques, représentées par des données visuelles différentes. Ainsi l'exercice cité ci-dessus apparaît dans la vue arborescente comme
<div align="center">
  <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.svg" alt="Type" width="20"> Résolution numérique de la diffusion thermique ★★★
</div> 


Ces données, listées de gauche à droite, sont les suivantes.
 - Type : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.svg" alt="Type" width="20">
 - Nom  : Résolution numérique de la diffusion thermique
 - Difficulté : ```***```

Le type d'exercices précise de quel nature ou à quel usage se destine l'exercice. Les types d'exercices disponibles sont : 
- python : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/file_type_python.svg" alt="Type" width="20">
- TD : <img src="https://github.com/QFTrules/qftrules.prepaworkshop/blob/master/images/pencil_dark.png" alt="Type" width="20">