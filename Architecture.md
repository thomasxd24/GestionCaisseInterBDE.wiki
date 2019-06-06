## Architecture
Ce projet propose un code structuré et modulable, il est concu pour avoir un maximum de customization pour la maintien du code. 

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

### Strageie
Pour la partie persistance, nous avons adopté le patron de conception stratégie. Ce patron de conception nous permet de d'avoir plusieurs stratégie (Ici les type de base de donnée). On a une interface qui implement les méthodes pour faire marcher, et suivant les type de base donnée nous adopter notre definition.

Donc par exemple si nous voulons utiliser Sqlite , il suffit d'initaliser la variable comme ceci:

     IPersistance db = new SQLPersistance(new SQLiteDatabase($"Data Source=./bde.db"));
Et si on veut changer en Entity Framework:

     IPersistance db = new EFPersistance();

Seul l'initialisation change.
