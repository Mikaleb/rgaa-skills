---
name: rgaa-tables
description: Effectue des audits d'accessibilité numérique sur les tableaux de données et de mise en forme (layout) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Tableaux (Critères 5.1 à 5.8)

Ce skill permet d'auditer et de corriger l'accessibilité des tableaux (tableaux de données simples ou complexes, tableaux de mise en forme) dans les templates Vue et fichiers HTML selon les normes du RGAA 4.1.2.

## Quick Start
- **Tableau de données simple** : Utiliser `<caption>` pour le titre, `<th>` pour les en-têtes avec `scope="col"` ou `scope="row"`.
- **Tableau complexe** : Associer chaque cellule à ses en-têtes via les attributs `id` uniques sur les en-têtes et l'attribut `headers` sur les cellules.
- **Tableau de mise en forme** : Ajouter `role="presentation"` sur l'élément `<table>` et bannir les balises `<caption>`, `<th>`, `<thead>`, `<tfoot>`.

## Workflow principal
1. **Identifier le type de tableau** : Déterminer si le tableau sert à afficher des données (Data Table) ou à positionner des éléments (Layout Table).
2. **Auditer selon la structure** :
   - Pour les tableaux de mise en forme -> Appliquer le [Critère 5.3 (Ordre linéarisé)](REFERENCE.md#53-linearisation-des-tableaux-de-mise-en-forme-critere-53) et le [Critère 5.8 (Absence d'éléments sémantiques de données)](REFERENCE.md#58-tableaux-de-mise-en-forme-et-elements-de-donnees-critere-58).
   - Pour les tableaux de données complexes -> Appliquer le [Critère 5.1 & 5.2 (Résumé)](REFERENCE.md#51-resume-des-tableaux-complexes-critere-51) et le [Critère 5.7 (Association id/headers)](REFERENCE.md#57-association-des-cellules-avec-leurs-en-tetes-critere-57).
   - Pour tous les tableaux de données -> Vérifier le titre [Critères 5.4 & 5.5](REFERENCE.md#54--55-titre-des-tableaux-de-donnees-criteres-54--55) et la déclaration des en-têtes [Critère 5.6](REFERENCE.md#56-declaration-des-en-tetes-de-colonne-et-de-ligne-critere-56).
3. **Consulter les exemples** : Voir [EXAMPLES.md](EXAMPLES.md) pour les modèles de code.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
