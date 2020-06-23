Cela vérifie si la variable, ou l'item/index d'un objet, existe. Si ce n'est pas le cas, il ignore et passe au prochain élément jusqu'à trouver quelque chose qui existe. Si rien n'existe il lève une l'erreur [AllNonexistent](https://github.com/4surix/callect/wiki/Erreurs#allnonexistent).  
  
Exemple pour comprendre :
```java
pomme = poire ? pouf ? 1
```
  
Cela vérifie si `poire` existe, si il existe sa valeur est affectée à `pomme`, sinon il passe à `pouf`; si cette variable `pouf` existe il affecte sa valeur à `pomme`, sinon il passe à `1` et comme c'est un objet cela est automatiquement affecté à `pomme`.  
  
Même exemple mais avec une capture d'erreur : 
```python
try pomme = poire
except NotDefined [
    try pomme = pouf
    except NotDefined [
        pomme = 1
    ]
]
```
  
Comme vous pouvez le voir c'est plus long à écrire et ça fait un gros truc moche.  
  
Et c'est fonctionnelle aussi pour les items/indexs :
```js
poire = {'type'='fruit'}

poire.couleur = poire.couleur ? 'verte'

print{poire.couleur}
```
  
Cela remplace ça : 
```js
poire = {'type'='fruit'}

if !('couleur' in poire.indexs{}) [
    poire.couleur = 'verte'
]

print{poire.couleur}
```