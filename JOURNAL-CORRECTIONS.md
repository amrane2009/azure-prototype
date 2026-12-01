# Journal des corrections

| ID | Anomalie | Fichier(s) | Changement | Test / preuve |
|---|---|---|---|---|
| C-01 | La grille S03 et les résultats de recette n'étaient pas consignés dans le dépôt. | `RECETTE-S03.md`, `evidence/resultats-automatises.json`, `evidence/recette-*.png`, `README.md` | Ajout des 12 scénarios avec résultats observés, statuts et preuves; ajout des captures aux quatre largeurs demandées; lien depuis le README. | Recette Chromium/Playwright : 12/12 OK; aucun débordement horizontal sur les cinq pages à 1366, 768, 375 et 320 px. |
| C-02 | Le README ne décrivait pas le lancement local, les fichiers, les dépendances, les limites ni les travaux restants. | `README.md` | Ajout des prérequis, commandes de lancement, inventaire des fichiers, dépendances externes et limites du prototype, ainsi que des tâches avant production. | Vérification du lancement avec le serveur Python et de la réponse HTTP des pages et ressources locales; liens vers les livrables présents. |
| C-03 | Aucun défaut fonctionnel n'a été constaté lors de la recette; aucune correction du code applicatif n'était donc nécessaire. | Aucun fichier applicatif modifié. | Aucune modification du comportement du site; les limites et travaux à prévoir sont explicités dans le README. | Les 12 scénarios S03 passent; détails dans [le rapport](RECETTE-S03.md) et le [journal automatisé](evidence/resultats-automatises.json). |

## Versionnement local

La recette et les documents sont enregistrés dans un commit du dépôt Git local. Le commit et l'historique sont consultables avec `git log --oneline`. Aucun changement n'a été poussé vers GitHub.
