# Questions de recherche

Afin de répondre à notre problématique générale notre étude bibliographique s'articule autour de trois questions de recherche complémentaires.

## Question 1 : Architecture et modélisation du système
> **Comment modéliser cinématiquement un manipulateur mobile (base mobile + bras articulé) et quelle architecture logicielle ROS2 permet de les faire dialoguer efficacement ?**

* **Enjeux :** Comprendre les différences entre plateformes holonomes et non-holonomes, identifier les limites d'une commande séquentielle (déplacement puis manipulation) par rapport à une commande simultanée, et cartographier l'écosystème logiciel standard (Nav2, MoveIt 2, `ros2_control`).
* **Réponse détaillée :** Voir [ Architecture & modélisation du système ](reponse_question_1.md).

## Question 2 : Coordination bras-base et redondance cinématique
> **Quelles stratégies de commande permettent de lever la redondance cinématique afin de coordonner simultanément la base mobile et le bras robotisé ?**

* **Enjeux :** Exploiter les degrés de liberté excédentaires  tout en respectant les contraintes mécaniques, les limites articulaires et les contraintes non-holonomes de la plateforme mobile.
* **Réponse détaillée :** Voir [Coordination bras-base et redondance cinématique](reponse_question_2.md).

## Question 3 : Planification de mission en environnement dynamique
> **Comment planifier et replanifier en temps réel une trajectoire sans collision face à des obstacles mobiles ou incertains ?**

* **Enjeux :** Fusionner les données capteurs (Lidar, caméra) et sélectionner des algorithmes d'optimisation ou d'échantillonnage capables de garantir la sécurité du robot et de son environnement industriel en mouvement.
* **Réponse détaillée :** Voir [Planification dynamique](reponse_question_3.md).