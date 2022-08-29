# TGBETerrain

## TGBETerrain
Le **TGBETerrain** descend du [TMesh](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TMesh) standard.<br><br>

Le **TGBETerrain** hérite donc de toutes ses propriétés et ses méthodes auxquelles il ajoute :<br><br>

* **Amplitude** de type single: permet d'indiquer l'amplitude souhaitée du terrain à générer.<br><br>

* **Roughness** de type single: permet d'indiquer la rugosité du terrain à générer.<br><br>

* **Octaves** de type integer: permet d'indiquer le nombre d'itérations de la procédure de bruit. Plus cette valeur sera élevée, plus le terrain sera érodé.<br><br>

* **XOffset** de type integer: servira dans de futures versions.<br><br>

* **ZOffset** de type integer: servira dans de futures versions.<br><br>

* **Seed** de type integer: racine de la génération aléatoire.<br><br>

* **SubdivX** de type integer: subdivision sur l'axe X.<br><br>

* **SubdivZ** de type integer: subdivision sur l'axe Z.<br><br>

* **UseRamp** de type boolean: si à true, alors, la texture associée au TGBETerrain sera une image de 256x1 pixels indiquant la couleur du maillage en fonction de sa hauteur. Si à false, alors la texture sera simplement appliquée.<br><br>


Trois méthodes publiques sont également disponibles :

* **procedure clean** : cette procédure permet de supprimer le contenu du TMesh.

* **procedure generateTerrain** : cette procédure permet de générer le terrain.

* **function getHeight(P: TPoint3D): single** : cette fonction renvoie un réel correspondant à la hauteur du maillage au point passé en paramètre en tenant compte de la taille et de l'échelle du TGBEHeightmap.

## Exemple de rendu
[![TGBETerrain](http://img.youtube.com/vi/PdKGRPESPKQ/0.jpg)](https://www.youtube.com/watch?v=PdKGRPESPKQ)

(cliquez sur l'image pour accéder à la vidéo Youtube)