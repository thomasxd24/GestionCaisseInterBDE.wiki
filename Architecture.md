## Architecture
Ce projet propose un code structuré et modulable, il est concu pour avoir un maximum de customization pour la maintien du code. C'est pour cela que nous avons découpé le projet en plusieur projet:
* **Models**: C'est ici que toutes nos models seront défini, il permet separer avec la vue et la persistance. Comme il est independant (en forme de dll) On pourra également l'utiliser allieur que ce projet, par exemple un projet console.
* **Persistance**: Ici nous retrouve tous les définition de différent persistance. Comme nous avons différent type de persistance, il est important de le séparer avec la vue et le modele.
* **Utilities**: Il s'agit un projet où on retrouve les Helper, ou des classe de base. Par exemple `Crypto` qui calcule le md5 ou bien `ColorPicker` qui donnent un couleur randoné. Ceux sont des classes qui pourront être utilisé par plusieur projet.
* **Wpf**: C'est effectivement la vue de l'application. Il est séparé de la modele et la persistance mais il en dépends beaucoup.
* **Test** : C'est ici que on a tous les unit tests pour notre vue principalement.

Nous pensons que notre logiciel est mieux que le logiciel car tout d'abord, celui-ci permet de moduler la persistance, c'est-a-dire qu'on peut interchanger les type de stockage (SQL,JSON) sans souci. En terme d'appearance, il est également plus propre. Enfin, il est très facilement a utiliser et accessible.

Pour rendre le code plus lisible, Nous avons utilisé plusieur pattern et patron de conception:
### Pattern MVVM
MVVM est un patron de conception pour les applications qui nesscite une interface graphique pour communiquer avec l'utilisateur. Un MVVM est composé de Modèle, Vue et Vue-Modèle. Ce pattern a spécialement été conçu pour améliorer la séparation entre les données et la vue qui les affichent.

Dans notre application, le MVVM est fortement present, prendons un exemple: **La gestion de panier**

![](https://i.imgur.com/7hlXP3w.png)

Ici La logique de la gestion de panier est dans le CaisseViewModel, et il envoie des propriété au Vue et notifie le changement de ces propriété. Donc par exemple lorsqu'on adjoute un produit dans le panier il y a ceci qui se passe:

![](https://i.imgur.com/ftjyTt5.png)

On voit bien que la vue ne sait pas la modele et que c'est ViewModel que fait la logique et communiquer avec la modele. Et que a la fin ceux sont les notification qui permet de mettre a jour la vue.


### Singleton

Pour ce projet, nous avons également utilisé patron de conceptions singleton, Le but de ce patron est de garder une unique instance d'un classe. Il garantir qu'une classe n'a qu'une seule instance et fournir un point d'accès de type global à cette classe.

Dans notre exemple, nous l'avons utilisé pour avoir une instance unique de notre persistance, et également notre evenement. Ainsi nous avons une instance centrale des evenement ainsi que la persistance. Il n'aura pas 2 persistance qui coexiste en meme temp.

Notre implementation de Singleton est légerement modifié par rapport au implementation classique. Comme nous avons des IPersistance , il faut alors l'initialiser le singleton comme ceci:

    Singleton<IPersistance>.SetInstance(db);
Et que aprés si nous souhaitons de l'utiliser ce persistance, il faut d'appeler GetInstance pour avoir l'instance:

    IPersistance persistance =  Singleton<IPersistance>.GetInstance();
En effet il faut s'assurer d'abord que le singleton de ce type est bien initialisé
### Strageie
Pour la partie persistance, nous avons adopté le patron de conception stratégie. Le Stratégie permet aux algorithmes d'évoluer indépendamment des clients qui les utilisent. Dans notre projet on l'utilise pour avoir plusieur définition pour un alorgithm suivant le type de base de donnée.  On a une interface commune à tous les algorithmes représentés. Et on a des classes qui implémente l'algorithme, en utilisant l'interface Stratégie.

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
