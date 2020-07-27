# Sommaire
- [Construction](https://github.com/4surix/callect/wiki/Installation#construction)
- [Installation](https://github.com/4surix/callect/wiki/Installation#installation-windows)
- [Coloration syntaxique (ST3 et Lite)](https://github.com/4surix/callect/wiki/Installation#coloration-syntaxique)

# Construction
La version de Python utilisée l'ors de la construction est `3.6`.  
Le module utilisée pour la construction est [`pyinstaller`](https://www.pyinstaller.org/).  
  
Si vous voulez construire le langage sur Linux ou Mac _(voir Windows aussi même si cela est déjà fait)_, vous pouvez télécharger le code du langage. Puis en utilisant le cmd Windows, le shell Linux, ou autre; situez vous dans le dossier contenant le code du langage, ensuite écrivez cette commande :  
  
`pyinstaller make_exe.py --onefile --name Callect`

# Installation (Windows)

## Mettre en place le langage

🎥 [Si textuellement ce n'est pas compréhensible, regardez le tutoriel en vidéo !](https://youtu.be/TEsN8XmwXu4)

- Appuyez sur la touche `Windows` (celle avec la fenêtre) et en même temps la touche `r`.
- Ecrivez dans la fenêtre qui apparaît : `%appdata%` et appuyez sur entrée.
- Téléchargez les fichiers nécessaires ([cliquez ici pour télécharger](https://github.com/4surix/callect/releases/download/v1.0.0-pre5/CallectWindows.zip)).
- Une fois le `.zip` téléchargé, ouvrez le, et mettez le dossier `Callect` dans la fenêtre qui s'était ouverte quand vous avez écris `%appdata%`.
- Créez un raccourcie du logiciel `Callect.exe` (`Clic droit sur le logi` -> `Créer raccourcie`) puis mettez le sur le bureau _(comme ça pas besoin de faire plein de manipulation si vous voulez accéder un jour au logiciel)_.
- Et c'est bon ! 

## Associer l’extension .cal au langage

🎥 [Si textuellement ce n'est pas compréhensible, regardez le tutoriel en vidéo !](https://youtu.be/AP436Imica8)

- Si vous n'avez pas de fichier qui a comme extension `.cal` :
  - Vérifiez que vous voyez bien les extensions de fichiers affichés (`.png`, `.txt`, ect...)
  - Si vous ne les avez pas, voici un tuto : [_source_](https://www.astuces-aide-informatique.info/296/extension-fichier-windows)
      - **Windows 7** : 
        - Ouvrir l’explorateur de fichiers (ouvrir un dossier par exemple)
        - Cliquer sur l’onglet Organiser
        - Sélectionner Options des dossiers et de recherche
        - Cliquer sur l’onglet Affichage
        - Décocher la case Masquer les extensions des fichiers dont le type est connu
      - **Windows 8/10** : 
        - Ouvrir l’explorateur de fichiers (ouvrir un dossier par exemple)
        - Cliquer sur l’onglet Affichage
        - Sélectionner les Options (dans le ruban à droite)
        - Sélectionner Modifier les options des dossiers et de recherche
        - Cliquer sur l’onglet Affichage
        - Décocher la case Masquer les extensions des fichiers dont le type est connu
  - Clic droit sur le bureau ou dans un dossier
  - Cliquez sur `Nouveau`
  - Choisissez `Document texte` _(ou autre, le but c'est d'avoir un nouveau fichier)_
  - Le fichier va apparaître, effacez son nom et son extension, il faut qu'il n'y a plus de texte, puis écrivez un nom qui vous passe par la tête et à la fin écrivez `.cal`, exemple : `pouet.cal`
  - Appuyez sur entrée, un message va surement vous dire si vous êtes sûr de modifier l’extension du fichier, validez. Et c'est fini ! 
- Cliquez droit sur un fichier qui a comme extension `.cal`
- Cliquez sur `Propriété` (Tout en bas)
- Cliquez sur `Modifier` (Vers le milieu avec l'indication `S'ouvre avec`)  
- **Windows 7** :
    - Cliquez sur `Parcourir` (Tout en bas)  
- **Windows 8/10** :
    - Cliquez sur `Plus d'application`  
    - Cliquez sur `Rechercher une autre application sur ce PC` (Tout en bas)  
- Appuyez sur la barre, avec le nom des dossiers tout en haut, dans une zone vide
- Un chemin va apparaître surligné en bleu
- Effacer le chemin, remplacez le par : `%appdata%`
- Puis appuyez sur entrée et cela va vous redirigez vers un autre dossier (`Roaming`) _(si ça ne fonctionne pas, au lieu de `%appdata%` essayez d'écrire ça : `C:\Users\%USERNAME%\AppData\Roaming`)_
- Rentrez dans le dossier `Callect`
- Double cliquez sur le logiciel `Callect.exe`
- Validez/Appliquez si besoin, et voilà !

# Coloration syntaxique

- [Coloration pour Sublime Text 3](https://github.com/4surix/callect/releases/download/v1.0.0-pre5/Callect.sublime-package), à mettre dans `Packages/`.
- [Coloration pour Lite](https://github.com/4surix/callect/releases/download/v1.0.0-pre5/language_callect.lua), à mettre dans `data/plugins/`.