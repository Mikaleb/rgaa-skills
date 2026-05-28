---
name: rgaa-consultation
description: Effectue des audits d'accessibilité numérique sur la consultation générale (limites de temps, redirections, nouvelles fenêtres, accessibilité des documents bureautiques PDF/Office, art ASCII, flashs lumineux, contenus en mouvement, orientation, gestes simples/complexes, annulation pointeur et détection de mouvements) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Consultation (Critères 13.1 à 13.12)

Ce skill permet d'auditer et de corriger les fonctionnalités liées à la consultation générale des contenus : maîtrise du temps, fenêtres surgissantes, fichiers bureautiques téléchargeables (PDF, Word), alternatives textuelles aux contenus cryptiques, évitement des crises d'épilepsie liées aux flashs, contrôle des animations, et compatibilité avec les interactions mobiles avancées (orientation, pointeur, gestes complexes et capteurs de mouvements).

## Quick Start
- **Limites de temps & sessions (13.1)** : L'utilisateur doit pouvoir désactiver, prolonger (avec un avertissement d'au moins 20 secondes) ou reculer les délais de session, sauf s'ils sont essentiels. Les redirections `<meta>` doivent être immédiates.
- **Nouvelles fenêtres (13.2)** : Interdire l'ouverture de pop-ups sans action explicite de l'utilisateur.
- **Documents bureautiques (13.3 - 13.4)** : Chaque PDF, Word, Excel ou EPUB proposé au téléchargement doit être accessible (validé via PAC ou MS Office) ou posséder une version HTML alternative équivalente.
- **Contenus cryptiques (13.5 - 13.6)** : Fournir un attribut `title` pertinent ou une explication à proximité pour les émoticônes, l'art ASCII ou les syntaxes complexes.
- **Flashs lumineux (13.7)** : Limiter les flashs visuels à moins de 3 par seconde ou restreindre leur surface cumulée à moins de 21 824 pixels pour prévenir les crises photosensibles.
- **Contenus en mouvement (13.8)** : Offrir un mécanisme de pause ou arrêt (ex. bouton Pause sur un carrousel automatique) pour tout mouvement de plus de 5 secondes.
- **Orientation & Mobiles (13.9 - 13.12)** :
  - La page doit être pleinement consultable en portrait comme en paysage.
  - Offrir une alternative simple en un clic (ex. bouton suivant/précédent) à tout geste tactile complexe (balayage, pincement, tracé continu).
  - Déclencher les actions au relâchement du clic/toucher (`click`, `mouseup`, `touchend`), pas à la pression (`mousedown`).
  - Toute action basée sur le mouvement physique de l'appareil (secouer, etc.) doit pouvoir être désactivée et être réalisable via des boutons classiques.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
