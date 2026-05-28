---
name: rgaa-information-structure
description: Effectue des audits d'accessibilité numérique sur la structuration de l'information (hiérarchie des titres, zones de repères sémantiques, listes et citations) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Structuration de l'information (Critères 9.1 à 9.4)

Ce skill permet d'auditer et de corriger l'accessibilité de la structure de l'information dans les pages web, assurant une navigation fluide pour les utilisateurs d'aides techniques grâce à un balisage logique.

## Quick Start
- **Titres (9.1)** : Utiliser des balises `<hx>` ou `role="heading"` avec `aria-level`. Assurer une hiérarchie cohérente (pas de saut de niveau, ex. de `<h1>` directement à `<h3>`) et des contenus de titres pertinents.
- **Structure du document (9.2)** : Structurer avec les balises HTML5 : `<header>` (en-tête), `<nav>` (zones principales/secondaires de navigation uniquement), `<main>` (un seul visible dans la page pour le contenu principal), et `<footer>` (pied de page).
- **Listes (9.3)** : Utiliser `<ul>`/`<li>` pour les listes non ordonnées, `<ol>`/`<li>` pour les listes ordonnées, et `<dl>`/`<dt>`/`<dd>` pour les listes de description, ou leurs équivalents ARIA.
- **Citations (9.4)** : Baliser les citations courtes en ligne via `<q>` et les blocs de citations plus longs via `<blockquote>`.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
