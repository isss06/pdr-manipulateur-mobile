# PDR 2027 — Manipulateur mobile (bras & robot mobile autonome)

Dépôt officiel du Projet De Recherche (Parcours Industrie Durable - IMT Nord Europe).

## Présentation du sujet
L’émergence des manipulateurs mobiles — combinant une plateforme mobile autonome (AGV/AMR) et un bras robotisé multi-articulé — offre une flexibilité inédite en milieu industriel. Ce projet étudie la **coordination spatio-temporelle entre la base et le bras** afin de résoudre la redondance cinématique et de planifier des missions en environnement dynamique sous ROS2.

## Équipe & Encadrement
- **Étudiants (Groupe de 4) :** SELLOUM Israe, DOBROWOLSKI Jérémy, AMBLARD Joseph, HIDDEN Cyprien
- **Tuteurs école :** Julien MOTETSE (`julien.motetse@imt-nord-europe.fr`), Guillaume LOZENGUEZ (`guillaume.lozenguez@imt-nord-europe.fr`)
- **Référent parcours :** Pierre DEGAY (`pierre.degay@imt-nord-europe.fr`)
- **Lieu d'expérimentation :** CERI SN – Site Lahure, Plateforme robotique (Robot mobile, bras robotique UR/Kuka/Jaka, Caméra, Lidar)

## Organisation du dépôt
- `docs/` : Synthèse bibliographique, proposition d'action et planning.
- `src/` : Code source ROS2 développé au 2nd semestre 
- `experiments/` : Logs, données de capteurs et résultats d'expérimentations
- `mkdocs.yml` : Fichier de configuration de la documentation web.

## Lancer la documentation en local
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mkdocs mkdocs-material
mkdocs serve
