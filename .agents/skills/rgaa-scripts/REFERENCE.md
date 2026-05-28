# RGAA 4.1.2 Reference - Thématique 7: Scripts (Critères 7.1 - 7.5)

Ce document rassemble l'ensemble des critères, tests, et méthodologies de la thématique **Scripts** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 7.1 Chaque script est-il, si nécessaire, compatible avec les technologies d’assistance ?

### [Test 7.1.1] Accessibilité du rôle, nom, valeur et état
Pour chaque composant d'interface contrôlé par JavaScript, vérifier que :
- Le composant possède un rôle cohérent avec son usage (ex: bouton, lien, onglet).
- Le composant possède un nom accessible explicite.
- Le nom accessible est cohérent avec l'état de la fonctionnalité (ex: "Déplier" / "Replier").
- À défaut, un composant ou alternative accessible équivalente doit être proposé.

### [Test 7.1.2] Restitution conforme par les technologies d'assistance
Vérifier que le composant est correctement vocalisé et restitué par les lecteurs d'écran.

### [Test 7.1.3] Nom et rôle pertinents (Label in Name)
S'assurer que :
- Le composant possède un nom et un rôle pertinents.
- Si le composant a un intitulé textuel visible, son nom accessible redéfini (via `aria-label` ou `aria-labelledby`) doit contenir textuellement cet intitulé visible.

---

## 7.2 Pour chaque script ayant une alternative, cette alternative est-elle pertinente ? (Critère 7.2)

### [Test 7.2.1] Pertinence de l'alternative
Si JavaScript est désactivé ou non supporté, s'assurer que l'alternative (dans la page, via balises `<noscript>`, ou côté serveur) permet d'accéder aux mêmes informations et fonctionnalités.

### [Test 7.2.2] Mise à jour des éléments non textuels
Si un élément non textuel (image, graphique dynamique) est modifié par un script, vérifier que son alternative textuelle associée est mise à jour de manière pertinente.

---

## 7.3 Chaque script est-il contrôlable par le clavier et par tout dispositif de pointage ? (Critère 7.3)

### [Test 7.3.1] Opérabilité Clavier & Pointeur
Pour tout élément disposant d'un écouteur d'événement (`click`, `focus`, `mouseover`, `keydown`, `touch`, etc.) :
- Vérifier qu'il est accessible et atteignable au clavier avec la touche Tab.
- Vérifier qu'il est activable avec la touche Entrée (pour les boutons/liens) ou Space (pour les contrôles d'état).
- Pour les composants complexes (sliders, drag-and-drop), s'assurer qu'ils sont opérables avec les touches de direction ou qu'un bouton classique équivalent est présent.
- Vérifier qu'il est entièrement opérable avec tout dispositif de pointage (souris, tactile).

### [Test 7.3.2] Non-suppression du Focus
Un script ne doit jamais forcer le retrait ou la suppression du focus d'un élément qui vient de le recevoir (sauf réorientation légitime).

---

## 7.4 Changements de Contexte initiés par script (Critère 7.4)

### [Test 7.4.1]
Si un script initie un changement de contexte (ouverture d'un nouvel onglet, soumission de formulaire automatique, déplacement forcé du focus, mise à jour dynamique AJAX majeure) :
- Vérifier que l'utilisateur en est averti à l'avance par un texte.
- Ou que le changement est initié par une action explicite sur un bouton ou un lien.

---

## 7.5 Restitution des messages de statut (Critère 7.5)

### [Test 7.5.1, 7.5.2 & 7.5.3] Rôles ARIA et Live Regions
Vérifier que les notifications et alertes dynamiques générées sans déplacement de focus sont correctement restituées aux technologies d'assistance :
- **Succès ou résultat d'action** : utiliser l'attribut `role="status"` ou les attributs `aria-live="polite"` et `aria-atomic="true"`.
- **Suggestions ou alertes d'erreurs** : utiliser `role="alert"` ou `aria-live="assertive"` et `aria-atomic="true"`.
- **Barre de progression ou journal** : utiliser explicitement `role="progressbar"` ou `role="log"`.
