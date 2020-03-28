# TGBEHeightmap

## Qu'est ce qu'un heightmap (champ de hauteur)
Une heightmap est une image dont les pixels vont déterminer les coordonnées des sommets du maillage 3D.<br>
Par exemple, voici une image heightmap :<br>
![Exemple d'image heightmap](https://github.com/gbegreg/GBE3D/blob/master/demos/Heightmap/heightmap.bmp)
<br><br>
Dans cette image, chaque pixel possède de coordonnées X et Y. Pour en générer un maillage en 3D, nous allons considérer que chaque pixel correspond à un sommet du maillage. Outre ses coordonnées X et Y, la troisième coordonnées nécessaire pour définir un point en 3D sera donnée par la couleur du pixel. Dans notre exemple avec une image en noir et blanc, plus la couleur sera sombre, plus le sommet sera bas et plus la couleur sera blanche, plus il sera haut. 

## TGBEHeightmap
Le **TGBEHeightmap** descend du [TCustomMesh](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Objects3D.TCustomMesh) standard.<br><br>
De plus, le **TGBEHeightmap** se base sur un **TPlane** et se considèrera carré. Ce "carré" sera subdivisé en largeur et en hauteur en n subdivisions. Sur le quadrillage ainsi obtenu sera appliqué la technique du heightmap.<br><br>

Le **TGBEHeightmap** hérite donc de toutes ses propriétés et ses méthodes auxquelles il ajoute :<br><br>
* **Subdivisions** entier de type integer : il permet d'indiquer le nombre de subdivisions à utiliser. Le heightmap final sera composé de "subdivisions x subidivisions" mailles. <br>
Attention : plus il y aura de mailles, plus l'objet 3D sera précis mais plus il réclamera des calculs. Veillez donc à rester sur des valeurs relativement faibles (inférieures à 512) pour conserver la fluidité. La puissance de la machine est importante à ce niveau.<br><br>

* **Flou** de type integer : permet d'indiquer un niveau de flou plus ou moins élevé à l'image heightmap afin d'adoucir les aspérité du heightmap final. 0 pas de flou, plus le nombre indiqué sera élevé, plus le flou sera fort.

* **Heightmap** de type TBitmap : contient l'image heightmap qui sera utilisée.<br><br>

* **MaterialLines** de type [TColorMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Materials.TColorMaterial) : permet de définir la couleur qui sera utilisée pour le tracé des lignes du maillage (si **ShowLines** est à true).

* **MaterialSource** de type [TMaterialSource](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.MaterialSources.TMaterialSource) : permet d'affecter un matériau (couleur, texture, texture réagissant aux sources lumineuses...) à l'objet TGBEHeightmap.

* **Ramp** de type TBitmap : **non utilisé pour le moment**. Il est prévu que ce bitmap serve à déterminer la couleur de la maille en fonction de sa hauteur.

* **ShowLines** de type boolean : permet d'afficher ou non les lignes du maillage. Pour que cela soit effectif, il faut également renseigner la couleur qui sera utilisée pour le tracé (cf la propriété **MaterialLines** ).

* **UseRamp** de type boolean : **non utilisé pour le moment**. Permettra d'activer ou non la ramp.
<br><br>
Deux méthodes publiques sont également disponibles :

* **procedure generateHeightmap** : cette procédure permet de générer l'objet 3D en fonction de ses propriétés.

* **function getHeight(P: TPoint3D): single** : cette fonction renvoie un réel correspondant à la hauteur du maillage au point passé en paramètre.

## Exemple de rendu
![Démo Cubemap](https://github.com/gbegreg/GBE3D/blob/master/heightmap.png)