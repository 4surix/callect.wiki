## Zones
Les variables sont enregistrées par zone.  
Chaque zone correspond à une nouvelle fonction, donc à chaque fois qu'on appel une fonction on rentre dans une nouvelle zone.  
Dans cette exemple, l’accès jusqu'au `print{boom}` passe par 4 zones :
```lua
@'zkibidi' {boom} [

    print{boom}

]

@'pouet' {pouf} [
    
    @'puik' {cuik} [

        @'hiboux' {cailloux} [

            zkibidi{4}

        ]

        hiboux{3}

    ]

    puik{2}

]

pouet{1}
```

## Variable local
Les variables en arguments, déjà existant ou non dans les autres zones, sont automatiquement crées dans la zone de la fonction.  
```lua
@'zouuup' {puf} [
    
    print{puf}
]

zouuup{1}
```
Vous pouvez aussi utiliser `local` pour créer des variables localement.  
Donc si on réécris l'exemple au dessus avec `local` :  
```lua
@'zouuup' {} [

    local puf = puf
    
    print{puf}
]

puf = 1

zouuup{}
```
## Exemple
```lua
pomme = 'rouge'

banane = 'jaune'

@'wouf' {} [

    poire = 'verte'

    banane = 'mûr'
    
    local pomme = 'verte'
]

wouf{}

print{pomme} //rouge//
print{banane} //mûr//
print{poire} //Erreur, la variable n'existe pas !//
```