## Explication

Les comparaisons comme son nom l'indique compare 2 éléments, et renvoie un `pos` qui vaut `1` si la comparaison est vrai ou `nul` si la comparaison est fausse

Par exemple :  
`1 < 5` renvoie un bool qui vaut 1  
`"p" inn {"f", "l"}` renvoie un bool qui vaut 0  

## Toutes les comparaisons :  

### Comparaison de bool :  

- **`&`** : Tout les 2 vrai
- **`&&`** : Tout les 2 vrai ou faux
- **`|`** : Soit l'un des 2
- **`||`** : Soit l'un des 2, mais pas les 2  

| | | | | |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| `A` | 0 | 1 | 0 | 1 |
| `B` | 1 | 0 | 0 | 1 | 
| `A & B` | 0 | 0 | 0 | 1 |
| `A && B` | 0 | 0 | 1 | 1 |
| <code>A &#124; B</code> | 1 | 1 | 0 | 1 |  
| <code>A &#124;&#124; B</code> | 1 | 1 | 0 | 0 | 

### Comparaison de valeur :   

- **`>`** : Supérieur  
- **`=>`** : Egal ou supérieur
- **`<`** : Inférieur  
- **`<=`** : Inférieur ou égal  
- **`==`** : Même valeur
- **`===`** : Même objet
- **`in`** : Element est dedans
- **`popin`** : Index est dedans, si oui le retire
- **`remin`** : Element est dedans, si oui le retire

|  |   |   |   |   |   |  | | |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | - |
| `A`  | "pouf"  | "paf"  | 5  | -6  | -2 | 145.6  |
| `B` | "pouf"  | "puf"  | 5  | 7  | -9 | {89.6} |
| `A < B`  | X  | X  | 0 | 1 | 0 | X |
| `A <= B`  | X | X  | 1  | 1  | 0 | X  |
|  `A > B` | X  |  X | 0  | 0  | 1 | X  |
|  `A => B` | X  | X  | 1  | 0 | 1 |  X |
| `A in B`  | 1  | 0  |  X |  X | X | 0  |
|  `A == B` |  1 | 0  | 1  | 0  | 0  | 0 | 