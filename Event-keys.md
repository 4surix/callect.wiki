
Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Pour les cas des events keys, cette chose qui se produit est une touche de clavier pressée, soit une « key ».  

Pour mieux comprendre voici à quoi ressemble un event :  

```python
event keypress 'a' [
    print{"poire"}
]
```
  
Si on traduit cette event, cela donne : dès que l'utilisateur appuiera sur la touche `a` **minuscule** de son clavier cela affichera `poire`.  
  
On peut rajouter une condition si besoin :  

```python
event keypress 'a' (pomme == 'verte') [
    print{"poire"}
]
```
  
  
### Touches disponible : 
| Touches | Description |
| ------- | ----------- |
|  `a-z`  | Toute les touches de `a` à `z` minuscule. |
|  `A-Z`  | Toute les touches de `A` à `Z` majuscule. |
|  `0-9`  | Tout les chiffres de `0` à `9` |
|`F1-F12` | Toutes les touches fonction de `F1` à `F12` |
|`Escape` | Touche échappe |
|`Return` | Touche entrée |
|`Up`     | Touche flèche du haut |
|`Down`   | Touche flèche du bas |
|`Left`   | Touche flèche de Gauche |
|`Right`  | Touche flèche de Droite |
|`Tab`    | Touche Tabulation |
|`Delete` |  |
|`Insert` |  |
|`Begin`  |  |
|`End`    |  |
|`PageUp` |  |
|`PageDown`  |  |
|`BackSpace`  |  |