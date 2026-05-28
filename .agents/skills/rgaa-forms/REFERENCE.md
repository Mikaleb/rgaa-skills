# RGAA 4.1.2 Reference - Thématique 11: Formulaires (Critères 11.1 - 11.13)

Ce document rassemble l'ensemble des critères, tests, méthodologies, cas particuliers et notes de la thématique **Formulaires** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 11.1 Présence d'étiquette sur chaque champ (Critère 11.1)

### [Test 11.1.1] Liaison de l'étiquette
Chaque champ de formulaire doit avoir une étiquette accessible via l’une de ces conditions :
- Un attribut `aria-labelledby` pointant vers l'ID d'un passage de texte.
- Un attribut `aria-label`.
- Une balise `<label>` ayant un attribut `for` pointant vers l'ID unique du champ.
- Un attribut `title`.
- Un bouton adjacent fournissant une étiquette visible, combiné à un élément `<label>` masqué ou un attribut accessible (`aria-label`, `aria-labelledby`, `title`).

### [Test 11.1.2] Liaison ID / FOR
Pour chaque `<label>` associé, vérifier que le champ possède un attribut `id` dont la valeur correspond exactement à celle de l'attribut `for`.

### [Test 11.1.3] Étiquettes non visibles par défaut
Si l'étiquette n'est pas constamment visible ou accolée (utilisation de `aria-label` ou `aria-labelledby` non adjacent), s'assurer qu'un message d'aide visible est présent ou s'affiche à la prise de focus.

---

## 11.2 Pertinence des étiquettes (Critère 11.2)

### [Tests 11.2.1 à 11.2.4] Rôle explicite de l'étiquette
Vérifier que le contenu textuel fourni par `<label>`, `title`, `aria-label`, ou `aria-labelledby` permet de comprendre exactement la fonction et la nature de la saisie attendue.

### [Test 11.2.5] Label in Name (Intitulé visible vs accessible)
Si le champ dispose d'un intitulé textuel visible à l'écran, son nom accessible (défini par `aria-label`, `aria-labelledby`, `title` ou `<label>`) doit obligatoirement **contenir au moins l'intitulé textuel visible** (sensible à la casse et ponctuation tolérée).

### [Test 11.2.6] Boutons adjacents
Vérifier la pertinence textuelle si l'étiquette est fournie par un bouton adjacent.

---

## 11.3 Cohérence des étiquettes répétées (Critère 11.3)

### [Tests 11.3.1 & 11.3.2]
Les étiquettes des champs ayant la même fonction et répétés au sein d'une même page ou d'un ensemble de pages (ex. champ de recherche, adresse de facturation/livraison, etc.) doivent être identifiées de façon cohérente.

---

## 11.4 Positionnement des étiquettes (Critère 11.4)

### [Test 11.4.1] Accolement
Vérifier que chaque champ est visuellement accolé à son étiquette.

### [Test 11.4.2] Position pour les champs de saisie classiques (Input, Select, Textarea)
L'étiquette doit être positionnée immédiatement **au-dessus ou à gauche** du champ pour les langues de gauche à droite (`ltr`), et immédiatement au-dessus ou à droite pour les langues de droite à gauche (`rtl`).

### [Test 11.4.3] Position pour les cases à cocher & boutons radio (`checkbox`, `radio`, `switch`)
L'étiquette doit être positionnée immédiatement **au-dessous ou à droite** du champ pour les langues de gauche à droite (`ltr`), et immédiatement au-dessous ou à gauche pour les langues de droite à gauche (`rtl`).

---

## 11.5 & 11.6 Regroupement des champs et Légende (Critères 11.5 & 11.6)

### [Test 11.5.1] Regroupement sémantique
Les champs de même nature (ex. groupe de cases à cocher, date en 3 champs distincts, adresse) doivent être regroupés :
- Soit au moyen d’un élément `<fieldset>`.
- Soit au moyen d’un élément possédant un attribut WAI-ARIA `role="group"`.
- Soit via `role="radiogroup"` pour les séries de boutons radio.

