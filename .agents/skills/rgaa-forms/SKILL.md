---
name: rgaa-forms
description: Effectue des audits d'accessibilité numérique sur les formulaires (étiquettes, contrôles de saisie, messages d'erreurs, suggestions de correction et remplissage automatique autocomplete) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Formulaires (Critères 11.1 à 11.13)

Ce skill permet d'auditer, de concevoir et de corriger l'accessibilité de l'ensemble des formulaires et des champs de saisie interactifs afin de garantir leur exploitabilité par tous les utilisateurs, y compris ceux naviguant à l'aide de technologies d'assistance.

## Quick Start
- **Étiquettes de champs (11.1 - 11.4)** : Chaque champ doit avoir une étiquette accessible et pertinente (`<label for="ID">`, `aria-label`, `aria-labelledby` ou `title`). L'étiquette doit être visuellement accolée au champ (au-dessus ou à gauche pour les inputs classiques, au-dessous ou à droite pour les cases à cocher/boutons radio).
- **Regroupements (11.5 - 11.8)** : Regrouper les champs ou items de même nature via `<fieldset>` et `<legend>` (ou `role="group"` / `role="radiogroup"` avec labels ARIA). Utiliser `<optgroup>` pour structurer les balises `<select>`.
- **Intitulés de boutons (11.9)** : Chaque bouton doit avoir un intitulé visible et un nom accessible pertinent (Label in Name).
- **Contrôle de saisie & Erreurs (11.10 - 11.11)** : Indiquer clairement les champs obligatoires (attribut `required` ou `aria-required="true"`). En cas d'erreur de saisie, marquer le champ via `aria-invalid="true"`, lier le message d'erreur explicite via `aria-describedby` et proposer des suggestions de correction.
- **Formulaires sensibles (11.12)** : Pour les transactions financières, juridiques ou modifications de données personnelles, offrir un mécanisme de validation par étape, de confirmation ou d'annulation.
- **Remplissage automatique (11.13)** : Utiliser systématiquement l'attribut `autocomplete` avec des valeurs standardisées valides (ex. `given-name`, `email`, `tel`) pour faciliter la saisie automatique.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
