# RGAA 4.1.2 Reference - Thématique 5: Tableaux (Critères 5.1 - 5.8)

Ce document rassemble l'ensemble des critères, tests, et méthodologies de la thématique **Tableaux** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 5.1 Résumé des Tableaux Complexes (Critère 5.1)

> Chaque tableau de données complexe a-t-il un résumé ?

### [Test 5.1.1] Présence du résumé
Pour chaque tableau de données complexe, vérifier qu’un passage de texte permettant de comprendre sa nature et sa structure est présent :
- Soit dans l'élément `<caption>`.
- Soit dans l'attribut `summary` de l'élément `<table>` (HTML/XHTML antérieurs à HTML 5).
- Soit lié via l'attribut `aria-describedby`.

---

## 5.2 Pertinence du Résumé (Critère 5.2)

### [Test 5.2.1]
Vérifier que le contenu du résumé identifié au test 5.1.1 est pertinent pour aider à comprendre la structure complexe du tableau.

---

## 5.3 Linéarisation des Tableaux de Mise en Forme (Critère 5.3)

> Pour chaque tableau de mise en forme, le contenu linéarisé reste-t-il compréhensible ?

### [Test 5.3.1]
Pour chaque tableau de mise en forme (layout table), vérifier que :
- L’ordre d’accès aux cellules lors de la lecture linéaire est logique et cohérent.
- L’élément `<table>` est pourvu d’un attribut WAI-ARIA `role="presentation"` (ou `role="none"`).

---

## 5.4 & 5.5 Titre des Tableaux de Données (Critères 5.4 & 5.5)

### [Test 5.4.1] Association du Titre
Vérifier que le titre du tableau est fourni au moyen :
- Soit d'un élément `<caption>`.
- Soit d'un attribut `title`.
- Soit d'un attribut WAI-ARIA `aria-label`.
- Soit d'un attribut WAI-ARIA `aria-labelledby` référençant un passage de texte.

### [Test 5.5.1] Pertinence du Titre
Vérifier que le titre permet d'identifier le contenu du tableau de données de manière claire et concise.

---

## 5.6 Déclaration des En-têtes de Colonne et de Ligne (Critère 5.6)

> Pour chaque tableau de données, chaque en-tête de colonne et chaque en-tête de ligne sont-ils correctement déclarés ?

### [Test 5.6.1] En-têtes de colonnes
Vérifier que chaque en-tête s'appliquant à la totalité de la colonne est structuré au moyen :
- Soit d'un élément `<th>`.
- Soit d'un élément pourvu d'un attribut WAI-ARIA `role="columnheader"`.

### [Test 5.6.2] En-têtes de lignes
Vérifier que chaque en-tête s'appliquant à la totalité de la ligne est structuré au moyen :
- Soit d'un élément `<th>`.
- Soit d'un élément pourvu d'un attribut WAI-ARIA `role="rowheader"`.

### [Test 5.6.3] En-têtes intermédiaires / non totaux
Vérifier que chaque en-tête ne s'appliquant pas à la totalité de la ligne ou de la colonne est structuré au moyen d'une balise `<th>`.

### [Test 5.6.4] Cellules associées à plusieurs en-têtes
Vérifier qu'elles sont structurées au moyen de balises `<td>` ou `<th>`.

---

## 5.7 Association des Cellules avec leurs En-têtes (Critère 5.7)

> Pour chaque tableau de données, la technique appropriée permettant d’associer chaque cellule avec ses en-têtes est-elle utilisée ?

### [Test 5.7.1 & 5.7.2] En-têtes totaux (attribut scope)
Vérifier que chaque en-tête `<th>` s'appliquant à la totalité de la ligne/colonne possède :
- Soit un attribut `id` unique.
- Soit un attribut `scope` avec la valeur `"row"` (pour les lignes) ou `"col"` (pour les colonnes).
- Soit un attribut WAI-ARIA `role="rowheader"` ou `role="columnheader"`.

### [Test 5.7.3] En-têtes partiels / intermédiaires
L'élément `<th>` s'appliquant partiellement ne doit pas posséder d'attribut `scope` ni de rôles ARIA headers. Il doit obligatoirement posséder un attribut `id` unique.

### [Test 5.7.4] Liaison par attribut `headers`
Pour chaque cellule `<td>` ou `<th>` associée à plusieurs en-têtes complexes, vérifier qu'elle possède un attribut `headers` contenant la liste des identifiants (`id`) uniques des en-têtes associés, séparés par des espaces.

### [Test 5.7.5] Rôles ARIA
Vérifier la bonne affectation de `role="rowheader"` pour les lignes et `role="columnheader"` pour les colonnes.

---

## 5.8 Tableaux de Mise en Forme et Éléments de Données (Critère 5.8)

> Chaque tableau de mise en forme ne doit pas utiliser d’éléments propres aux tableaux de données.

### [Test 5.8.1]
Pour tout tableau de mise en forme (`role="presentation"` ou `none`) :
- L’élément `<table>` ne doit pas posséder d’attribut `summary` et ne doit contenir aucun élément `<caption>`, `<th>`, `<thead>`, `<tfoot>` ou rôles ARIA headers.
- Les éléments `<td>` ne doivent posséder aucun attribut `scope`, `headers` ou `axis`.
