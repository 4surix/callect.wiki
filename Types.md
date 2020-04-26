  
## commentaire
- Exemple : `//Bla bla bla bla car//`
- Explication :  
Ce n'est pas un type, mais il faut savoir que tout ce qui se trouve à l'intérieur d'un commentaire est ignoré.  
  
## txt

- Exemple : `"Pomme de terre"`  ou `'Pomme de terre'`
- Explication :  
Le type txt c'est du texte tout simplement, on peut mettre tout est n'importe quoi dedans, sauf la balise car cela va fermer le txt. Pour contrer ça il faut utiliser `\` juste avant la balise pour l'ignorer.
Vous pouvez aussi utiliser les retours à la ligne `\n` et les tabulations `\t`.  
- Méthodes :
    - `.split{sep:txt}`
    - `.upper{}`
    - `.lower{}`
- Méthodes spéciales :
	- `add__`
	- `mul__` 
	- `in__`
	- `ega__`
	- `call__`
- Code : 
```lua
pouf = "Hiboux"
pouf = "Peop \"Pouap\" pop"
pouf = "nani".upper{} //NANI//
```  

## pos

- Exemple : `123`  
- Explication :  
Ce sont les nombres positifs, ils peuvent s'additionner, se soustraire, être entiers ou décimaux, bref ce sont des nombres. Si on l'appel cela l'incrémente de 1, et si vous voulez un incrément précis il suffit de passez un pos en paramètre.
- Méthodes spéciales :
	- `inf__`
	- `inf_ega__`
	- `ega__`
	- `sup_ega__`
	- `sup__`
	- `add__`
	- `sub__`
	- `mul__`
	- `div__`
	- `mod__`
	- `exp__`
	- `rac__`
	- `call__`
- Code : 
```lua
pouet = 123
pouet{} //124//
```  

## neg
 
- Exemple : `-456`  
- Explication :  
Pareil que le type pos mais cela concerne les nombres négatifs. Sauf que cette fois, si on l'appel cela le décrémente de 1, et si vous voulez un décrément précis il suffit de passez un neg en paramètre.
- Méthodes spéciales :
	- `inf__`
	- `inf_ega__`
	- `ega__`
	- `sup_ega__`
	- `sup__`
	- `add__`
	- `sub__`
	- `mul__`
	- `div__`
	- `mod__`
	- `exp__`
	- `rac__`
	- `call__`
- Code : 
```lua
pouet = -456
pouet{} //-455//
```  

## nul
 
- Exemple : `0`  
- Explication :  
C'est tout simplement le chiffre `0` et c'est le **seul** type du langage qui vaut faux.
- Méthodes spéciales :
	- `inf__`
	- `inf_ega__`
	- `ega__`
	- `sup_ega__`
	- `sup__`
	- `add__`
	- `sub__`
	- `mul__`
	- `div__`
	- `mod__`
	- `exp__`
	- `rac__`
	- `call__`
- Code : 
```lua
pouet = 0
```  

## table  
 
- Exemple : `{"pouet"=12}`  
- Explication :  
Le type table permet de contenir des objets indexés par un index. 
- Méthodes:
	- `add{obj}`
	- `rem{obj}`
	- `remall{obj}`
	- `pop{index}`
	- `join{value:txt}`
	- `index{value}`
	- `indexs{}`
	- `value{index}`
	- `values{}`
- Méthodes spéciales :
	- `in__`
	- `popin__`
	- `remin__`
	- `ega__`
	- `call__`
- Code: 
```lua
hiboux = {1, 2, 3}
hiboux{4, 5, 6} //{1, 2, 3, 4, 5, 6}//
hiboux = {"pomme"=23, "flute"="zut"}
hiboux = {56, "pouet", 456="rouge", -98, "pomme"="verte"}
hiboux = {"pomme"="fraise"="cerise"="rouge"}
print{hiboux} //
{
	"pomme"="rouge",
	"fraise"="rouge",
	"cerise"="rouge"
}
//
```  

## objet
 
- Exemple : `@'pouet' []`  
- Explication :  
C'est à la fois un objet et une fonction. L'ors de son appel, le code dans le bloc (entre crochet) est déclenché, puis si cela ne retourne rien, une instance de cette objet est renvoyée. 
- Méthodes spéciales :
	- `call__`
- Code: 
```lua
@'patatie' self {pouf} [
    self.piaf = pouf
]

patatie{12345}
```