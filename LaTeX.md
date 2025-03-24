[Prépa Workshop](https://marketplace.visualstudio.com/items?itemName=qft-rules.prepa-workshop) utilise $\LaTeX{}$ comme langage source des fichiers contenant la banque d'exercices. Prépa Workshop définit ainsi :
- des fichiers ```.sty``` dans le dossier local ```/templates/``` de l'extension ;
- des commandes de compilation d'un fichier latex ;
- des *snippets* latex pour l'auto-complétion.

Les fichiers ```.sty``` définissent la mise en page des fichiers latex ainsi que certaines macro disponibles pour l'utilisateur. Le contenu de ces fichiers est détaillé dans la section [Macro $\LaTeX{}$](https://github.com/QFTrules/qftrules.prepaworkshop/wiki/Macro-latex).

En particulier, il est nécessaire d'avoir installé l'extension [Latex Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) de [Visual Studio Code](https://code.visualstudio.com/).  Prépa workshop repose ainsi sur : 
- les fonctions ```latex-workshop.build``` et ```latex-workshop.tab``` ;

En conséquence, certaines configurations de [Latex Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) affectent le comportement de  [Prépa Workshop](https://marketplace.visualstudio.com/items?itemName=qft-rules.prepa-workshop). Les points de vigilance et configurations recommandées sont indiquées dans la section [Configurations recommandées](https://github.com/QFTrules/qftrules.prepaworkshop/wiki/Configurations-recommandées).