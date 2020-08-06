## Zones
Les variables sont enregistrées par zone.  
  
Chaque zone correspond à un nouveau objet, donc à chaque fois qu'on appel un objet on rentre dans une nouvelle zone.  
   
Dans cette exemple, l’accès jusqu'au `print{boom}` passe par 4 zones :
```lua
@'zkibidi' {boom} [
    print{boom}
]

@'hiboux' {cailloux} [
    zkibidi{4}
]

@'puik' {cuik} [
    hiboux{3}
]

@'pouet' {pouf} [
    puik{2}
]

pouet{1}
```
Pour le voir encore mieux, si on remplace `print{boom}` par [`print{vars{}}`](https://github.com/4surix/callect/wiki/Fonctions-natives#vars) cela affichera:
```
{
    {'boom'=4},
    {'cailloux'=3}, 
    {'cuik'=2}, 
    {'pouf'=1}, 
    {'zkibidi'=<Objet zkibidi>, 'hiboux'=<Objet hiboux>, 'puik'=<Objet puik>, 'pouet'=<Objet pouet>}
}
```
Il y a bien les 4 zones des objets et la zone du début.  
  
## Variable local
Les variables en arguments, déjà existant ou non dans les autres zones, sont automatiquement crées dans la zone de la fonction.  
De même pour les variables créer à l'intérieur.  
```lua
@'zouuup' {puf} [

    paf = 2
    
    print{puf, paf}
]

zouuup{1}
```
 
## Exemple
```lua
pomme = 'rouge'

banane = 'jaune'

@'wouf' {} [

    poire = 'verte'

    banane = 'mûr'
    
    global pomme = 'verte'
]

wouf{}

pomme == 'verte' //et pas rouge//
banane == 'jaune' //et pas mûr//
poire //Erreur, la variable n'existe pas !//
```