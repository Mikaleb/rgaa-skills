# RGAA 4.1.2 Reference - Thématique 12: Navigation (Critères 12.1 - 12.11)

Ce document rassemble l'ensemble des critères, tests, méthodologies et cas particuliers de la thématique **Navigation** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 12.1 Systèmes de navigation multiples (Critère 12.1)

### [Test 12.1.1]
Chaque ensemble de pages du site doit disposer d'au moins **deux systèmes de navigation différents** parmi les suivants :
- Un menu de navigation principale ET un plan du site.
- Un menu de navigation principale ET un moteur de recherche.
- Un moteur de recherche ET un plan du site.

#### Cas particuliers (Critère 12.1) :
- Non applicable si le site web est constitué d'une seule page ou d'un nombre très limité de pages (dont toutes les pages sont atteignables directement depuis la page d'accueil).
- Non applicable pour les pages faisant partie d'un processus linéaire (ex. processus de commande ou de paiement multi-étapes).

---

## 12.2 Constance de la présentation et de l'emplacement (Critère 12.2)

### [Test 12.2.1]
Pour chaque page d'un ensemble de pages, vérifier que :
- Les menus et barres de navigation se situent toujours à la même place visuelle dans la présentation.
- Les menus et barres de navigation se présentent dans le même ordre relatif dans la structure du code source.

#### Cas particuliers (Critère 12.2) :
- Non applicable pour les étapes de processus linéaires, la page d'accueil ou si la modification fait suite à un choix explicite de l'utilisateur.

---

## 12.3 Pertinence de la page « plan du site » (Critère 12.3)

### [Tests 12.3.1 à 12.3.3]
Si un plan du site est proposé :
- Vérifier qu'il est représentatif de l'architecture générale du site (sans être excessivement profond ou complexe).
- Vérifier que tous ses liens sont fonctionnels, à jour et dirigent vers les pages correspondantes à leur intitulé.

---

## 12.4 & 12.5 Constance d'accès au plan du site et moteur de recherche (Critères 12.4 & 12.5)

### [Tests 12.4.1 à 12.4.3 & 12.5.1 à 12.5.3]
L'accès au plan du site (ex. lien dans le footer) et au moteur de recherche (ex. champ de saisie dans le header) doit :
- S'effectuer à partir d'une fonctionnalité identique (type d'élément identique).
- Être situé à la même place visuelle.
- Se situer au même emplacement structurel dans l'ordre relatif du code source.

---

## 12.6 Évitement et accès rapide aux zones clés / Landmarks (Critère 12.6)

### [Test 12.6.1]
Chaque zone majeure de regroupement de contenus (en-tête, navigation, contenu principal, pied de page, moteur de recherche) doit pouvoir être atteinte ou évitée en respectant au moins l’une de ces conditions :
- La zone possède un rôle WAI-ARIA de type landmark correspondant à sa nature (ou balise sémantique HTML5 équivalente).
- La zone possède un titre de hiérarchie (`<hx>`) explicite.
- La zone peut être masquée ou évitée par un bouton ou lien d'évitement la précédant immédiatement dans le code source.
- La zone peut être atteinte par un lien d'accès rapide visible ou visible à la prise de focus.

---

## 12.7 Liens d'évitement vers le contenu principal / Skip Links (Critère 12.7)

### [Test 12.7.1] Présence du lien d'évitement
Vérifier la présence d'un lien d'évitement permettant d'accéder directement au contenu principal (l'élément `<main>` visible) ou d'éviter le bloc de navigation en haut de page.

### [Test 12.7.2] Constance et visibilité
Le lien d'évitement doit :
- Être positionné à la même place visuelle et structurelle sur toutes les pages.
- Être visible en permanence ou devenir **parfaitement visible à la prise de focus clavier** lors de la première tabulation.
- Être pleinement fonctionnel (déplacer le focus clavier réel sur la cible, pas seulement visuellement).

---

## 12.8 Cohérence de l'ordre de tabulation (Critère 12.8)

### [Test 12.8.1] Navigation séquentielle cohérente
Parcourir l'ensemble de la page avec la touche `Tab` (et `Maj+Tab`). Le focus doit se déplacer de manière logique et cohérente avec la lecture et l'ordre des éléments informatifs. Dans les overlays/modales, le focus clavier doit être **piégé (focus trap)** à l'intérieur du conteneur.

### [Test 12.8.2] Injections dynamiques
À l'activation d'un déclencheur affichant ou insérant du contenu dynamiquement (ex. ouverture d'un accordéon, d'une modale, ou mise à jour AJAX), le focus doit être repositionné de façon cohérente (ex. sur le premier élément interactif du nouveau contenu).

---

## 12.9 Absence de piège au clavier (Critère 12.9)

### [Test 12.9.1]
Pour tout élément recevant le focus, l'utilisateur ne doit pas se retrouver bloqué au clavier. Il doit pouvoir atteindre l'élément suivant ou précédent :
- Soit avec la touche de tabulation (`Tab` ou `Maj+Tab`).
- Soit via un raccourci clavier ou une touche de navigation alternative documentée (ex. flèches directionnelles).

---

## 12.10 Contrôle des raccourcis clavier à touche unique (Critère 12.10)

### [Test 12.10.1]
Si le site implémente des raccourcis clavier n'utilisant qu'une seule touche (lettre, chiffre, symbole) :
- Fournir un mécanisme pour **désactiver** le raccourci.
- Ou offrir la possibilité de reconfigurer la touche en lui associant une touche de modification (ex. `Ctrl`, `Alt`, `Maj`).
- Ou limiter l'activation du raccourci uniquement lorsque le focus est explicitement positionné sur le composant associé.

---

## 12.11 Accessibilité des contenus additionnels interactifs (Critère 12.11)

### [Test 12.11.1]
Si un contenu additionnel (comme une infobulle ou une popover) apparaît au survol ou focus et contient des éléments interactifs (ex. un lien hypertexte, un bouton), vérifier que ces sous-éléments sont **atteignables et activables au clavier**.
