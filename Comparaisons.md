## Explication

Les comparaisons comme son nom l'indique compare 2 éléments, et renvoie un type [pos](https://github.com/4surix/callect/wiki/Types#pos) qui vaut `1` si la comparaison est vrai ou [nul](https://github.com/4surix/callect/wiki/Types#nul) si la comparaison est fausse.

Par exemple :  
- `1 < 5` renvoie un [pos](https://github.com/4surix/callect/wiki/Types#pos) qui vaut 1  
- `"p" in {"f", "l"}` renvoie un [nul](https://github.com/4surix/callect/wiki/Types#nul)  

## Toutes les comparaisons :  

### Comparaison de bool :  

- **`&`** : Tout les 2 vrai
- **`&&`** : Tout les 2 vrai ou faux
- **`|`** : Soit l'un des 2
- **`||`** : Soit l'un des 2, mais pas les 2  

| `A`<br>`B` | 0 <br> 1 | 1 <br> 0 | 0 <br> 0 | 1 <br> 1 |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| `A & B` | 0 | 0 | 0 | 1 |
| `A && B` | 0 | 0 | 1 | 1 |
| <code>A &#124; B</code> | 1 | 1 | 0 | 1 |  
| <code>A &#124;&#124; B</code> | 1 | 1 | 0 | 0 | 

### Comparaison de valeur :   

- **`>`** : Supérieur  
- **`>=`** : Égal ou supérieur
- **`<`** : Inférieur  
- **`<=`** : Inférieur ou égal  
- **`==`** : Même valeur
- **`in`** : Élément est dedans
- **`popin`** : Index est dedans, si oui le retire
- **`remin`** : Élément est dedans, si oui le retire

| `A` <br> `B`| "pouf" <br> "pouf"  | "paf" <br> "puf"  | 5 <br> 5 | -6  <br> 7  | -2  <br> -9.7 | 1  <br> {89.6} |
| ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | 
| `A < B` | X  | X  | 0 | 1 | 0 | X |
| `A <= B` | X | X  | 1  | 1  | 0 | X  |
| `A > B` | X  |  X | 0  | 0  | 1 | X  |
| `A >= B` | X  | X  | 1  | 0 | 1 |  X |
| `A in B` | 1  | 0  |  X |  X | X | 0  |
| `A == B` |  1 | 0  | 1  | 0  | 0  | 0 | 
| `A popin B` | X | X  |  X |  X | X | 1  |
| `A remin B` |  1 | 0  | X  | X  | X  | 0 | 