Le **TGBETimeLine** descend du [TFloatAnimation](http://docwiki.embarcadero.com/Libraries/Rio/en/FMX.Ani.TFloatAnimation) standard.<br><br> 

Tout comme le TFloatAnimation, le **TGBETimeLine** doit être rattaché à un composant parent en vue de l'animer. La différence avec le TFloatAnimation standard est qu'il permet de définir un ensemble d'étapes (steps) pour l'animation.

Le TFloatAnimation standard permet d'animer un objet sur une propriété. Le **TGBETimeLine** permet d'enchainer plusieurs animations sur un objet.
Par exemple, on souhaite animer un bouton avec dans un premier temps un déplacement horizontal, puis on enchaine par une rotation et on termine par un étirement horizontal.

# Record TGBEStep

Record permettant de définir une étape de l'animation. Les attributs de ce record correspondent aux attributs d'une animation.

# Propriété Count

Permet de connaître le nombre d'étapes de la time line.

# Méthode Clear

Permet de vider la liste des étapes.

# Méthode addStep(aStep : TGBEStep)

Permet d'ajouter une étape à la liste des étapes.

# Méthode run

Permet d'exécuter la Time line. Toutes les étapes seront jouées les unes à la suite des autres.