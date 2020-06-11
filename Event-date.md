
Les events, ou événements, se déclenche lorsque que quelque chose se produit.  
Pour les cas des `event date`, cette chose qui se produit est un changement de date/heure.  
Il faut qu'en plus la comparaison soit vrai.  
Une fois ces conditions remplis, cela créer des variables que vous pouvez utiliser :  
- `an`, `año`, `year`
- `mois`, `mes`, `month`
- `jour`, `dia`, `day`
- `heure`, `hora`, `hour`
- `minute`, `minuto`
- `seconde`, `segundo`, `second`  
  
Les variables sont disponibles en plusieurs langue parce que j'avais envie.  
  
Pour mieux comprendre voici à quoi ressemble un `event date` :  

```python
event date an == 2020 & mois == 6 [
    print{"poire"}
]
```
  
On peut rajouter des parenthèses pour que cela soit mieux lisible :  

```python
event date (an == 2020 & mois == 6) [
    print{"poire"}
]
```
  
Si on traduis l'event, cela donne : tant que l'on sera en juin 2020, cela affichera `poire`.  