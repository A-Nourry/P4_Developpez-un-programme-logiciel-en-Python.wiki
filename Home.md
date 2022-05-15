# Welcome to the wiki!


## Comment démarrer l'application de tournoi d'échecs:

- __Pré-requis : [Python](https://www.python.org/) doit être installé sur votre système__


Tout d'abord, [téléchargez](https://github.com/A-Nourry/P4_Developpez-un-programme-logiciel-en-Python/archive/refs/heads/main.zip) et décompressez le dossier du code avant de passer aux étapes suivantes.

### 1 . Environnement virtuel

Avant de pouvoir exécuter correctement l'application, il faut créer un environnement virtuel.

Pour commencer, ouvrez le terminal,
allez dans le dossier que vous avez téléchargé
(ce n'est pas obligatoire, mais préférable pour vous y retrouver) et tapez la commande suivante :

`python -m venv env`


Exemple :
```
C:\BooksOnline>python -m venv env
```


Cette commande permet de créer l'environnement virtuel **env** et également un dossier **env** dans le répertoire dans lequel vous vous trouvez.

Maintenant que l'environnement virtuel est créé, il faut l'activer. Pour cela tapez la commande suivante :

Mac/Linux: `source env/bin/activate`

Si vous êtes sur Windows il faut exécuter le fichier **activate.bat** qui se trouve dans **env/Scripts/** en tapant directement `env\Scripts\activate.bat`

### 2 . Installation des paquets du fichier _requirements.txt_

Pour que les scripts python puissent correctement s'exécuter vous aurez besoin d'installer les paquets se trouvant dans le fichier **requirements.txt**


Une fois que l'environnement virtuel est bien activé, assurez-vous d'être dans le dossier que vous avez téléchargé,
là où se trouve le fichier **requirements.txt** et tapez la commande :

`pip install -r requirements.txt`

Vous pouvez vérifier que les paquets sont bien installé avec la commande :

`pip freeze`

### Maintenant, vous pouvez démarrer l'application avec succès en exécutant le fichier main.py:

Pour cela, il suffit juste de taper dans le terminal : `python3 main.py`

[Notice d'utilisation de l'application](https://github.com/A-Nourry/P4_Developpez-un-programme-logiciel-en-Python#readme)