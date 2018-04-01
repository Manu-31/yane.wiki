# Introduction

La configuration de ```yane``` se fait au travers d'un fichier ```yaml``` nommé ```yane-config.yml```.

Il contient par exemple les lignes suivantes:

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

Observons les différentes sections.

# La section yane

Cette section permet de configurer le simulateur lui-même. Elle peut contenir les éléments suivants.

* ```verbose``` qui peut prendre les valeurs ```True``` ou ```False```

# La section hosts

Cette section permet de décrire la configuration d'un hôte, quel que soit son mode. Les paramètres suivants sont disponibles

* ```mode``` définit le mode de simulation par défaut. Elle peut prendre les valeurs ```netns``` ou ```docker```.

# La section netns

# La section docker