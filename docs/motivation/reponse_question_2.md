# Coordination bras-base et redondance cinématique

*Réponse à la Question 2 : Stratégies mathématiques de résolution de la redondance.*

## 1. Formulation du problème de redondance cinématique
* Définition mathématique : \( \dot{x} = J(q)\dot{q} \) avec \( \dim(q) > \dim(x) \) (ex. 9 degrés de liberté pour une tâche en 6D).
* Prise en compte des contraintes non-holonomes de la base mobile (impossibilité de déplacement latéral instantané).

## 2. Méthodes de résolution classiques
* **Cinématique inverse pondérée (Pseudo-inverse de la Jacobienne) :** Principe et limites face aux contraintes d'inégalité (butées articulaires, obstacles).
* **Projection dans l'espace nul (*Null-space projection*) :** Exécution d'une tâche secondaire sans perturber la tâche principale de l'effecteur.

## 3. Contrôle corps entier par Programmation Quadratique Hiérarchique (HQP)
* Analyse de l'approche de **Sanghyun Kim et al. (2024)** :
  * Hiérarchisation stricte des tâches (priorité 1 : sécurité/limites, priorité 2 : suivi de trajectoire de l'effecteur, priorité 3 : posture optimale).
  * Transition continue entre tâches (*Continuous Task Transition*) pour éviter les discontinuités de vitesse.

## Synthèse partielle
*(Comparaison des méthodes et justification du choix à privilégier pour le Semestre 2).*

