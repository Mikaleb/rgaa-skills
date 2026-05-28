# Modèles et Exemples de Code - Tableaux (Thématique 5)

Ce document fournit des exemples de code concret (HTML et Vue) illustrant des implémentations non-conformes et conformes aux critères de la thématique Tableaux du RGAA 4.1.2.

---

## 1. Tableaux de Données Simples (Critères 5.4 & 5.6)

### ❌ Non-Conforme
Le tableau affiche des données structurées mais n'utilise pas de balises d'en-tête `<th>`. Les lignes et colonnes sont de simples cellules `<td>`. Aucun titre n'est associé au tableau.
```html
<table>
  <tr>
    <td>Mois</td>
    <td>Crédits Consommés</td>
  </tr>
  <tr>
    <td>Janvier</td>
    <td>1200</td>
  </tr>
</table>
```

###  Conforme
Utiliser un élément `<caption>` pour le titre et déclarer explicitement les en-têtes avec la balise `<th>` et l'attribut `scope` correspondant (`col` ou `row`).
```html
<table>
  <caption>Consommation de crédits de prospection par mois</caption>
  <thead>
    <tr>
      <th scope="col">Mois</th>
      <th scope="col">Crédits Consommés</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Janvier</th>
      <td>1200</td>
    </tr>
  </tbody>
</table>
```

---

## 2. Tableaux Complexes (Association id/headers) (Critère 5.7)

###  Conforme
Pour un tableau comportant des en-têtes imbriqués ou intermédiaires, utiliser des attributs `id` uniques sur les en-têtes et y lier chaque cellule de données avec l'attribut `headers`.
```html
<table>
  <caption>Taux de délivrabilité par type de messagerie</caption>
  <thead>
    <tr>
      <th id="empty-cell"></th>
      <th id="gsuite" colspan="2">Google Workspace</th>
      <th id="office" colspan="2">Microsoft Office 365</th>
    </tr>
    <tr>
      <th id="campagne">Campagne</th>
      <th id="g-open" headers="gsuite">Taux d'ouverture</th>
      <th id="g-reply" headers="gsuite">Taux de réponse</th>
      <th id="o-open" headers="office">Taux d'ouverture</th>
      <th id="o-reply" headers="office">Taux de réponse</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th id="c1" headers="campagne">Campagne Hiver</th>
      <td headers="c1 gsuite g-open">82%</td>
      <td headers="c1 gsuite g-reply">14%</td>
      <td headers="c1 office o-open">78%</td>
      <td headers="c1 office o-reply">11%</td>
    </tr>
  </tbody>
</table>
```

---

## 3. Tableaux de Mise en Forme (Layout Tables) (Critère 5.3 & 5.8)

### ❌ Non-Conforme
Le tableau sert uniquement à positionner des éléments de mise en page mais utilise des balises sémantiques réservées aux données (`<th>`, `<caption>`).
```html
<table>
  <caption>Mise en page</caption>
  <tr>
    <th>Zone Gauche</th>
    <td>Zone Droite</td>
  </tr>
</table>
```

###  Conforme
Ajouter l'attribut `role="presentation"` (ou `none`) sur l'élément `<table>` et supprimer toutes les balises et attributs sémantiques de données.
```html
<table role="presentation" class="layout-table">
  <tr>
    <td>Zone Gauche</td>
    <td>Zone Droite</td>
  </tr>
</table>
```
