# Unité uGBEImageUtils.pas

Cette unité contient diverses méthodes de manipulations d'image.

## Méthode generateDiamondSquare

**function generateDiamondSquare(size, blurLevel : integer; color: TAlphaColor = TAlphaColorRec.White; bordure : boolean = false; colorBordure : TAlphaColor = TAlphaColorRec.Black): TBitmap;**

Cette méthode permet de renvoyer une image TBitmap de taille **size** x **size**. Cette image est générée à l'aide de l'algorithme de génération de bruit de type Diamant carré ([Wikipedia](// https://fr.wikipedia.org/wiki/Algorithme_Diamant-Carr%C3%A9)). L'image générée sera carrée de **size** pixels de côté.

La méthode prend en paramètre :<br> 
**size** de type integer est la taille en pixel d'un côté de l'image;<br>
**blurLevel** de type integer est le niveau de flou souhaité (0 aucun flou);<br>
**color** de type TAlphaColorRec correspond à la couleur de départ de l'algorithme;<br>
**bordure** de type boolean permet d'indiquer si l'image générée aura une bordure ou non;<bt>
**colorBordure** de type TAlphaColorRec permet de spécifier la couleur de la bordure.<br>

La démo GenererBruit permet d'avoir un exemple d'utilisation de cette méthode.

## Méthode tileImage

**function tileImage(imageOrigine : TBitmap; nbX, nbY : integer): TBitmap;**

Cette méthode permet de dupliquer l'image d'origine nbX fois sur la largeur et nbY fois sur la hauteur. L'image retournée est donc une image de largeur imageOrigine.width x nbX et de hauteur imageOrigine.height x nbY.
<br>
Cela permet par exemple de générer une texture plus grande à partir de petites textures.

## Méthode cropImage

**function cropImage(originBitmap : TBitmap; Xpos, Ypos, width, height: integer): TBitmap;**

Cette méthode permet de ne prendre qu'une partie d'une image et renvoie cette partie de l'image d'origine dans un TBitmap.
