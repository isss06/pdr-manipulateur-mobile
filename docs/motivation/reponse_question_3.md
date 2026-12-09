# Planification de mission en environnement dynamique

*Réponse à la Question 3 : Génération de trajectoires sans collision et perception.*

## 1. Perception de l'environnement dynamique
* Apport des capteurs embarqués (Lidar 2D/3D, caméras RGB-D) pour la détection d'obstacles mobiles et la mise à jour de la carte locale.

## 2. Algorithmes de planification de trajectoire
* **Méthodes par échantillonnage (RRT, RRT*, PRM) :** Principe et limites en haute dimension (9 DoF) et en temps réel.
* **Optimisation convexe séquentielle (TrajOpt) :** Analyse des travaux de **Schulman et al.** :
  * Formulation du problème d'optimisation sous contraintes.
  * Vérification continue de collision (*Continuous Collision Checking*) par enveloppes convexes.

## 3. Gestion de la replanification en temps réel
* Boucle de contrôle réactive (MPC - *Model Predictive Control* ou replanification locale) face à un obstacle imprévu.

## Synthèse partielle
*(Conclusion sur l'intégration planification + commande).*