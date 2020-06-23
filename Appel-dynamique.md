Si vous ne le saviez pas, pour appeler un objet il suffit d'ajouter `{}` après.  
Je n'ai pas choisie ses symboles au hasard, car c'est littéralement un type [table](https://github.com/4surix/callect/wiki/Types#table) qui est créer.  
  
Donc dans `pouet{1, 2}`, la partie `pouet` est une variable et la partie `{1, 2}` est un type [table](https://github.com/4surix/callect/wiki/Types#table) contenant 2 type [pos](https://github.com/4surix/callect/wiki/Types#pos) valant 1 et 2.  
  
Pour résumer, lorsque vous appelez un objet, vous créez un type [table](https://github.com/4surix/callect/wiki/Types#table) qui sera utilisé pour définir les arguments.  
  
Ce qui fait qu'on peut pousser un peut plus loin. Et utiliser n'importe quel objet de type [table](https://github.com/4surix/callect/wiki/Types#table) pour appeler un objet.  
  
Pour cela il suffit d'attacher avec le signe `~` une variable qui renvoie vers un type [table](https://github.com/4surix/callect/wiki/Types#table).  
  
Voici un exemple : 
```lua
puik = {1, 2, 3}

print~puik
```
Cela fait la même chose que : 
```lua
print{1, 2, 3}
```

Encore un exemple qui montre plus de chose possible : 
```lua
params = {"a", 12}

if len{params} == 2 [
    params.add{5}
]

params.sep = ' | '

print~params
```