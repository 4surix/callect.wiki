
Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Pour les cas des events keys, cette chose qui se produit est une touche de clavier pressée, soit une « key ».  
Il faut qu'en plus la comparaison soit vrai.  
  
Pour mieux comprendre voici à quoi ressemble un event :  

```python
$keys key__ == 'a' [
    print{"poire"}
]
```
  
On peut rajouter des parenthèses pour que cela soit mieux lisible :  

```python
$keys (key__ == 'a') [
    print{"poire"}
]
```
  
Dès que l'utilisateur appuiera sur la touche `a` **minuscule** de son clavier cela affichera `poire`.