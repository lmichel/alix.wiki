> Dans les deux proposition, les conditions pour l'ouverture et la fermeture des tableaux ne sont pas bcp changé.
> La difference principale c'est le position de "searching list" des images et catalogues.
## Proposition 1
### 1. 3 tableaux séparés
#### 1. **Menu(À gauche)**
#### 2. **Info(le centre de bas)**
#### 3. **List searching(top-droite)**
### 2. Ouverture de chacun des panneaux

|  Menu(À gauche) |  Info(le centre de bas) |  List searching(top-droite) |
|---|---|---|
|  Cliquer le button(open) |  Cliquer button "crédit"  |  rechercher images(enter) |
|   | Cliquer button "detail" |  rechercher catalogues(enter) |
|   | Cliquer button "bookmark"  |   |
|   | Cliquer button "history"  |   |
|   | Cliquer button "edit region"  |   |
|   | Selectionner une image    |   |
|   | Selectionner une catalogue    |   |

### 3. fermeture de chacun des panneaux
|  Menu(À gauche) |  Info(le centre de bas) |  List searching(top-droite) |
|---|---|---|
|  Cliquer le button "close" |  Cliquer button "fermer"  |  Cliquer button "close" x de top-droite |
||  Cliquer n'import quelle button qui peut offrir ce panneau  |   |


![image](https://github.com/lmichel/alix/wiki/pp1.jpg)

## Proposition 2
 2 tableaux séparés
### 1. **Menu(À gauche)**
  **List searching(sous le rubrique de recherche)**
### 2. **Info(en bas)**
### 2. Ouverture de chacun des panneaux

|  Menu(À gauche) |  Info(le centre de bas) |  List searching(sous le rubrique de recherche) |
|---|---|---|
|  Cliquer le button(open) |  Cliquer button "crédit"  |  entrer mots-clé pour rechercher images |
|   | Cliquer button "detail" |  entrer mots-clé pour rechercher catalogues |
|   | Cliquer button "bookmark"  |   |
|   | Cliquer button "history"  |   |
|   | Cliquer button "edit region"  |   |
|   | Selectionner une image    |   |
|   | Selectionner une catalogue    |   |

### 3. fermeture de chacun des panneaux
|  Menu(À gauche) |  Info(le centre de bas) |  List searching(sous le rubrique de recherche) |
|---|---|---|
|  Cliquer le button "close" |  Cliquer button "fermer"  |  supprimer les mots clé dans les rubriques |
||  Cliquer n'import quelle button qui peut offrir ce panneau  |   |

![image](https://github.com/lmichel/alix/wiki/pp2.jpg)
![image](https://github.com/lmichel/alix/wiki/pp3.jpg)
![image](https://github.com/lmichel/alix/wiki/pp4.jpg)

# Commentaires de Laurent.
- C'est pas mal, il y a de l'idée, mais il faut mieux exploiter la place disponible.
  - La transparence est une bonne idée
- Il n'est pas nécessaire de vouloir absolument maximiser la partie visible du fond au détriment des panneaux.
  - Il faut garder en mémoire que dans certains cas, tu dois afficher des textes long (readme + description)
- Tu pourrais partir sur l'idée que les pastilles de couleurs sont affichées en permanence au haut de la fenêtre, quitte à en ajouter une pour la selection des HiPS
- Quand tu cliques sur une pastille, la boite d'outils correspndante s'affiche sur la fenêtre et quand tu cliques sur une demande de détail ou que tu fais une requête au MOC server une grande fenêtre couvre la totalité d'Aladin.
- De cette manière tu aurais la place pour afficher les réglages graphiques des catalogues sur le même boite que la sélection des ressources

# New proposition
8 pastilles

| 8 icons | Function | Click and open | Re-click and close |
|---|---|---|---|
| 1(pink) | localiser | TRUE (This icon can be replaced by the top-left block) | TRUE |
| 2(red) | return to center | FALSE | FALSE |
| 3(orange) | bookmark | TRUE (3 open the same block as the 4 ) | FALSE |
| 4(yellow) | history of bookmark | TRUE | TRUE |
| 5(green) | region editor | TRUE | TRUE |
| 6(purple) | Image | TRUE | TRUE |
| 7(blue) | Catalog | TRUE | TRUE |
| 8(grey) | Configuration | FALSE (The block is controlled by other buttons) | TRUE |

![image](https://github.com/lmichel/alix/wiki/2.11.jpg)

| 8 icons | Function | Click and open | Re-click and close |
|---|---|---|---|
| 1(pink) | localiser | TRUE (This icon can be replaced by the top-left block) | TRUE |


![image](https://github.com/lmichel/alix/wiki/2.2.jpg)

| 8 icons | Function | Click and open  | Re-click and close |
|---|---|---|---|
| 2(red) | return to center | FALSE | FALSE |
| 3(orange) | bookmark | TRUE (3 open the same block as the 4 ) | FALSE |
| 4(yellow) | history of bookmark | TRUE | TRUE |


![image](https://github.com/lmichel/alix/wiki/2.5.jpg)

| 8 icons | Function | Click and open  | Re-click and close |
|---|---|---|---|
| 5(green) | region editor | TRUE | TRUE |

![image](https://github.com/lmichel/alix/wiki/2.6.jpg)

| 8 icons | Function | Click and open  | Re-click and close |
|---|---|---|---|
| 6(purple) | Image | TRUE | TRUE |


![image](https://github.com/lmichel/alix/wiki/2.6.1.jpg)

| 8 icons | Function | Click and open  | Re-click and close |
|---|---|---|---|
| 7(blue) | Catalog | TRUE | TRUE |


![image](https://github.com/lmichel/alix/wiki/2.7.jpg)
### Search the catalog
![image](https://github.com/lmichel/alix/wiki/2.8.jpg)
### Show the detail , description or license
![image](https://github.com/lmichel/alix/wiki/2.9.jpg)

| 8 icons | Function | Click and open  | Re-click and close |
|---|---|---|---|
| 8(grey) | Configuration | FALSE (The block is controlled by other buttons) | TRUE |

![image](https://github.com/lmichel/alix/wiki/2.10.jpg)

Just un petit detail: le bloc de réglage de l'affichage des catalogues ne peut pas être appelé depuis une pastille car ces réglages concernent tous les catalogues affichés. Il faut que ce panneau s'affiche à partir d'une action sur un catalogue particulier. Je pense qu'il faut garder le petit engrenage attaché à chaque catalogue affiché pour ouvrir ce panneau.








