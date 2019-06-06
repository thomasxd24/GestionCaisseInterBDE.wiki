## Architecture
Ce projet propose un code structuré et modulable, il est concu pour avoir un maximum de customization pour la maintien du code. 

Pour cela, nous avons utilisé plusieur pattern et patron de conception:
### Pattern MVVM
MVVM est un patron de conception pour les applications qui nesscite une interface graphique pour communiquer avec l'utilisateur. Ce pattern a spécialement été conçu pour améliorer la séparation entre les données et la vue qui les affichent.

Un MVVM contient:
* Modèle : le modèle contient les données. Ici, nous avons 5 modeles: `BDE`, `User`, `Product`, `Ticket`, `User`
* Vue : la vue correspond à ce qui est affiché. Ici on a des application Wpf, donc on a des XMAL comme MainWindow.xmal ou CaisseScreen.xaml
* Vue-Modèle : ce composant fait le lien entre le modèle et la vue. Il s’occupe de gérer les liaisons de données et les éventuelles conversions. C’est ici qu’intervient le binding.