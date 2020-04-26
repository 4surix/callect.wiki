## import
  
Voir [les importations]().

## type
  
Retourne l'objet type de l'objet.  

```lua
pouet = "a"
txt = type{pouet}
paf = txt{1}
```

## int
  
Transforme un chiffre décimale en entier.

```lua
int{4} == 4.0
```
  
## float
  
Transforme un chiffre entier en décimale.

```lua
float{5.7} == 5
```
  
## print
  
Affiche l'élément.

```lua
print{'Piou piou piou'}
```

## input
  
Demande une information à l'utilisateur.

```lua
choix = input{'Que veut tu manger ?'}
```
  
## now
  
Renvoie un type [table]() contenant dans l'ordre : l'année, le mois, le jour, l'heure, les minutes, les secondes. Tout ses élément sont de type [pos]().

```lua
now{} == {2020, 04, 26, 18, 34, 44}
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
  
## open
  
Pour ouvrir des fichiers.

```lua
piaf = open{'piaf.txt', 'write'}
piaf.write{'cui cui cui'}
piaf.close{}
```
  
## random
  
Génère un nombre aléatoire entre 2 nombres.

```lua
nbr_alea = random{3, 6}
```

## nbr
  
Objet du type [nbr]().
  
## pos
  
Objet du type [pos]().
  
## neg
  
Objet du type [neg]().
  
## nul
  
Objet du type [nul]().
  
## txt
  
Objet du type [txt]().
  
## tbl
  
Objet du type [tbl]().