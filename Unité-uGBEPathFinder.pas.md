# Unité uGBEPathFinder.pas

Cette unité implémente l'algorithme A* de recherche de chemin entre un point de départ et un point d'arrivée.<br>
Vous trouverez un exemple complet d'utilisation sur [sur mon site](http://gbesoft.fr/devdivers.php#pathfinder).

# TGBENoeud

Représente un élément de base qui servira au traitement. Il est constitué des propriétés suivantes :

* **coutDeplacement** de type integer, permet de définir le cout de déplacement du noeud parent vers ce noeud;

* **heuristique** de type integer, permet de définir le cout de déplacement de ce noeud jusqu'au noeud d'arrivée;

* **estimationCout** de type integer, c'est la somme de coutDeplacement et de heuristique;

* **position** de type TPoint, indique la position du noeud;

* **parent** de type TPoint, indique la position du noeud parent.

# TGBEPathFinderMode

C'est une énumération qui permet de spécifier le mode de traitement qui sera utilisé lors du traitement (deplacementsMinimum ou coutMinimum).

# TGBEPathFinder

Représente l'objet qui réalisera le traitement.

**NoeudDepart** : indique le TGBENoeud de départ