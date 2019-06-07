<span class="underline">*Rappel*</span> :

  - ne rendez qu’un seul document (pdf de préférence), contenant
    l’intégralité des schémas, diagrammes, descriptions pour les 3
    modules,
  - ne rendez qu’une seule solution faites de plusieurs projets et
    ressources pour vos programmes
  - il y a 2 notes par module : 
      - une partie écrite (appelée « documents »)
      - une partie développement (appelée « programmation »)
  - une évaluation blanche n’est qu’indicative : elle ne comptera pas
    dans la moyenne. Le soin apporté aux corrections n’est pas le même
    que pour l’évaluation finale et les notes blanches ne sont qu’un
    aperçu de votre travail à un instant t.
  - Critères d’évaluation pour chaque note :  
    (Note : le barème n’est pas définitif et très susceptible d’évoluer
    ; il n’est donné qu’à titre indicatif)

<span class="underline">*Bilan*</span>  
Au total : **/120**

## Objets 2 : Conception et Programmation Orientées Objets (C\#, .NET)

### Documents : **/20**

  - diagramme de paquetage \[sur 2 points\] [Doissier des Doc](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/Documents) 
  - diagramme de classes \[sur 8 points\] [Doissier des Doc](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/Documents) 
  - diagramme de séquence (sur quelques cas particuliers) \[sur 2
    points\]  [Doissier des Doc](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/Documents) 
  - description écrite de l’architecture (dont patrons de conception,
    dépendances…) \[sur 8 points\] 6
  - Note : chaque diagramme doit être accompagné de notes et d’une
    description écrite.

### Programmation : **/20**

  - bases (classes, structures, instances, …) \[sur 2 points\] [Le projet](https://github.com/thomasxd24/GestionCaisseInterBDE)
  - abstraction (héritage, interfaces, polymorphisme) \[sur 3 points\] [La structure de Persistance](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/iut.GestionCaisseInterBDE.Persistance)
  - collections simples (tableaux, listes…) \[sur 2 points\] [Collection](https://github.com/thomasxd24/GestionCaisseInterBDE/search?p=2&q=cOLLECTION&unscoped_q=COLLECTION)
  - collections avancées (dictionnaires) \[sur 2 points\] [SQL](https://github.com/thomasxd24/GestionCaisseInterBDE/blob/master/iut.GestionCaisseInterBDE.Persistance/SQLPersistance.cs#L108) 
  - encapsulation \[sur 5 points\] [Model](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/iut.GestionCaisseInterBDE.Models)
  - tests (fonctionnels et/ou unitaires) \[sur 4 points\] [Test](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/iut.GestionCaisseInterBDE.Test)
  - LINQ \[sur 1 point\] [EntityFramework](https://github.com/thomasxd24/GestionCaisseInterBDE/blob/master/iut.GestionCaisseInterBDE.Persistance/EFPersistance.cs)
  - évènements (cf. module IHM) \[sur 1 point\] 

## IHM : Interface Homme-Machine (XAML, WPF)

### Documents : **/20**

  - description du contexte \[sur 4 points\] 
  - sketchs \[sur 4 points\]
  - storyboards \[sur 4 points\]
  - diagramme de cas d’utilisation \[sur 5 points\]
  - considérations ergonomiques \[sur 2 points\]
  - prise en compte de l’accessibilité \[sur 1 point\]

### Programmation : **/20**

  - XAML :
      - répartition dans l’espace (layout des vues et usercontrols)
        \[sur 2 points\] [Vue](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/iut.GestionCaisseInterBDE.Wpf/Views)
      - utilisation des controls (vues et usercontrols) \[sur 1 point\]
        [Vue](https://github.com/thomasxd24/GestionCaisseInterBDE/tree/master/iut.GestionCaisseInterBDE.Wpf/Views)
      - ressources, styles \[sur 2 points\] [LoginDialog](https://github.com/thomasxd24/GestionCaisseInterBDE/blob/eddd8b55a60d68819a8a7ef8526b51163cb11a83/iut.GestionCaisseInterBDE.Wpf/Views/UserControls/LoginDialog.xaml#L9) 
      - DataTemplate (locaux et globaux) \[sur 2 points\] [Globaux](https://github.com/thomasxd24/GestionCaisseInterBDE/blob/master/iut.GestionCaisseInterBDE.Wpf/Views/CaisseScreen.xaml#L18)
      - gestion d’évènements sur la vue \[sur 2 points\] 2
      - gestion d’évènements depuis le métier (notifications) \[sur 2
        points\] 2
      - DataBinding (sur le Master) \[sur 2 points\] 2
      - DataBinding (sur le Detail) \[sur 2 points\] 1,5
      - DataBinding sur les UserControl + Dependency Property \[sur 2
        points\] 
  - gestion du Master-Detail \[sur 3 points\] 2,5

## Projet Tuteuré S2

### Documents : **/20**

  - diagramme de paquetage mettant en avant la partie persistance \[sur
    2 points\]
  - diagramme de classes mettant en avant la partie persistance \[sur 4
    points\]
  - diagramme de classes sur votre (vos) partie(s) ajoutée(s) \[sur 4
    points\]
  - vidéo de 1 à 3 minute(s) du projet \[sur 10 points\]

### Programmation : **/20**

  - persistance (XML, JSON, BDD, WebService…) \[sur 3 points\] 3
  - autre ajout personnel \[sur 3 points\] 
  - qualité
      - documentation du code \[sur 2 points\]
      - utilisation du repository subversion ou git \[sur 2 points\] 1,5
  - fonctionnement de l’application 
      - compilation \[sur 3 points\] 3
      - exécution \[sur 5 points\] 5
      - déploiement \[sur 2 points\] 1