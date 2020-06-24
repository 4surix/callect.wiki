## import
  
Voir [les importations]().

## type
  
Retourne l'objet type de l'objet.  

```lua
pouet = "a"
txt = type{pouet}
"1" == txt{1}
```

## int
  
Transforme un chiffre décimale en entier.

```lua
int{4.7} == 4
```
  
## float
  
Transforme un chiffre entier en décimale.

```lua
float{5} == 5.0
```
  
## print
  
Affiche l'élément.

```lua
print{'Piou piou piou'}
```
  
On peut aussi le positionner précisément dans la console : 
```lua
print{'e', 'x'=2, 'y'=1}
```
Affiche `aecd`.
  
## printANSI
  
Affiche du texte en plus d'être compatible avec les séquences d'échappement ANSI. Il y a aussi le module `ansi` à disposition.
  
```lua
ANSI = import{'ansi'}
printANSI{ANSI.FG.red, "pomme", ANSI.FG.reset}
```
  
## input
  
Demande une information à l'utilisateur.

```lua
choix = input{'Que veut tu manger ?'}
```
  
## now
  
Renvoie un type [table](https://github.com/4surix/callect/wiki/Types#table) contenant dans l'ordre : l'année, le mois, le jour, l'heure, les minutes, les secondes. Tout ses élément sont de type [pos](https://github.com/4surix/callect/wiki/Types#pos).

```lua
now{} == {2020, 04, 26, 18, 34, 44}
```

`now` posséde aussi une méthode `.time{}` qui renvoie un type [pos](https://github.com/4surix/callect/wiki/Types#pos) corespondant au temps UTC en seconde.

```lua
now.time{} == 159303455.1961
```
  
## stop
  
Arrête le programme pendent un nombre de seconde définie.

```lua
repeat 20 [
    stop{1}
]
//20 secondes plus tard//
```
  
## len
  
Renvoie la longueurs d'un objet.

```lua
len{'abc'} == 3
```
  
## open
  
Pour ouvrir des fichiers. Pour plus d'info voir [Gestion des fichiers](https://github.com/4surix/callect/wiki/Gestion-des-fichiers).  

```lua
piaf = open{'piaf.txt', 'write'}
piaf.write{'cui cui cui'}
piaf.close{}
```
  
## random
  
Génère un nombre aléatoire entre 2 nombres **entiers**.

```lua
nbr_alea = random{3, 6}
```

## nbr
  
Objet du type `nbr`; le type parent de [pos](https://github.com/4surix/callect/wiki/Types#pos), [neg](https://github.com/4surix/callect/wiki/Types#neg) et [nul](https://github.com/4surix/callect/wiki/Types#nul).

```lua
pouet:nbr = "123"
type{pouet} == pos
```
  
## pos
  
Objet du type [pos](https://github.com/4surix/callect/wiki/Types#pos).
  
## neg
  
Objet du type [neg](https://github.com/4surix/callect/wiki/Types#neg).
  
## nul
  
Objet du type [nul](https://github.com/4surix/callect/wiki/Types#nul).
  
## txt
  
Objet du type [txt](https://github.com/4surix/callect/wiki/Types#txt).
  
## tbl
  
Objet du type [tbl](https://github.com/4surix/callect/wiki/Types#table).