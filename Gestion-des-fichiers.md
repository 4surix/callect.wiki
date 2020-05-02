## Fonctions

### open{chemin, mode}

C'est une [fonction native](https://github.com/4surix/callect/wiki/Fonctions-natives#open).  
Permet d'ouvrir un fichier.  
Renvoie un type `fichier`.

#### chemin:[txt](https://github.com/4surix/callect/wiki/Types#txt)

Chemin du fichier.  

Si nous ouvrons un programme qui se situe dans `C:/Users/Asurix/Desktop/` et qui veut ouvrir le fichier `pomme.txt` situé au même endroit que le programme, chemin vaudra :
- Global : `C:/Users/Asurix/Desktop/pomme.txt`
- Local : `pomme.txt`

#### mode:[txt](https://github.com/4surix/callect/wiki/Types#txt)

Mode d'ouverture du fichier.
- `read`, pour lire le ficher.
- `write`, pour écrire le fichier.
- `new`, pour créer le fichier.

### `fichier`.write{données}

Permet d'écrire dans un fichier.

#### données:[txt](https://github.com/4surix/callect/wiki/Types#txt)

Ces données remplaceront l'ancien contenue du fichier.

### `fichier`.read{}

Permet de lire le fichier.  
Renvois un type [txt](https://github.com/4surix/callect/wiki/Types#txt), qui correspond au contenue du fichier.

### `fichier`.readto{variable}

Permet de lire le fichier.

#### variable:[txt](https://github.com/4surix/callect/wiki/Types#txt)

Les données du fichier, de type [txt](https://github.com/4surix/callect/wiki/Types#txt), seront dans la variable créer ayant le nom définie par l'argument `variable`.

### `fichier`.close{}

Permet de fermer le fichier.
Très important pour que le fichier soit utilisé par d'autre programme.

## Exemple

```python
try fichier = open{'cuik.txt', 'write'}
except FileNotFound [
    fichier = open{'cuik.txt', 'new'}
]

fichier.write{'skibidi wapapapa skibidi wapapapapa'}
fichier.close{}

fichier = open{'cuik.txt', 'read'}
data = fichier.read{}
fichier.close{}

print{data}

open{'cuik.txt', 'write'}
.write{'skibidi wapapapapapapa skibidi papa skibidi boom boom aie'}
.close{}

open{'cuik.txt', 'read'}
.readto{'lollybomb'}
.close{}

print{lollybomb}
```