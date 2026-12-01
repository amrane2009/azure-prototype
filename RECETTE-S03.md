# Recette S03 — AZURE

Date d'exécution : 1 décembre 2026  
Environnement : Chromium headless, Playwright 1.65.1, hauteur de fenêtre 900 px, fichiers ouverts localement.  
Résultat : **12 tests OK / 12**. Les observations et statuts détaillés sont consignés dans [`evidence/resultats-automatises.json`](evidence/resultats-automatises.json).

| ID | Action | Résultat attendu | Résultat observé | Statut | Preuve |
|---|---|---|---|---|---|
| S03-01 | Ouvrir l’accueil et contrôler le titre et les cartes. | La page AZURE s’affiche avec ses trois fiches. | Titre « AZURE \| Magazine nautique » ; 3 cartes présentes. | OK | Journal S03-01 ; [capture 1366 px](evidence/recette-1366px.png) |
| S03-02 | Cliquer Accueil, Yachts, Contact et le logo AZURE dans la navigation. | Chaque lien mène à sa page cible. | Yachts → `article.html` ; Contact → `contact.html` ; Accueil et logo → `index.html`. | OK | Journal S03-02 |
| S03-03 | Ouvrir la fiche yachts depuis sa carte d’accueil. | La fiche yachts s’affiche. | `article.html` ; titre « Les nouveaux yachts de luxe en 2026 ». | OK | Journal S03-03 |
| S03-04 | Ouvrir la fiche Saint-Tropez depuis sa carte d’accueil. | La fiche Saint-Tropez s’affiche. | `marina.html` ; titre « La marina de Saint-Tropez ». | OK | Journal S03-04 |
| S03-05 | Ouvrir la fiche Baléares depuis sa carte d’accueil. | La fiche Baléares s’affiche. | `baleares.html` ; titre « Les îles Baléares ». | OK | Journal S03-05 |
| S03-06 | Utiliser le lien de retour depuis `article.html`. | Retour à l’accueil. | `index.html` ; titre « AZURE \| Magazine nautique ». | OK | Journal S03-06 |
| S03-07 | Utiliser le lien de retour depuis `marina.html`. | Retour à l’accueil. | `index.html` ; titre « AZURE \| Magazine nautique ». | OK | Journal S03-07 |
| S03-08 | Utiliser le lien de retour depuis `baleares.html`. | Retour à l’accueil. | `index.html` ; titre « AZURE \| Magazine nautique ». | OK | Journal S03-08 |
| S03-09 | Soumettre le formulaire vide. | La validation navigateur bloque l’envoi sur le champ requis. | Le champ Nom est invalide (`required`) ; aucune confirmation n’apparaît. | OK | Journal S03-09 |
| S03-10 | Remplir les champs avec une adresse e-mail invalide et soumettre. | La validation native rejette l’adresse. | E-mail invalide détecté ; aucune confirmation n’apparaît. | OK | Journal S03-10 |
| S03-11 | Soumettre le formulaire avec des valeurs valides. | La démo confirme la validation sans transmettre de données. | « Démonstration : formulaire vérifié, aucune donnée transmise » ; URL inchangée sur `contact.html`. | OK | Journal S03-11 |
| S03-12 | Contrôler la vue responsive aux quatre largeurs demandées. | Aucun débordement horizontal ; grille 3, 2, puis 1 colonne. | 1366 px : 3 colonnes ; 768 px : 2 ; 375 et 320 px : 1. Les cinq pages ne débordent à aucune largeur. | OK | Journal S03-12 ; captures [1366 px](evidence/recette-1366px.png), [768 px](evidence/recette-768px.png), [375 px](evidence/recette-375px.png), [320 px](evidence/recette-320px.png) |

Les contrôles responsive ont vérifié `document.documentElement.scrollWidth` contre la largeur de fenêtre, sur l’accueil, les trois fiches et le contact. Les captures montrent la page d’accueil complète à chacune des quatre largeurs.

