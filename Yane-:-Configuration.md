# Introduction

La configuration de ```yane``` se fait au travers d'un fichier ```yaml``` nommé ```yane-config.yml```. Attention, le parser yaml utilisé dans yane est très primitif, il ne tolère aucune subtilité. Il est donc important de respecter scrupuleusement la syntaxe.

Le fichier de configuration contient par exemple les lignes suivantes:

```yaml
yane :
  verbose: True
hosts :
  default :
    -
      mode: netns
netns :
  default:
    -
      files: %n/etc:/    
docker :
  default:
    -
      image: "alpine:latest"
      files: docker/%n:/
```

Avant d'observer les différentes sections, détaillons les macros qui peuvent être utilisées

# Les macro

   Les macros suivantes sont définies 

* ```%n``` est remplacé par le nom de l'hôte en cours de définition ;
* ```%m``` est remplacé par le mode de l'hôte en cours de définition (```ntens```ou ```docker```) ;
* ```%N``` est remplacé par le nom du réseau en cours de définition ;
* ```%v``` est remplacé par la version du réseau en cours de définition.

   Chaque macro peut être utilisée dans le nom d'une variable. Les variables sont initialisées
dans un certain ordre, et les substitutions ne peuvent se faire que si elles respectent cet
ordre. Par exemple le nom est analysé avant le mode, donc le nom ne peut pas être défini avec
la macro ```%m```.

# La section yane

Cette section permet de configurer le simulateur lui-même. Elle peut contenir les éléments suivants.

* ```verbose``` qui peut prendre les valeurs ```True``` ou ```False```

# La section hosts

Cette section permet de décrire la configuration d'un hôte, quel que soit son mode. Les paramètres suivants sont disponibles

* ```mode``` définit le mode de simulation par défaut. Elle peut prendre les valeurs ```netns``` ou ```docker```.

# La section netns

C'est le paramétrage des hôtes de type ```netns```, elle peut contenir les éléments suivants

* ```files``` définit les fichiers à recopier dans un hôte avant son boot.

# La section docker

Pour paramétrer les hôtes de type ```docker```, les options suivantes sont disponibles :+1: 

* ```image``` définit le nom de l'image par défaut.
