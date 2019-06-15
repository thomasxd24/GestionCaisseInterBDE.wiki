# GestionCaisseInterBDE

[![Build status](https://ci.appveyor.com/api/projects/status/6dtoxtowx2tsad4e?svg=true)](https://ci.appveyor.com/project/thomasxd24/gestioncaisseinterbde)

[Video de présentation](https://youtu.be/Q89sYziddTY)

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
**Christine**
<table class="tg">
  <tr>
    <td class="tg-0lax" rowspan="7"><img width="400"src="https://pbs.twimg.com/profile_images/1103801093782495232/BeF6bRph.jpg" /></th>
    <td class="tg-0lax">Fonction</th>
    <td class="tg-0lax">Membre BDE Informatique</th>
  </tr>
  <tr>
    <td class="tg-0lax">Age</td>
    <td class="tg-0lax">19</td>
  </tr>
  <tr>
    <td class="tg-0lax">Citation</td>
    <td class="tg-0lax">“Soyez rapide sans vous presser.” - John Wooden</td>
  </tr>
  <tr>
    <td class="tg-0lax">Personalité</td>
    <td class="tg-0lax"> <li>Terminer les choses au plus vite possible</li>
  <li>N'aime pas les travail ennuyant</li>
  <li>Aime bien le rose</li>
<li>Comprends rien au informatique</li>
</td></tr>

<tr>
    <td class="tg-0lax">Ce que logiciel <br>lui permet de faire</td>
    <td class="tg-0lax">
<li>Simple à utiliser, pas besoins de savoir grand chose</li>
<li>Encaisser une ticket à 2 clic</li>
<li>Theme personalisé (Rose)</li>
</td>
  </tr>
</table>

**Lucie**
<table class="tg">
  <tr>
    <td class="tg-0lax" rowspan="7"><img width="400" src="https://i.redd.it/ntir5fpcdpg21.jpg" /></th>
    <td class="tg-0lax">Fonction</th>
    <td class="tg-0lax">Président BDE Bio</th>
  </tr>
  <tr>
    <td class="tg-0lax">Age</td>
    <td class="tg-0lax">20</td>
  </tr>
  <tr>
    <td class="tg-0lax">Citation</td>
    <td class="tg-0lax">“Qui contrôle le passé contrôle l'avenir.” - Aldous Huxley </td>
  </tr>
  <tr>
    <td class="tg-0lax">Personalité</td>
    <td class="tg-0lax"> <li>Il faut gérer tout</li>
  <li>Tout doit etre entre nos mains</li>
  <li>Aime bien le Bleu</li>
<li>Adore comprendre les choses and chercher</li>
</td></tr>

<tr>
    <td class="tg-0lax">Ce que logiciel <br>lui permet de faire</td>
    <td class="tg-0lax">
<li>Une interface compact et simple à naviguer </li>
<li>Données controlés par les administrateur</li>
<li>Séparation des droits</li>
</td>
  </tr>
</table>


## Fonctionalité
* **Multi-BDE**: Ce logiciel a été concu pour l'utilisation au seins de plusieur BDE, chaque BDE auront leur compte. Mais la gestion des produits sont commun.
* **Gestion des tickets**: Les administrateur pourront annuler les tickets créé et les voir.
* **Interface simple a utiliser**: L'interface graphique est est personnalisable pour chaque utilisateur. Simple et facile de mettre en main.
* **Aspect technique modulable** (Voir [Description de l'architechture](Architecture)): Le code a été pensé pour le maintien assez facile et accessible.

### Autre ajout
* Mode édition pour les produits
* Mode Arc en ciel
* Mise à jour automatique

