# Introduction

Si l'on souhaite démarrer un réseau avec plusieurs hôtes, il est
légitime de vouloir que chacun dispose d'une configuration
différente. Le nom fournit à la description de l'hôte et les adresses
IP attribuées à la création des liens sont un premier outil.

   S'il n'est pas suffisant, des fichiers de configuration peuvent
être spécifiés qui seront copiés au sein d'un hôte avant son
démarrage. C'est ce que nous allons décrire dans la prochaine
section.

# Copie de fichiers

   Malheureusement, les différents outils de virtualisation ont des
comportements différents en la matière.

## Le mode netns

Pour un hôte de type ```netns```, les fichiers à recopier sont décrits
par une ligne telle que la suivante

```yaml
hosts :
  - a
    mode: netns
    files: src:dst
```

où ```src``` est le nom d'un fichier (ou répertoire) dans le système
de l'hôte (ce nom est relatif au répertoire courant) et ```dst``` est le
nom (absolu) d'un répertoire dans l'hôte. 

Le fichier sera donc copié (et ce de façon récursive, donc si c'est un répertoire,
sonc contenu sera copié avec lui) dans l'hôte avant le boot de ce dernier.

Les fichiers copiés sont détruits à l'arrêt de l'hôte.

_**Note** : le mode ```netns``` est en fait un outil d'isolation avec une
portée relativement limitée (ce qui en fait son intérêt : il est très léger).
De ce fait il est assez difficile d'avoir des fichiers spécifiques aux hôtes
dans ce mode de foncionnement_

# Lancement d'un script au démarrage
