# TGBEViewport3D

## TGBEViewport3D
Ce composant descend du [TViewport3D](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Viewport3D.TViewport3D) standard. Il apporte la possibilité de récupérer, à chaque instant, la scène 3D vue depuis une des caméras que vous auriez placées dans votre scène 3D.<br><br>
Pour chaque caméra, un TBitmap sera associé vous permettant de l'afficher ensuite où vous le souhaitez. Évidemment, la scène 3D n'est calculée qu'une seule fois !

Cela permet donc d'afficher une scène 3D unique sous plusieurs angles de vue simultanément. Il est possible d'afficher ce contenu en dehors du TGBEViewport3D mais également sur un autre objet 3D en tant que texture.

Par rapport au **TViwport3D** standard, **TGBEViewport3D** apporte les propriétés et méthodes suivantes :

* propriété **BackgroundColor** de type cardinal : permet de spécifier la couleur du fond des images bitmap qui seront produites.

* propriété **ActiveFPS** de type boolean : permet d'activer ou non le calcul du nombre d'images par seconde (FPS).

* propriété **FPS** de type integer : permet de connaître le nombre d'images par seconde.

* **procedure DoAddView(camera: TCamera);** : permet d'ajouter une vue à partir de la caméra passée en paramètre. Cela signifie que le TGBEViewport3D va associer et générer pour cette caméra un TBitmap que vous pourrez récupérer pour l'afficher où vous souhaitez.

* **procedure DoRemoveView(camera: TCamera);** : permet de supprimer une vue. Le TGBEViewport3D ne génèrera plus d'image TBitmap pour cette caméra.

* **DoClearListView** : permet de supprimer toutes les vues.

* **function getBitmapFromView(camera: TCamera):TBitmap;** : permet de retourner un [TBitmap](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Graphics.TBitmap) depuis la point de vue de la caméra (de type [TCamera](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Controls3D.TCamera) passée en paramètre.

## Utilisation
* Placez (ou créez dynamiquement) un TGBEViewport3D sur votre fiche.<br>
* Créez vote scène 3D comme vous le feriez normalement avec le TViewport3D.<br>
* Placez vos caméras également.<br>
* Ensuite, via le code, à l'initialisation de la scène 3D (par exemple sur l'événement [OnCreate](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Forms.TForm.OnCreate)de la fiche), associez une "vue" avec les caméras que vous souhaitez avec la méthode **DoAddView** :<br>
`GBEViewport3D1.DoAddView(camera1);`
* Il vous suffit ensuite de récupérer régulièrement l'image TBitmap associée et de l'afficher dans le contrôle souhaité. Pour récupérer "régulièrement" l'image, vous pouvez le faire par exemple à chaque rendu de la scène 3D ou via un [TTimer](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Types.TTimer) ou encore un [TFloatAnimation](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Ani.TFloatAnimation).<br>
Exemple avec un **TFloatAnimation** :<br>

procedure TForm1.FloatAnimation1Process(Sender: TObject);<br>
begin<br>
    image1.Bitmap := GBEViewport3D1.getBitmapFromView(camera1);<br>
end;<br>

## Exemple de rendu
![Démo Viewport3D](https://github.com/gbegreg/GBE3D/blob/master/img/viewport3D.png)