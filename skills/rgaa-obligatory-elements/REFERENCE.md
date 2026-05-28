# RGAA 4.1.2 Reference - Thématique 8: Éléments obligatoires (Critères 8.1 - 8.10)

Ce document rassemble l'ensemble des critères, tests, méthodologies et cas particuliers de la thématique **Éléments obligatoires** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 8.1 Chaque page web est-elle définie par un type de document ? (Critère 8.1)

### [Test 8.1.1] Présence du type de document (DOCTYPE)
Pour chaque page web, vérifier que la balise `DOCTYPE` (par exemple `<!DOCTYPE html>`) est présente et placée avant la balise `<html>`.

### [Test 8.1.2] Validité du type de document
Vérifier que la déclaration de type de document est valide.

### [Test 8.1.3] Positionnement avant la balise `<html>`
Vérifier que la déclaration de type de document est située avant la balise `<html>` dans le code source.

*Méthodologie du test : Retrouver dans le document la balise DOCTYPE, et s'assurer qu'elle est placée en première ligne de code avant la balise `<html>` et qu'elle est syntaxiquement valide.*

---

## 8.2 Pour chaque page web, le code source généré est-il valide selon le type de document spécifié ? (Critère 8.2)

### [Test 8.2.1] Conformité syntaxique du code généré
Vérifier que le code HTML généré de la page respecte les conditions suivantes :
- Les balises, attributs et valeurs d'attributs respectent les règles d'écriture.
- L'imbrication des balises est conforme (ex. pas de balise inline contenant une balise bloc de façon interdite, pas de balise croisée).
- L'ouverture et la fermeture des balises sont conformes.
- Les valeurs d'attribut `id` sont **uniques** dans l'ensemble de la page.
- Les attributs ne sont pas doublés sur un même élément.

---

## 8.3 Dans chaque page web, la langue par défaut est-elle présente ? (Critère 8.3)

### [Test 8.3.1] Présence de l'indication de langue par défaut
Vérifier que la langue principale par défaut est déclarée au moyen :
- De l'attribut `lang` sur la balise `<html>` (pour HTML5 ou HTML4).
- Des attributs `lang` et `xml:lang` sur la balise `<html>` (pour XHTML 1.0).
- De l'attribut `xml:lang` sur la balise `<html>` (pour XHTML 1.1).
- À défaut, sur chaque élément de texte ou sur l'un de ses parents.

---

## 8.4 Pour chaque page web ayant une langue par défaut, le code de langue est-il pertinent ? (Critère 8.4)

### [Test 8.4.1] Validité et pertinence du code de langue par défaut
Vérifier que le code de langue par défaut :
- Est valide (conforme à la norme ISO 639-1 ou ISO 639-2 et suivantes).
- Est pertinent (indique la langue principale réelle du document, ex. `"fr"` pour le français, `"en"` pour l'anglais).

---

## 8.5 Chaque page web a-t-elle un titre de page ? (Critère 8.5)

### [Test 8.5.1] Présence du titre de page (`<title>`)
Vérifier qu'un titre de page est structuré au moyen d'un élément `<title>` au sein de la zone `<head>` du document.

---

## 8.6 Pour chaque page web ayant un titre de page, ce titre est-il pertinent ? (Critère 8.6)

### [Test 8.6.1] Pertinence de la balise `<title>`
Vérifier que le contenu de l'élément `<title>` est suffisamment pertinent :
- Il doit permettre d'identifier précisément le sujet ou le but de la page.
- Il doit permettre à l'utilisateur de situer facilement la page dans son historique de navigation ou sa liste d'onglets.
- Pour les applications à page unique (SPA), le titre doit être mis à jour dynamiquement à chaque changement de page/route.

---

## 8.7 Dans chaque page web, chaque changement de langue est-il indiqué dans le code source ? (Critère 8.7)

### [Test 8.7.1] Indication de changement de langue
Chaque texte écrit dans une langue différente de la langue par défaut de la page doit posséder une indication de langue :
- Soit au moyen de l'attribut `lang` (et/ou `xml:lang`) sur l'élément direct contenant le texte.
- Soit au moyen de l'attribut `lang` (et/ou `xml:lang`) sur l'un de ses parents.

#### Cas particuliers (Critère 8.7) :
Le critère est **non applicable** pour :
- Les noms propres.
- Les mots d'origine étrangère présents dans le dictionnaire officiel de la langue par défaut de la page.
- Les termes de langue étrangère saisis par l'utilisateur et rappelés dans la page (ex. recherche utilisateur).
- Les textes dont la langue ne peut pas être déterminée, ou issus d'une langue morte ou imaginaire.
- Les termes passés dans l'usage courant (ex. "newsletter"), sauf si leur mauvaise prononciation induit une incompréhension de restitution.

---

## 8.8 Dans chaque page web, le code de langue de chaque changement de langue est-il valide et pertinent ? (Critère 8.8)

### [Test 8.8.1] Validité et pertinence des codes de changement de langue
Pour chaque passage de langue identifié au critère 8.7, vérifier que :
- Le code de langue utilisé est valide (ISO 639).
- Le code de langue est pertinent au regard du texte concerné.

---

## 8.9 Dans chaque page web, les balises ne doivent pas être utilisées uniquement à des fins de présentation ? (Critère 8.9)

### [Test 8.9.1] Absence de détournement sémantique
Les balises sémantiques (à l'exception de `<div>`, `<span>` et `<table>`) ne doivent pas être utilisées uniquement à des fins de présentation graphique.
- Un élément sémantique ne doit pas être utilisé hors contexte (ex. utiliser une balise `<h1>` à `<h6>` pour grossir visuellement un texte qui n'est pas un titre, utiliser `<blockquote>` uniquement pour appliquer une marge, etc.).
- Si un élément sémantique est utilisé à des fins de présentation, vérifier que l'élément est pourvu de l'attribut `role="presentation"` (ou `role="none"`) et que son usage est justifié.

---

## 8.10 Dans chaque page web, les changements du sens de lecture sont-ils signalés ? (Critère 8.10)

### [Test 8.10.1] Présence de l'attribut `dir` pour changement de sens de lecture
Chaque texte dont le sens de lecture (ex. droite à gauche pour l'arabe ou l'hébreu) est différent du sens par défaut du document doit être contenu dans une balise munie de l'attribut `dir`.

### [Test 8.10.2] Validité et pertinence de la valeur de l'attribut `dir`
Vérifier que :
- La valeur de l'attribut `dir` est conforme (`rtl` pour *right-to-left* ou `ltr` pour *left-to-right*).
- La valeur de l'attribut `dir` est pertinente par rapport au texte affiché.
