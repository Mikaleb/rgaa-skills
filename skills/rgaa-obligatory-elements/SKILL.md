---
name: rgaa-obligatory-elements
description: Effectue des audits d'accessibilité numérique sur les éléments obligatoires (DOCTYPE, syntaxe HTML, langue par défaut, titre de page, changements de langue, structure sémantique) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Éléments obligatoires (Critères 8.1 à 8.10)

Ce skill permet d'auditer et de corriger l'accessibilité de la structure de base des pages web, la pertinence du type de document, la gestion des langues (par défaut et changements de langue), le titre des pages, la validité syntaxique (W3C) et l'utilisation correcte des balises sémantiques.

## Quick Start
- **DOCTYPE (8.1)** : Toujours déclarer un `<!DOCTYPE html>` valide en première ligne avant la balise `<html>`.
- **Validité du code (8.2)** : Veiller à la conformité syntaxique (imbrications valides, IDs uniques dans toute la page, attributs non doublés).
- **Langue par défaut (8.3 - 8.4)** : Toujours définir la langue principale avec `<html lang="fr">` (ou le code ISO approprié).
- **Titre de la page (8.5 - 8.6)** : Fournir un titre `<title>` unique, précis et dynamique pour chaque route ou page.
- **Changement de langue (8.7 - 8.8)** : Baliser tout mot ou phrase dans une langue différente avec `lang="en"`, `lang="de"`, etc. (sauf cas particuliers comme les noms propres).
- **Usage sémantique (8.9)** : Ne pas utiliser de balises à des fins purement graphiques ou de présentation, sauf div/span ou via `role="presentation"`.
- **Sens de lecture (8.10)** : Utiliser l'attribut `dir="rtl"` ou `dir="ltr"` de manière valide et pertinente pour les changements de sens de lecture.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
