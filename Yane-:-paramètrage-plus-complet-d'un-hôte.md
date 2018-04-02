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
par une ligne ```files : src:dst```, 
où ```src``` est le nom d'un fichier (ou répertoire) dans le système
de l'hôte (ce nom est relatif au répertoire courant) et ```dst``` est le
nom (absolu) d'un répertoire dans l'hôte. 

Le fichier sera donc copié (et ce de façon récursive, donc si c'est un répertoire,
sonc contenu sera copié avec lui) dans l'hôte avant le boot de ce dernier.

Les fichiers copiés sont détruits à l'arrêt de l'hôte.

Par défaut, le fichier de configuration de ```yane``` contient les lignes
suivantes

```yaml
netns :                                                                                                                                                                                                             
  default:                                                                                                                                                                                                          
    -                                                                                                                                                                                                               
      files: %n/etc:/                                                                                                                                                                                               
```

   Ce qui signifie que, par défaut le répertoire ```etc``` contenu dans le
répertoire du nom de chaque hôte ```netns``` est recopié avant le boot.

_**Note** : le mode ```netns``` est en fait un outil d'isolation avec une
portée relativement limitée (ce qui en fait son intérêt : il est très léger).
De ce fait il est assez difficile d'avoir des fichiers spécifiques aux hôtes
dans ce mode de foncionnement_

À titre d'exemple, voici le fichier de description du réseau que vous trouverez
dans le répertoire ```examples/netnsetc```

```yaml
network :
  name: netnsetc
  version: 1.1
  hosts:
    - rt-a
    - rt-b

  links :
    - rt-a:v0:192.168.10.1/24!rt-b:v0:192.168.10.2/24

  consoles :
    - all
```

Vous remarquerez que rien n'est défini concernant les fichiers de configuratio.
Cependant deux répertoires,  ```rt-a``` et ```rt-b``` ont été créés contenant chacun
un répertoire ```etc```. 

Ainsi, si vous lancez la simulation, vous trouverez dans chaque hôte un fichier ```/etc/hosts```
différent, permettant de nommer les deux machines.

# Lancement d'un script au démarrage

Cette option permet d'exécuter une commande sur un hôte après le démarrage de cet
hôte. Elle se configure par une option ```init : cmd```.

Naturellement, la commande ```cmd``` doit être exécutable dans l'hôte en question.

À tire d'exemple, le fichier de configuration par défaut stipule

```yaml
netns :
  default:
    -
      init: /etc/yane-guest-init %n
```

   Ainsi c'est le fichier ```/etc/yane-guest-init```, s'il existe, qui est lancé au
démarrage d'un ```netns```.

   Dans le répertoire ```examples/netnsetc``` un fichier ```rt-a/etc/yane-guest-init``` a été
créé. Vous pouvez l'observer et vérifier le bon fonctionnement.
