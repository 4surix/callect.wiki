
Pour importer un module dans votre programme il faut écrire `import{module}`.  

`import` est du coup une fonction intégrée de base, qui prend en paramètre un type [txt](https://github.com/4surix/callect/wiki/Types#txt).  

Cela retourne un type [table](https://github.com/4surix/callect/wiki/Types#table) contenant toute les variables du module importé, mais aussi les « glisses » dans le fichier qui les importe.  

Il est important de savoir que le chemin de base est celui du dossier où le fichier est lancé.  
  

Un exemple pour comprendre, nous avons l’arborescence suivante :
```
- Bureau
|- pouet
 |- pomme
  |- piaf.cal
  |- pouf.cal
  |- patatie
   |- hiboux.cal
```

Dans le fichier `piaf.cal` il y a :
```lua
import{'pouf'}
print{fraise}
```

Dans le fichier `pouf.cal` il y a :
```lua
fraise = 'rouge'
```

Dans le fichier `hiboux.cal` il y a :
```lua
piaf = import{'piaf'}
```

Si vous lancez le fichier `piaf.cal`, cela va importer le fichier `pouf.cal` avec `import{'pouf'}` (on notera qu'il ne faut pas mettre l’extension) et renvoyer une table avec les variables, donc cela va ressembler à `{'fraise'='rouge'}` et rajouter en plus ses variables dans le fichier.   
  
Et si on veut importer le fichier `hiboux.cal` dans le dossier `pouf` ?  
  
Il suffit d'écrire le dossier avant le module, suivit d'une barre oblique, donc c'est à dire `import{'patatie/hiboux'}`.  
