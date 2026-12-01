# AZURE

Prototype scolaire fictif du magazine AZURE, consacré aux yachts et aux destinations maritimes.

## Installation et lancement local

Prérequis : Git pour cloner le dépôt, Python 3 pour lancer le serveur local. Aucun `npm install`, build ou compilation n'est nécessaire.

```bash
git clone https://github.com/amrane2009/azure-prototype.git
cd azure-prototype
python3 -m http.server 8000
```

Ouvrir ensuite <http://localhost:8000>. Pour arrêter le serveur, faire `Ctrl+C` dans le terminal. Il est aussi possible d'ouvrir `index.html` directement, mais le serveur local est recommandé pour une consultation cohérente des pages et des ressources.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil et cartes des trois fiches |
| `article.html` | Fiche fictive sur les yachts |
| `marina.html` | Fiche fictive sur la marina de Saint-Tropez |
| `baleares.html` | Fiche fictive sur les îles Baléares |
| `contact.html` | Formulaire de contact de démonstration |
| `style.css` | Mise en page, styles et règles responsive |
| `script.js` | Validation de démonstration du formulaire |
| `RECETTE-S03.md` | Grille des 12 tests, observations et preuves |
| `JOURNAL-CORRECTIONS.md` | Anomalies documentaires et changements associés |
| `evidence/` | Résultats automatisés et captures responsive |

## Dépendances externes

- Les photos et l'image de fond sont chargées depuis `images.unsplash.com` : une connexion Internet est nécessaire pour les afficher. Les images ne sont pas incluses dans le dépôt; vérifier les droits et conditions d'utilisation avant toute publication.
- Le site n'utilise aucune bibliothèque JavaScript/CSS, API, base de données ou service distant pour le formulaire.
- La recette S03 a été exécutée dans Chromium avec Playwright 1.65.1; ces outils n'ajoutent pas de dépendance au site.

## Limites connues

- Le contenu est fictif et le projet est un prototype scolaire statique, sans service de production.
- Le formulaire valide les champs dans le navigateur et affiche une confirmation de démonstration. Il ne transmet, n'enregistre ni ne publie aucune donnée.
- Les images dépendent d'un service externe et peuvent être indisponibles hors ligne ou changer.
- La recette responsive a été exécutée dans Chromium uniquement. Les autres navigateurs, les technologies d'assistance et les critères d'accessibilité n'ont pas fait l'objet d'un audit complet.

## Travaux restants avant une mise en production

1. Confirmer les droits d'utilisation des images ou les remplacer par des ressources maîtrisées et hébergées avec le site.
2. Si un vrai contact est nécessaire, définir et sécuriser un backend de formulaire, le traitement des données et l'information de confidentialité avant d'activer une transmission.
3. Tester les navigateurs et appareils cibles, le clavier et un lecteur d'écran; compléter l'audit d'accessibilité.
4. Choisir l'hébergement et vérifier les liens et ressources externes sur l'environnement de déploiement.

## Recette S03

Les 12 tests de liens, pages, retours, formulaire et responsive sont renseignés dans le [rapport de recette](RECETTE-S03.md). Les mesures aux largeurs 1366, 768, 375 et 320 px et les preuves sont consignées dans [`evidence/`](evidence/).

## Versionnement et dépôt distant

Le dépôt local suit la branche `main` et le dépôt GitHub configuré est [amrane2009/azure-prototype](https://github.com/amrane2009/azure-prototype), public. Les modifications de ce travail sont enregistrées localement. Aucune commande `git push` n'a été exécutée; rien de nouveau n'a été publié sur GitHub.
