# TGBECylinderExtend

Le **TGBECylinderExtend** descend du [TCylinder](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TCylinder) standard.<br><br> 
Il permet de spécifier en plus deux materials spécifiques : un pour le dessus du cylindre et l'autre pour le dessous.

Le **TGBECylinderExtend** hérite donc du **TCylinder** auquel il ajoute :<br><br>

* **MaterialSourceBottom** de type [TMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Materials.TMaterialSource) qui permet de spécifier le material à appliquer sur le fond du cylindre.

* **MaterialSourceTop** de type [TMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Materials.TMaterialSource) : permettant de définir le material du dessus du cylindre.

# Démo **demoCylinderExtend**
![Démo TGBECylinderExtend](https://github.com/gbegreg/GBE3D/blob/master/img/cylinderExtend.png)