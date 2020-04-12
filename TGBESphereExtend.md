# TGBESphereExtend

Le **TGBESphereExtend** descend du [TMesh](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TMesh) standard.<br><br> 
Il se base sur le composant [TSphere](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TSphere) standard. A partir de la sphère, il permet d'obtenir des objets suivant : 
* un dôme;
* une capsule;
* un culbuto;
* un pôt;
* une pomme.

Le **TGBESphereExtend** descend du [TMesh](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TMesh) standard.<br><br>
De plus, le **TGBESphereExtend** se base sur un **TSphere** et hérite donc de toutes ses propriétés et ses méthodes auxquelles il ajoute :<br><br>

* **Forme** de type TForme qui permet de spécifier la forme de l'objet souhaité (la déformation de la sphère).

* **Longueur** de type single permet d'indiquer la longueur de la déformation.

* **MaterialLines** de type [TColorMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Materials.TColorMaterial) : permet de définir la couleur qui sera utilisée pour le tracé des lignes du maillage (si **ShowLines** est à true).

* **ShowLines** de type boolean : permet d'afficher ou non les lignes du maillage. Pour que cela soit effectif, il faut également renseigner la couleur qui sera utilisée pour le tracé (cf la propriété **MaterialLines** ).

Comme pour le TSphere, vous pouvez modifier ses propriétés SubdivisionsAxes et SubdivisionsHeight pour améliorer les détails mais attention : plus il y aura de détails (de polygônes), plus cela réclamera des ressources...

## Exemples de rendu :
![Démo GBESphereExtend](https://github.com/gbegreg/GBE3D/blob/master/sphereExtend.png)
![Démo GBESphereExtend](https://github.com/gbegreg/GBE3D/blob/master/sphereExtend2.png)
![Démo GBESphereExtend](https://github.com/gbegreg/GBE3D/blob/master/sphereExtend3.png)
