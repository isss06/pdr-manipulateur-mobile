Dans un premier temps, nous choisissons de définir le système dans une configuration maître esclave où la base mobile est le maître et le bras articulé, l'esclave. 
Cela nous permet de définir des déplacements plus facilement à raison que les dimensions de la base sont simplifiés en cylindre (vraie dimensions + marge de sécurité).
Une variable nécessitera d'être créé afin d'alerter si le bras sort de la zone du cylindre afin de corriger et stopper le déplacement. Cela permettra d'éviter toute
collision avec le cobot. Les obstacles seront définis comme des formes pleines (pavé ou cylindre) afin de faciliter les déplacements et l'optimisation des trajectoires.
Ainsi, dans cette configuration, la base mobile dicte le déplacement du bras articulé. Prenons le cas d'une soudure a effectuer par le manipulateur mobile. La base mobile
va dans un premier temps venir se placer proche de la direction de l'objectif, et diviser la portion définie au préalable en morceaux égaux en projection à 1/2 du tetha 
du degré de liberté le plus important du bras articulé. Cette approche permet de répéter une action effectué n fois jusqu'à la fin de la portion et simplifier une fois
de plus les calculs et ainsi la puissance de calcul nécessaire. La portion sera définie via un axe {[x1,y1,z1];[x2,y2;z2]}. Le déplacement sera donc créé en début de cycle
avec dans un premier temps, la création du chemin le plus court via l'algorithme de Dijkstra puis en y appliquant un algorithme en temps réel de sécurité afin de faire
du système entier, un manipulateur mobile collaboratif.
