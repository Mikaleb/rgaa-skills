---
name: rgaa-scripts
description: Vérifie la compatibilité des scripts avec les technologies d'assistance, les états ARIA, le contrôle clavier/pointeur, les changements de contexte et les messages de statut selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Scripts (Critères 7.1 à 7.5)

Ce skill permet d'auditer, de concevoir et de corriger l'accessibilité des scripts JavaScript et des composants interactifs dynamiques (widgets) selon le Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

## Quick Start
- **Rôle, Nom, État (7.1)** : Utiliser des rôles ARIA cohérents (`role="button"`, `role="dialog"`, etc.), un nom accessible pertinent (ex. `aria-label` ou intitulé visible) et mettre à jour les états (`aria-expanded`, `aria-selected`, `aria-checked`).
- **Contrôle Clavier (7.3)** : Rendre tous les éléments interactifs focusables au clavier (`tabindex="0"`) et activables via les touches de validation (`Entrée`, `Espace`), ou gérer la navigation au clavier (flèches directionnelles). Ne jamais supprimer ou déplacer le focus de manière intempestive.
- **Changement de contexte (7.4)** : L'utilisateur doit initier ou être prévenu de tout changement de contexte (soumission de formulaire automatique, déplacement automatique du focus, etc.).
- **Messages de statut (7.5)** : Utiliser `role="status"` ou `role="alert"` pour notifier dynamiquement l'utilisateur sans déplacer le focus.

## Workflow principal
1. **Recenser les composants dynamiques** : Lister tous les éléments interactifs et dynamiques gérés par JavaScript.
2. **Vérifier l'accessibilité ARIA (Critère 7.1)** :
   - Vérifier le rôle, le nom accessible et la mise à jour des états.
   - S'assurer que le nom accessible contient au moins l'intitulé textuel visible (Label in Name).
3. **Évaluer les alternatives sans JS (Critère 7.2)** :
   - Tester l'expérience lorsque JavaScript est inactif et valider la pertinence des alternatives fournies (ex. `<noscript>`, ou alternatives intégrées).
4. **Tester au clavier et au pointeur (Critère 7.3)** :
   - Naviguer entièrement au clavier (touches `Tab`, `Entrée`, `Espace`, flèches).
   - Valider la non-perte de focus (Test 7.3.2).
5. **Vérifier les changements de contexte (Critère 7.4)** :
   - S'assurer que tout changement automatique (ex. redirection, mise à jour AJAX majeure, ouverture intempestive) est précédé d'une alerte ou déclenché par une action utilisateur explicite.
6. **Vérifier les notifications dynamiques (Critère 7.5)** :
   - Appliquer le bon attribut de live-region (`role="status"`, `role="alert"`, `role="progressbar"`, `role="log"`) selon la nature de l'information.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
