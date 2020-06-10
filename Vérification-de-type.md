## Explication
La vérification de type permet de vérifier si la valeur que l'ont assigne à une variable, ou la valeur que retourne une variable, correspond a ce type. Si il ne correspond pas il le convertie.
  
Exemple :
```lua
pouet:pos = input{">> "}
pouf = pouet + 10
print{"Cela fait: " + pouf:txt}
```
  
La ligne 1, affecte la valeur que renvoie `input` à la variable `pouet`, et l'ors de l'affectation cela vérifie si cette valeur est de type [pos](https://github.com/4surix/callect/wiki/Types#pos), sinon il convertit la valeur.  
La ligne 2, affecte le résultat de l'addition `pouet + 10` à la variable `pouf`.  
La ligne 3, concatène le texte `"Cela fait: "` avec la valeur de la variable `pouf` qui est converti en un type [txt](https://github.com/4surix/callect/wiki/Types#txt) si ce n'est pas déjà un type [txt](https://github.com/4surix/callect/wiki/Types#txt).  
  
  
Le code ci dessous fait exactement la même chose que le code au dessus :
```lua
pouet = pos{input{">> "}}
pouf = pouet + 10
print{"Cela fait: " + txt{pouf}}
```
   
### Quel est la différence ?  
  
- Déjà, `pouet = pos{input{">> "}}` est plus lent car il fait un appel, contrairement à `pouet:pos = input{">> "}` qui fait juste une comparaison a l'intérieur du langage.  
- De plus, `pouet = pos{input{">> "}}` convertie toujours l'objet, alors que `pouet:pos = input{">> "}` convertie seulement si ce n'est pas un type [pos](https://github.com/4surix/callect/wiki/Types#pos), cela évite donc des conversions inutiles.  

## Comment ça fonctionne pour les types personnalisés ?

Si vous faite vos propres type, il faut du coup faire comme ça : 
```lua
@'int' {value
    @'obj__' self parent [return parent.value] 
    @'add__' self parent {value} [return parent.value + value]
} [
    self.value:nbr = (value:txt).split{'.'} # 1
]

pouf:int = 4.67
pouf + 1 == 5
```

## Conclusion
  
La vérification de type permet de passer rapidement un objet d'un type à un autre si il n'est pas déjà du type indiqué.  
  