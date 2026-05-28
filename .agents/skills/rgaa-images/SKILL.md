---
name: rgaa-images
description: Effectue des audits d'accessibilité numérique sur les images, SVGs, Canvas, area, et boutons graphiques selon la thématique Images du RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Images (Critères 1.1 à 1.6)

Ce skill permet d'auditer et de corriger l'accessibilité des images dans les templates Vue et fichiers HTML selon les normes du RGAA 4.1.2.

## Quick Start
- **Image de décoration** : `alt=""` ou `aria-hidden="true"`.
- **Image informative** : `alt="Description de l'information"` ou `aria-label` sur SVG avec `role="img"`.
- **SVG décoratif** : `aria-hidden="true" focusable="false"`.

## Workflow principal
1. **Identifier les éléments graphiques** : Scanner `<img>`, `<svg>`, `<canvas>`, `<input type="image">`, `<area>`, `<object>`, `<embed>` et `role="img"`.
2. **Déterminer le rôle** : Classer chaque élément comme porteur d'information (Informatif) ou purement esthétique (Décoration).
3. **Appliquer les critères de référence** :
   - Pour les images porteuses d'information -> Appliquer [Critère 1.1 (Existence d'alternative)](REFERENCE.md#1-alternatives-des-images-porteuses-dinformation-critere-11) et [Critère 1.3 (Pertinence)](REFERENCE.md#3-pertinence-des-alternatives-textuelles-critere-13).
   - Pour les images décoratives -> Appliquer [Critère 1.2 (Ignorer par les technologies d'assistance)](REFERENCE.md#2-decoration-et-technologies-dassistance-critere-12).
   - Pour les CAPTCHAs -> Appliquer [Critères 1.4 & 1.5](REFERENCE.md#4-captchas-et-images-test-critere-14).
   - Pour les graphiques complexes -> Appliquer [Critère 1.6 (Description détaillée)](REFERENCE.md#6-descriptions-detaillees-critere-16).
4. **Vérifier les exemples de code** : Se référer aux patterns dans [EXAMPLES.md](EXAMPLES.md) pour les corrections de code.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
