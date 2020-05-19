# TGBEConeExtend

Le **TGBEConeExtend** descend du [TCone](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TCone) standard.<br><br> 
A partir du cône, il permet d'obtenir des objets suivants : 
* une pyramide à base triangulaire;
* une pyramide à base rectangulaire;
* un tipi;
* un cône classique.

Le **TGBEConeExtend** hérite donc du **TCone** auxquel il ajoute :<br><br>

* **Forme** de type TConeForme qui permet de spécifier la forme de l'objet souhaité.

* **MaterialLines** de type [TColorMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Materials.TColorMaterial) : permet de définir la couleur qui sera utilisée pour le tracé des lignes du maillage (si **ShowLines** est à true).

* **ShowLines** de type boolean : permet d'afficher ou non les lignes du maillage. Pour que cela soit effectif, il faut également renseigner la couleur qui sera utilisée pour le tracé (cf la propriété **MaterialLines** ).
