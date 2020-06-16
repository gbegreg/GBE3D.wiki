# TGBEPlaneExtend
Le **TGBEPlaneExtend** descend du [TPlane](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TPlane) standard. Il permet d'animer le TPlane avec des vagues. Cela permet par exemple de simuler les vagues de la mer, un drapeau qui flotte au vent...<br><br> 

Le **TGBEPlaneExtend** hérite donc du **TPlane** auxquel il ajoute les propriétés suivantes :<br><br>

* **ActiveWaves** de type boolean qui permet d'activer ou non les vagues.<br>

* **Amplitude** de type single: permet de définir l'amplitude (la hauteur) des vagues<br>

* **Longueur** de type single: permet de spécifier la longueur des ondes.<br>

* **MaterialLines** de type TColorMaterialSource : permet de spécifier la couleur utilisée lorsque la propriété **ShowLines** est à true.<br>

* **Origine** de type TPoint3D: permet de spécifier l'origine des ondes.<br>

* **ShowLines** de type Boolean: permet d'afficher les lignes du maillage dans la couleur indiquée par **MaterialLines**.<br>

* **Vitesse** de type single: permet de spécifier la vitesse de déplacement des ondes.<br>

* **UseTasks** de type boolean : permet d'effectuer les mouvements des vagues via des TTasks. Cela permet d'optimiser le résultat.<br>

Le calcul des ondes se fait dans le **OnRender** du composant, pour voir l'animation des vagues, il faut mettre à true **ActiveWaves** et faire régulièrement le rendu de la scène

## Exemple de rendu
La démo Water fournie en exemple vous permet de voir un exemple d'utilisation du TGBEPlaneExtend.
[![TGBEPlaneExtend](http://img.youtube.com/vi/nfl99J1yhrM/0.jpg)](https://www.youtube.com/watch?v=nfl99J1yhrM)

(cliquez sur l'image pour accéder à la vidéo Youtube)