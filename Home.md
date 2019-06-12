# GestionCaisseInterBDE

[![Build status](https://ci.appveyor.com/api/projects/status/6dtoxtowx2tsad4e?svg=true)](https://ci.appveyor.com/project/thomasxd24/gestioncaisseinterbde)

Bienvenue au Wiki de Gestion Caisse Inter-BDE! Ici vous retrouverez tous les références du projet dont les diagrams et les schémas a votre droit.

Ce projet est open source et CI avec appveyor: https://ci.appveyor.com/project/thomasxd24/gestioncaisseinterbde


Artifact: https://ci.appveyor.com/project/thomasxd24/gestioncaisseinterbde/build/artifacts

Vous pouvez télécharger l'application ici: https://github.com/thomasxd24/GestionCaisseInterBDE/releases

## Description de Contexte

La gestion des consommations dans le BDE est très important. Le logiciel qui a été mise en place est trop obsolete. Pour cela, j'ai décidé de refaire un logiciel de gestion caisse pour l'inter-BDE. Le but de ce logiciel est de gerer les ventes pour chaque BDE ainsi de gerer les stock des consommations afin de prévoir des réapprovisionnemnt. Dans ce projet, on vise a donner un maximum de accessibilité au utilisateur et un contrôle complet du logiciel. Ce logiciel vise principalement au membre des BDE mais il n'est pas exclude de prévoir une interface pour la publique. 

Il y a 2 roles qui utilise ce logiciel:
* **Membres des BDE** : Leur utilisation principale de ce logiciel s'agit d'enregistrer les ventes dans le logiciel afin de calculer les benefices pour chaque BDE. Ils ne pourront pas gérer les produits ainsi que les comptes.
* **Administrateur**: Ils ont le contrôle complet du logiciel, par exemple la gestion des produits et l;annulation des tickets. Ils heritent les droits de membre de BDE car ils font egalement partie de BDE.

Nous pensons que notre logiciel est mieux que le logiciel car tout d'abord, celui-ci permet de moduler la persistance, c'est-a-dire qu'on peut interchanger les type de stockage (SQL,JSON) sans souci. En terme d'appearance, il est également plus propre. Enfin, il est très facilement a utiliser et accessible.


### Peronna

## Fonctionalité
* **Multi-BDE**: Ce logiciel a été concu pour l'utilisation au seins de plusieur BDE, chaque BDE auront leur compte. Mais la gestion des produits sont commun.
* **Gestion des tickets**: Les administrateur pourront annuler les tickets créé et les voir.
* **Interface simple a utiliser**: L'interface graphique est est personnalisable pour chaque utilisateur. Simple et facile de mettre en main.
* **Aspect technique modulable** (Voir [Description de l'architechture](Architecture)): Le code a été pensé pour le maintien assez facile et accessible.

### Autre ajout
* Mode édition pour les produits
* Mode Arc en ciel
* Mise à jour automatique

