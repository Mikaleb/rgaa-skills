---
name: rgaa-presentation
description: Effectue des audits d'accessibilité numérique sur la présentation des informations (styles, polices, reflow, contrastes, visibilité du focus, contenus cachés et additionnels) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Présentation des informations (Critères 10.1 à 10.14)

Ce skill permet d'auditer et de corriger la présentation visuelle et structurelle des informations pour garantir leur lisibilité, leur flexibilité face au zoom utilisateur, la clarté du focus clavier et le contrôle des contenus additionnels apparaissant au survol ou au focus.

## Quick Start
- **Feuilles de style (10.1 - 10.3)** : Séparer strictement le fond et la forme (pas de balises ou attributs de présentation obsolètes). Assurer que les informations restent présentes et ordonnées logiquement si CSS est désactivé.
- **Agrandissement du texte (10.4 & 10.12)** : Permettre un zoom texte et graphique jusqu'à 200% sans perte d'information. Veiller à ce que l'espacement personnalisé du texte (hauteur de ligne, marges, etc.) puisse être redéfini sans chevauchement.
- **Couleurs & Contrastes (10.5)** : Associer systématiquement une couleur de fond calculée (`background-color`) à toute déclaration de couleur de texte (`color`) et inversement.
- **Visibilité du lien & focus (10.6 - 10.7)** : Les liens signalés uniquement par la couleur doivent avoir un contraste de 3:1 avec le texte environnant et changer d'aspect au survol/focus. L'indicateur visuel de focus (`outline`) doit être bien visible (contraste >= 3:1).
- **Contenus cachés (10.8)** : Utiliser `aria-hidden="true"` ou l'attribut `hidden` de manière cohérente avec l'affichage réel.
- **Caractéristiques sensorielles (10.9 - 10.10)** : Ne jamais donner une information uniquement par la forme, la taille ou la position (ex. "cliquez sur le bouton rond").
- **Reflow (10.11)** : Éviter le double défilement. Le contenu doit s'adapter sans défilement horizontal à une largeur de 320px (défilement vertical uniquement).
- **Contenus additionnels (10.13 - 10.14)** : Les tooltips, menus volants ou popovers apparaissant au survol ou au focus doivent être contrôlables (échappables via la touche `Échap`, survolables sans disparaître et persistants).

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
