Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Pour le cas des `event changes`, cette chose qui se produit est une affectation de variable.  
  
Pour mieux comprendre voici à quoi ressemble :  

```python
event changevars pouet == 1 [
    print{"poire"}
]
```
L'événement est déclenché quand `pouet` est affectée (en faisant `pouet = 1` par exemple), et ensuite si `pouet` est égal à 1, alors cela affiche `poire`.  
  
Les gens confondent souvent avec l'instruction conditionnel `if`, mais ce n'est pas vraiment pareil.  
  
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
event changevars (pomme == "a" | pomme == 1) [
    print{"pouf"}
]

pomme = "a"

pomme = 1
```

Cela affichera bien 2 fois `pouf` comme l'autre exemple.  
  
Vous pouvez aussi utiliser des `RedirecPoint`.  
Exemple :
```python
event changevars (arbre.branches == 12) [
    print{"pouf"}
]

arbre = {}
arbre.branches = 12
```
  
### Résumé  
  
**Les instructions conditionnelles et les événements (précisément `changevars`) on donc la même fonction : celle d’exécuter le code contenue dans leur bloc si leur comparaison son vrai; mais leur utilisation sont différente.**  
  
  
> Pour cette fonctionnalité, je me suis inspirée des `Souffleurs` en [`Linotte`](http://langagelinotte.free.fr/wordpress/) qui allaient malheureusement disparaître dans la version 3.0 du langage et que je trouve génial; même si il y a des truc que je n'aimais pas, comme le fait qu'on ne pouvait mettre qu'une seul action, qu'on ne pouvez pas en faire de globale, ou que cela se déclenchait pour le changement de valeur de n'importe quel variables et pas seulement celles dans les comparaisons.  