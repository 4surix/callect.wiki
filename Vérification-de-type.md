La vérification de type permet de vérifier si la valeur que l'ont assigne à une variable, ou la valeur que retourne une variable, correspond a ce type. Si il ne correspond pas il le convertie.
  
```lua
pouet:pos = input{">> "}
pouf = pouet + 10
print{"Cela fait: " + pouf:txt}
```

La ligne 1, affecte la valeur que renvoie `input` à la variable `pouet`, et l'ors de l'affectation cela vérifie si cette valeur est de type [pos](), sinon il convertit la valeur.  
La ligne 2, affecte le résultat de l'addition `pouet + 10` à la variable `pouf`.  
La ligne 3, concatène le texte `"Cela fait: "` avec la valeur de la variable `pouf` qui est converti en un type [txt]() si ce n'est pas déjà un type [txt]().  
  
Le code ci dessous fait exactement la même chose que le code au dessus :
```lua
pouet = pos{input{">> "}}
pouf = pouet + 10
print{"Cela fait: " + txt{pouf}}
```
  
**Quel est la différence alors ?**  
  
- Déjà, `pouet = pos{input{">> "}}` est plus lent car il fait un appel, contrairement à `pouet:pos = input{">> "}` qui fait juste une comparaison.  
- De plus, `pouet = pos{input{">> "}}` convertie quoi qu'il arrive l'objet, alors que `pouet:pos = input{">> "}` convertie seulement si ce n'est pas un type [pos]().  
  
