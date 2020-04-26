
Pour importer un module dans votre programme il faut écrire `import{module}`.  

`import` est du coup une fonction intégrée de base, qui prend en paramètre un type `txt`.  

Cela retourne un type `table` contenant toute les variables du module importé.  

Il est important de savoir que le chemin de base est celui du dossier où le fichier est lancé.  
  

Un exemple pour comprendre, nous avons l'arborecence suivante :
```
- Bureau
|- pouet
 |- pomme
  |- piaf.cal
  |- pouf.cal
  |- pouf
   |- hiboux.cal
```

Dans le fichier `piaf.cal` il y a :
```lua
pouf = import{'pouf'}
```

Dans le fichier `pouf.cal` il y a :
```lua
fraise = 'rouge'
```

Dans le fichier `hiboux.cal` il y a :
```lua
piaf = import{'piaf'}
```

Si vous lancez le fichier `piaf.cal`, cela va importer le fichier `pouf.cal` avec `import{'pouf'}` (on notera qu'il ne faut pas mettre l'extention) et renvoyer une table avec les variables, donc cela va ressembler à `{'fraise'='rouge'}`.   
  
Et si on veut importer le fichier `hiboux.cal` dans le dossier `pouf` ?  
  
Il suffit d'écrire le dossier avant le module, suivit d'une barre oblique, donc c'est à dire `import{'pouf/hiboux'}`.  
