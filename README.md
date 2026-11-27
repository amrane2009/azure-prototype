# azure-prototype

Prototype scolaire fictif du magazine AZURE, avec des fiches consacrées aux yachts, à la marina de Saint-Tropez et aux îles Baléares.

## Mise en page responsive

La règle `@media (max-width: 900px)` fait passer les cartes sur deux colonnes lorsque l'espace manque. Sous `700px`, `.header` empile le logo et le menu, tandis que `.cards` passe sur une colonne : les liens restent ainsi lisibles et les cartes ne sont pas trop étroites sur téléphone.

## Formulaire de démonstration

Le formulaire de `contact.html` utilise la validation native du navigateur (`required` et `type="email"`). `script.js` intercepte ensuite l'envoi valide et affiche une confirmation : aucune valeur n'est transmise, enregistrée ou publiée.