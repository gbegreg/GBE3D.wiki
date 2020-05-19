# TGBEGrass

Le TGBEGrass descend du [TMesh](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TMesh)standard.

Il ressemble beaucoup au [TPlane](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TPlane) mais dispose en plus des propriétés **Temps** et **Wind**.<br><br>
**Temps** est un réel de type [single](http://docwiki.embarcadero.com/RADStudio/Rio/en/Simple_Types_(Delphi)) : il va permettre de régler la vitesse du mouvement de l'herbe.<br><br>
**Wind** est un booléen : il va permettre d'activer ou non la simulation du vent. Cela va provoquer un mouvement latéral sinusoïdal des deux sommets du haut du composant.<br><br>

## Exemple de rendu
![Exemple de TGBEGrass](https://github.com/gbegreg/GBE3D/blob/master/img/grass.png)