# Architecture et modélisation du système

## 1. Définition et typologie des manipulateurs mobiles
* **Plateformes mobiles :** Différence entre AGV (*Automated Guided Vehicle*) et AMR (*Autonomous Mobile Robot*), contraintes de mobilité (bases différentielles non-holonomes vs roues omnidirectionnelles holonomes).
* **Bras manipulateurs industriels :** Caractéristiques des bras de type UR, Kuka ou Jaka (degrés de liberté, espace de travail, charge utile).

## 2. Approches de commande : séquentielle vs simultanée
* **Approche découplée (séquentielle) :** Navigation jusqu'à une zone d'arrêt, stabilisation, puis exécution de la tâche par le bras. Avantages (simplicité) et limites (perte de temps, espace de travail restreint).
* **Approche coordonnée (Whole-Body) :** Mouvement simultané de la base et du bras pendant la tâche.

## 3. Architecture logicielle sous ROS2
* **Navigation de la base :** Fonctionnement de la pile **Nav2** (localisation, cartes de coûts globales et locales).
* **Planification du bras :** Fonctionnement de **MoveIt 2** (cinématique inverse, planification de trajectoire).
* **Interface matérielle :** Rôle de **`ros2_control`** et des arbres de transformations (**TF2**) pour unifier le repère de la base et celui du bras.

## Synthèse partielle
*(Résumer en 3-4 lignes ce que vous retenez pour la suite du projet).*

*testttt*
