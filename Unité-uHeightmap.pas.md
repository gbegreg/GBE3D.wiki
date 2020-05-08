# Unité uHeightmap.pas

Cette unité contient une méthode qui permet de générer une image de type heightmap.

## Méthode generateDiamondSquare

**function generateDiamondSquare(size, blurLevel : integer): TBitmap;**

Cette méthode permet de renvoyer une image TBitmap de taille **size** x **size**. Cette image est généré à l'aide de l'algorithme de génération de bruit de type Diamant carré ([Wikipedia](// https://fr.wikipedia.org/wiki/Algorithme_Diamant-Carr%C3%A9)). L'image générée sera carrée de **size** pixels de côté.

La méthode prend deux entiers en paramètre : **size** est la taille en pixel d'un côté de l'image, **blurLevel** est le niveau de flou souhaité (0 aucun flou).

La démo GenererBruit permet d'avoir un exemple d'utilisation de cette méthode.