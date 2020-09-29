# Unité uGBESound.pas

Cette unité permet de regrouper des méthodes de gestions des sons et musiques.

## Méthode PlaySound

**procedure PlaySound(mediaplayer: TMediaPlayer; son : string; volume : single = 1);**

Cette méthode permet jouer le fichier **son** (nom complet du fichier à jouer) à l'aide de l'objet TMediaplayer passé en paramètre.
Il est possible de préciser le volume souhaité (par défaut à 1 c'est à dire volume à 100%).


## Méthode RePlaySound

**procedure RePlaySound(mediaplayer: TMediaPlayer; son : string; volume : single = 1);**

Cette méthode permet rejouer le fichier **son** (nom complet du fichier à jouer) à l'aide de l'objet TMediaplayer passé en paramètre.
Il est possible de préciser le volume souhaité (par défaut à 1 c'est à dire volume à 100%). Un appel fréquent à cette méthode permet par exemple de faire tourner en boucle la musique ou le son.