### [Test 11.6.1] Légende du regroupement
- Si `<fieldset>` est utilisé, il doit contenir en premier enfant un élément `<legend>`.
- Si `role="group"` ou `role="radiogroup"` est utilisé, il doit être identifié par `aria-label` ou `aria-labelledby`.
- À défaut, chaque champ du groupe doit avoir un attribut individuel (`title`, `aria-label`, etc.) signalant son appartenance au groupe.

---

## 11.7 Pertinence de la Légende (Critère 11.7)

### [Test 11.7.1]
Vérifier que la légende du regroupement de champs de même nature permet de comprendre de manière pertinente la finalité du groupe.

---

## 11.8 Regroupement d'options dans les listes de choix (Critère 11.8)

### [Tests 11.8.1 à 11.8.3]
Pour chaque élément `<select>` contenant des groupes d'options de même nature, vérifier qu'ils sont regroupés dans une balise `<optgroup>` munie d'un attribut `label` textuel et pertinent.

---

## 11.9 Pertinence des boutons (Critère 11.9)

### [Test 11.9.1] Intitulé et nom accessible
Chaque bouton d'un formulaire doit avoir un intitulé visible et un nom accessible pertinent (value pour `<input type="submit">`, contenu pour `<button>`, alt pour `<input type="image">`, etc.).

### [Test 11.9.2] Label in Name des boutons
Le nom accessible du bouton doit contenir au moins son intitulé textuel visible à l'écran.

---

## 11.10 Contrôle de saisie, Champs obligatoires & Erreurs (Critère 11.10)

### [Tests 11.10.1 & 11.10.2] Indication des champs obligatoires
Tout champ obligatoire doit être signalé visuellement avant la validation (ex. astérisque ou texte dans le label). Il doit également être pourvu de l'attribut natif `required` ou de l'attribut WAI-ARIA `aria-required="true"`.

### [Tests 11.10.3 & 11.10.4] Identification des erreurs
En cas d'erreur de saisie ou d'omission d'un champ obligatoire :
- L'utilisateur doit être averti par un message d'erreur visible explicitant précisément le champ concerné.
- Le champ invalide doit recevoir l'attribut `aria-invalid="true"`.
- Le message d'erreur doit être localisé dans l'étiquette du champ ou dans un conteneur d'aide lié au champ via l'attribut `aria-describedby`.

### [Tests 11.10.5 à 11.10.7] Format et type de données
Les contraintes de formats (ex. format date `JJ/MM/AAAA`) doivent être indiquées dans le label ou dans un texte associé avant la validation. En cas de format invalide, appliquer également `aria-invalid="true"`.

---

## 11.11 Suggestions de correction (Critère 11.11)

### [Tests 11.11.1 & 11.11.2]
Si une erreur est détectée, le message d'erreur doit proposer, si nécessaire, des suggestions de correction (exemples de formats acceptés, corrections orthographiques courantes).

---

## 11.12 Prévention des erreurs sur données sensibles (Critère 11.12)

### [Tests 11.12.1 & 11.12.2]
Pour tout formulaire modifiant des données personnelles, effectuant des transactions financières, ou transmettant des examens :
- Offrir à l'utilisateur un mécanisme de confirmation explicite (ex. étape de validation récapitulative, case à cocher de confirmation).
- Ou permettre la modification, correction, ou récupération des données saisies après validation.

---

## 11.13 Remplissage automatique des champs / Autocomplete (Critère 11.13)

### [Test 11.13.1]
Chaque champ dont la saisie concerne les données personnelles de l'utilisateur (nom, prénom, adresse, email, téléphone, etc.) doit être muni d'un attribut `autocomplete` ayant une valeur standardisée, valide et pertinente (ex. `autocomplete="given-name"`, `autocomplete="email"`).
