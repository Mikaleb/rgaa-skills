# RGAA 4.1.2 Reference - Thématique 9: Structuration de l'information (Critères 9.1 - 9.4)

Ce document rassemble l'ensemble des critères, tests, méthodologies et cas particuliers de la thématique **Structuration de l'information** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 9.1 Dans chaque page web, l’information est-elle structurée par l’utilisation appropriée de titres ? (Critère 9.1)

### [Test 9.1.1] Pertinence de la hiérarchie entre les titres
Vérifier que la hiérarchie entre les titres (balise `<hx>` ou balise possédant un attribut WAI-ARIA `role="heading"` associé à un attribut `aria-level`) est pertinente.
*Méthodologie : Retrouver les titres, vérifier qu'il n'y a pas de saut incohérent dans le balisage (ex. passer d'un niveau h1 à un h3 sans h2 intermédiaire).*

### [Test 9.1.2] Pertinence du contenu de chaque titre
Vérifier que le contenu textuel de chaque titre identifié est pertinent au regard du contenu qu'il introduit.

### [Test 9.1.3] Structuration sémantique de tout passage constituant un titre
Vérifier que chaque passage de texte constituant visuellement un titre est structuré :
- Soit au moyen d’une balise `<hx>` ("x" désignant une valeur de 1 à 6).
- Soit au moyen d’une balise possédant un attribut WAI-ARIA `role="heading"` et un attribut `aria-level="x"`.

---

## 9.2 Dans chaque page web, la structure du document est-elle cohérente ? (Critère 9.2)

### [Test 9.2.1] Délimitation des zones principales du document (Landmarks)
Vérifier que la structure du document respecte les conditions suivantes :
- La zone d’en-tête de la page est structurée via une balise `<header>`.
- Les zones de navigation principales et secondaires sont structurées via une balise `<nav>`.
- La balise `<nav>` est réservée à la structuration des zones de navigation principales et secondaires.
- La zone de contenu principal est structurée via une balise `<main>`.
- Le document n'utilise qu'un seul élément `<main>` visible et lisible par les aides techniques (si d'autres occurrences existent, elles doivent posséder l'attribut `hidden`).
- La zone de pied de page est structurée via une balise `<footer>`.

#### Cas particuliers (Critère 9.2) :
- Lorsque le doctype de la page n'est pas HTML5, ce critère est **non applicable**.

---

## 9.3 Dans chaque page web, chaque liste est-elle correctement structurée ? (Critère 9.3)

### [Test 9.3.1] Listes non ordonnées
Vérifier que les informations regroupées visuellement sous forme de liste non ordonnée sont structurées :
- Soit via les balises HTML `<ul>` et `<li>`.
- Soit via les attributs WAI-ARIA `role="list"` et `role="listitem"`.

### [Test 9.3.2] Listes ordonnées
Vérifier que les informations regroupées visuellement sous forme de liste ordonnée sont structurées :
- Soit via les balises HTML `<ol>` et `<li>`.
- Soit via les attributs WAI-ARIA `role="list"` et `role="listitem"`.

### [Test 9.3.3] Listes de description
Vérifier que les informations regroupées sous forme de liste de description utilisent les balises `<dl>`, `<dt>` et `<dd>`.

---

## 9.4 Dans chaque page web, chaque citation est-elle correctement indiquée ? (Critère 9.4)

### [Test 9.4.1] Citations courtes
Vérifier que chaque citation courte (en ligne, insérée dans un paragraphe) est structurée au moyen d’un élément `<q>`.

### [Test 9.4.2] Blocs de citation
Vérifier que chaque bloc de citation (citation longue occupant un paragraphe entier) est structuré au moyen d’un élément `<blockquote>`.
