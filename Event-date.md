
Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Pour les cas des events date, cette chose qui se produit est un changement de date/heure.  
Il faut qu'en plus la comparaison soit vrai.  
  
Pour mieux comprendre voici à quoi ressemble un event date :  

```python
$date date__ == {2020, 5, 27, 22, 41, 13} [
    print{"poire"}
]
```
  
On peut rajouter des parenthèses pour que cela soit mieux lisible :  

```python
$date (date__ == {2020, 5, 27, 22, 41, 13}) [
    print{"poire"}
]
```
  
Dès qu'il sera le 27 mai 2020 et 22h41 et 13 secondes, cela affichera `poire`.