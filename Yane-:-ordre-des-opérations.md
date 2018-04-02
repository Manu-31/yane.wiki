Lors du lancement d'une simulation, un certain nombre d'opérations sont
exécutées par ```yane```. Il est important de comprendre l'ordre

# Lecture de la configuration

La configuration de yane (et du réseau et des hôtes) est construite en fonction
des sources suivantes, lues dans cet ordre. Lorsqu'un paramètre est défini
dans plusieurs sources, c'est la dernière qui l'emporte : 

* le fichier de configuration général
* le fichier ```yane.yml``` du répertoire courant
* les options de la ligne de commande.

## Analyse du contenu de chaque source

   Pour chaque source, le contenu est analysé dans l'ordre suivant. Cet ordre est
important, en particulier pour l'utilisation des macros dans la définition des
variables.

* la section ```yane``` qui décrit les paramètres principaux du simulateur ;
* la section ```network``` qui décrit le réseau dans sa globalité ;
* la section ```hosts``` qui liste les hôtes.

# Construction du réseau

# Copie des fichiers

# Exécution du script général

# Démarrage des machines

# Exécution des commandes d'initalisation