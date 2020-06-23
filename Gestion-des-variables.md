## Zones
Les variables sont enregistrées par zone.  
Chaque zone correspond à un nouveau objet, donc à chaque fois qu'on appel un objet on rentre dans une nouvelle zone.  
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

print{pomme} //verte//
print{banane} //jaune//
print{poire} //Erreur, la variable n'existe pas !//
```