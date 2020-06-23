Il y a différentes opérations disponible pour les calculs, les voici :  

## +

Bien évidement l'addition.  
Exemple :  
```lua
pouet = 1 + 2 + 3
```  
Résultat : `6`  

## -
Puis la soustraction.  
Exemple :  
```lua
pouet = 1 - 2 - 3
```  
Résultat : `-4`  

## *
Et voilà la multiplication.  
Exemple :  
```lua
pouf = 1 * 2 * 3
```  
Résultat : `6`  

## /
Et maintenant la division !  
Exemple :  
```lua
paf = 1 / 2 / 3
```  
Résultat : `0.166666666...`  

## %
Puis le modulo, le reste d'une division !  
Exemple :  
```lua
puf = 1 % 2 % 3
```
Résultat : `1`  

## ^
Le signe de la puissance !   
Exemple :  
```lua
pif = 2 ^ 3
```
Résultat : `8`  

## V
Le symbole pour les racines, et j'ai bien dit **racines**, pas racine carré.  
Pourquoi avoir choisie `V` ? Parce que c'est ce qu'on obtient quand on retourne `^`, et que c'est le plus ressemblant de `√`.  
Pour faire une racine carré il suffit de mettre 2, pour une racine au cube 3, ect, vous avez compris.  
`9 V 2` = `3` (racine carré de 9, c'est 3), `6 ^ 4 V 4` = `6`  
Exemple :  
```lua
pof = 16 V 2 V 2
```
Résultat : `1`  
  
_Attention à bien mettre au moins un espace avant et après `V`, sinon cela ne fonctionnera pas._  
✔️
```
6 V 6
a V b
OBJET_NOUV V 14
9     V   3
resultat = 123
           V 567
```  
❌
```
6V6
a Vb
OBJET_NOUVV 14
``` 