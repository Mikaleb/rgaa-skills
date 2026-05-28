---
name: rgaa-navigation
description: Effectue des audits d'accessibilité numérique sur la navigation (systèmes de navigation multiples, plan du site, moteur de recherche, liens d'évitement, ordre de tabulation, pièges au clavier, raccourcis clavier) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Navigation (Critères 12.1 à 12.11)

Ce skill permet d'auditer et de corriger l'accessibilité de la navigation et de l'interactivité clavier afin d'offrir une expérience de navigation fluide, rapide et sans obstacles (par exemple pour les utilisateurs d'aides techniques ou les personnes naviguant exclusivement au clavier).

## Quick Start
- **Systèmes de navigation multiples (12.1 - 12.5)** : Fournir au moins deux systèmes de navigation complémentaires sur le site (menu de navigation principale, plan du site représentatif et fonctionnel, moteur de recherche). Les implémenter de manière constante à la même place sur toutes les pages.
- **Liens d'évitement / Accès rapide (12.6 - 12.7)** : Inclure systématiquement un lien d'évitement "Aller au contenu principal" visible (ou visible à la prise de focus) tout en haut du code source de la page (avant la première balise `<main>`). Identifier les zones via des repères sémantiques (`<header>`, `<nav>`, `<main>`, `<footer>` ou rôles de landmarks).
- **Ordre de tabulation cohérent (12.8)** : Le focus clavier (`Tab` / `Maj+Tab`) doit suivre un ordre logique, cohérent avec la lecture, y compris lors des injections dynamiques par script (ex. focus repositionné à l'ouverture d'un dialogue).
- **Pas de piège au clavier (12.9)** : L'utilisateur ne doit jamais être bloqué sur un élément interactif. Il doit pouvoir en sortir via `Tab` / `Maj+Tab` ou via un raccourci clavier explicité (ex. flèches directionnelles).
- **Raccourcis à touche unique (12.10)** : Tout raccourci clavier n'utilisant qu'une seule touche (lettre, chiffre, symbole) doit pouvoir être désactivé, reconfiguré avec des touches de modification (Ctrl, Alt), ou n'être actif que lorsque le composant associé a le focus.
- **Accessibilité des contenus additionnels interactifs (12.11)** : Si une infobulle ou popover au survol contient des éléments interactifs (ex. un lien), ceux-ci doivent être atteignables au clavier.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
