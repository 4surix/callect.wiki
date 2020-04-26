
## Events
  
Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Vu que nous comme en programmation, cette chose qui se produit est un changement de valeur d'une variable.  
  
Ou plus précisément lorsque ce changement de valeur rend vrai une comparaison.  
  
Pour mieux comprendre voici à quoi ressemble un event :  

```python
§ pouet == 1 [
    print{"poire"}
]
```
  
Enfaîte oui c'est comme une condition on a juste remplacée `if` par `§`.  
  
Mais ce n'est pas vraiment pareil.  
Une condition s'effectue de façons impérative, donc à la suite, comme dans :
```python
pomme = "a"

if pomme == "a" [
    print{"pouf"}
]

pomme = 1

if pomme == 1 [
    print{"pouf"}
]
```  
  
Alors qu'un event, c'est pour tout le programme et ce n'est pas impératif.  
Voici le même exemple juste au dessus mais avec un event :  
```python
§ pomme == "a" | pomme == 1 [
    print{"pouf"}
]

pomme = "a"

pomme = 1
```

Cela affichera bien 2 fois `pouf` comme l'autre exemple.  
   

**Les conditions et les événements on donc la même fonction : celle d'excuter le code contenue dans leur bloc si leur comparaison son vrai; mais leur utilisation sont différente.**  
  

> Pour cette fonctionnalité, je me suis inspiré des `Souffleurs` en [`Linotte`](http://langagelinotte.free.fr/wordpress/) qui allaient malheureusement disparaître dans la version 3.0 du langage et que je trouve génial; même si il y a des truc que je n'aimais pas, comme le fait qu'on ne pouvait mettre qu'une seul action, qu'on ne pouvez pas en faire de globale, ou que cela se déclenchait pour le changement de valeur de n'importe quel variables et pas seulement celles dans les comparaisons.  
  
## Vérification d’existence
  
Pour cette fonctionnalité c'est simple, cela vérifie si la variable ou l'item/index d'un objet existe, et si ce n'est pas le cas, il ignore et remplace par la valeur que vous avez mise.  
  
C'est un peut un raccourcie d'une capture d'erreur mais seulement pour les variables et item.  
  
Exemple pour comprendre :
```java
pomme = poire ? pouf ? 1
```
  
Cela vérifie si `poire` existe, si il existe sa valeur est affectée à `pomme`, sinon il passe à `pouf`; si cette variable `pouf` existe il affecte sa valeur à `pomme`, sinon il passe à `1` et comme c'est un objet cela est automatiquement affecté à `pomme`.  
  
Même exemple mais avec une capture d'erreur : 
```python
try pomme = poire
except NotDefined [
    try pomme = pouf
    except NotDefined [
        pomme = 1
    ]
]
```
  
Comme vous pouvez le voir c'est plus long à écrire et ça fait un gros truc moche.  
  
Et c'est fonctionnelle aussi pour les items/indexs :
```js
poire = {'type'='fruit'}

poire.couleur = poire.couleur ? 'verte'

print{poire.couleur}
```
  
Cela remplace ça : 
```js
poire = {'type'='fruit'}

if !('couleur' in poire.indexs{}) [
    poire.couleur = 'verte'
]

print{poire.couleur}
```