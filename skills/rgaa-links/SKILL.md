---
name: rgaa-links
description: Effectue des audits d'accessibilité numérique sur les liens texte, liens image, liens composites et liens SVG selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Liens (Critères 6.1 et 6.2)

Ce skill permet d'auditer et de corriger l'accessibilité des hyperliens (liens texte, liens images, liens composites, liens SVG) dans les templates Vue et fichiers HTML selon les normes du RGAA 4.1.2.

## Quick Start
- **Lien explicite** : Le texte du lien ou son contexte immédiat doit indiquer la destination exacte (ex: "Consulter la documentation" plutôt que "Cliquez ici").
- **Nom accessible** : Tout lien contenant uniquement un visuel ou une icône SVG doit posséder un attribut `aria-label` descriptif ou un texte caché de repli.
- **Label in Name** : Le nom accessible (ex: `aria-label`) d'un lien contenant du texte visible doit inclure textuellement l'intitulé visible.

## Workflow principal
1. **Identifier les liens** : Scanner les éléments `<a>` et `role="link"`.
2. **Auditer la sémantique et le nom** :
   - Vérifier la présence d'un intitulé ou alternative de nom accessible -> [Critère 6.2 (Présence d'intitulé)](REFERENCE.md#62-dans-chaque-page-web-chaque-lien-a-t-il-un-intitule-critere-62).
   - Vérifier le caractère explicite de la destination -> [Critère 6.1 (Lien explicite)](REFERENCE.md#61-chaque-lien-est-il-explicite-hors-cas-particuliers-critere-61).
   - Pour les liens mixtes textuels + ARIA -> Appliquer le test de correspondance exacte [Test 6.1.5 (Label in Name)](REFERENCE.md#test-615-correspondance-entre-intitule-visible-et-nom-accessible-label-in-name).
3. **Consulter les exemples** : Voir [EXAMPLES.md](EXAMPLES.md) pour les modèles de code.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
