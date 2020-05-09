# TGBEJoystick

Le TGBEJoystick permet de gérer un joystick pour interagir avec la scène 3D. Ce composant a été réalisé pour être utilisé avec le [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).

Ce composant hérite du **TLayout**. Il s'agit donc d'un TLayout qui doit être associé à un **TViewport3D** et un [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition). Lorsque l'utilisateur va cliquer (ou toucher) puis déplacer la souris (ou le doigt) sur cette zone, cela agira en conséquence sur le [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).

Le composant TGBEJoystick peut être de type différents. En effet, il peut être un joystick de déplacement du joueur ou de l'orientation du joueur et du placement de la caméra associée au joueur.

Propriétés du composant :


## Exemple de rendu
Voir la démo JoystickPlayer.