# TGBEJoystick

Le TGBEJoystick permet de gérer un joystick pour interagir avec la scène 3D. Ce composant a été réalisé pour être utilisé avec le [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).

Ce composant hérite du **TLayout**. Il s'agit donc d'un TLayout qui doit être associé à un **TViewport3D** et un [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition). Lorsque l'utilisateur va cliquer (ou toucher) puis déplacer la souris (ou le doigt) sur cette zone, cela agira en conséquence sur le [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).

Le composant TGBEJoystick peut être de type différents. En effet, il peut être un joystick de déplacement du joueur ou de l'orientation du joueur et du placement de la caméra associée au joueur.

Par défaut, le graphisme du joystick est composé de deux cercles concentriques. Le cercle au milieu est déplaçable symbolisant l'action de l'utilisateur sur le joystick. Lorsque l'utilisateur relâche le joystick, le petit cercle revient au centre. De même, si l'utilisateur déplace la souris à l'extérieur du composant. 

Propriétés du composant :<br>

**angleDeVue** : utilisé lorsque le joystick est de type orientation. Il permet d'agir sur l'orientation de la caméra du [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).<br>  
**JoystickType** : permet de spécifier le type de joystick souhaité : un joystick d'orientation ou un joystick de déplacement.<br>
**PlayerPosition** : permet de lier le composant [TGBEPlayerPosition](https://github.com/gbegreg/GBE3D/wiki/TGBEPlayerPosition).<br>



## Exemple de rendu
Voir la démo JoystickPlayer.