## Architecture
Ce projet propose un code structuré et modulable, il est concu pour avoir un maximum de customization pour la maintien du code. 

**_TODO: Comment on a decoupé le projet_**

Pour cela, nous avons utilisé plusieur pattern et patron de conception:
### Pattern MVVM
MVVM est un patron de conception pour les applications qui nesscite une interface graphique pour communiquer avec l'utilisateur. Un MVVM est composé de Modèle, Vue et Vue-Modèle. Ce pattern a spécialement été conçu pour améliorer la séparation entre les données et la vue qui les affichent.

Dans notre application, le MVVM est fortement present, prendons un exemple: **La gestion de panier**

![](https://i.imgur.com/7hlXP3w.png)

Ici La logique de la gestion de panier est dans le CaisseViewModel, et il envoie des propriété au Vue et notifie le changement de ces propriété. Donc par exemple lorsqu'on adjoute un produit dans le panier il y a ceci qui se passe:

![](https://i.imgur.com/ftjyTt5.png)

On voit bien que la vue ne sait pas la modele et que c'est ViewModel que fait la logique et communiquer avec la modele. Et que a la fin ceux sont les notification qui permet de mettre a jour la vue.


### Singleton

Pour ce projet, nous avons également utilisé patron de conceptions singleton, Le but de ce patron est de garder une unique instance d'un classe. Ici comme nous avons des Collection des modeles, Il est important de garder une Collection des modele soit unique et pourront etre manipulé par les ViewModel.
_**Exemple**_

### Strageie
Pour la partie persistance, nous avons adopté le patron de conception stratégie. Ce patron de conception nous permet de d'avoir plusieurs stratégie (Ici les type de base de donnée). On a une interface qui implement les méthodes pour faire marcher, et suivant les type de base donnée nous adopter notre definition.

Donc par exemple si nous voulons utiliser Sqlite , il suffit d'initaliser la variable comme ceci:

     IPersistance db = new SQLPersistance(new SQLiteDatabase($"Data Source=./bde.db"));
Et si on veut changer en Entity Framework:

     IPersistance db = new EFPersistance();

Seul l'initialisation change.

## Dependances
Nous avons des dépendances dans ce projet qui est gere par NuGet. Voici leur utilitié dans le projet:

* [MahApps](https://github.com/MahApps/MahApps.Metro) : Il s'agit d'un dependance graphique. Son Theme et les buttons nous permettent d'avoir une interface graphique qui est tres propre (Nous sommes pas des designer!) C'est le coeur de la vue.
* [MySQL](https://www.nuget.org/packages/MySql.Data/) et [SQLite](https://system.data.sqlite.org/index.html/doc/trunk/www/index.wiki) : Ceux sont deux technique de base de donnée. MySQL a besoins d'un serveur alors que SQLite depends d;un fichier. Grace au Stragie, On a pu mettre en place les deux sans souci avec 2 stratégie different.
* **Entity Framework** : Nous avons tenté d'utiliser EF. Il s'agit une technologie de base de donnée qui tien compte de modele. On a pas pu la mettre en place complètement car manque de temp. Mais dans la proche futur il sera implémenté.
* [AutoUpdater.NET](https://github.com/ravibpatel/AutoUpdater.NET) : C'est un classe de librarie qui facilite la mise a jour de logiciel. Il fait la partie de la deploiement.
