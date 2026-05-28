# RGAA 4.1.2 Reference - Thématique 10: Présentation de l'information (Critères 10.1 - 10.14)

Ce document rassemble l'ensemble des critères, tests, méthodologies et cas particuliers de la thématique **Présentation de l'information** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 10.1 Utilisation des feuilles de styles pour la présentation (Critère 10.1)

### [Test 10.1.1] Absence de balises de présentation obsolètes
Vérifier l’absence des éléments de présentation dans le code source : `<basefont>`, `<big>`, `<blink>`, `<center>`, `<font>`, `<marquee>`, `<s>`, `<strike>`, `<tt>`.
*(Note : La balise `<u>` est tolérée uniquement si le DOCTYPE est HTML5).*

### [Test 10.1.2] Absence d’attributs de présentation obsolètes
Vérifier l’absence d'attributs purement physiques ou de mise en forme : `align`, `alink`, `background`, `bgcolor`, `border`, `cellpadding`, `cellspacing`, `char`, `charoff`, `clear`, `color`, `compact`, `frameborder`, `hspace`, `link`, `marginheight`, `marginwidth`, `text`, `valign`, `vlink`, `vspace`, `size` (hors `<select>`), `width` (hors `<img>`, `<object>`, `<embed>`, `<canvas>`, `<svg>`), `height` (hors `<img>`, `<object>`, `<embed>`, `<canvas>`, `<svg>`).

### [Test 10.1.3] Utilisation détournée des espaces
Vérifier que les espaces vides ne sont pas utilisées pour séparer les lettres d'un mot, simuler des tableaux ou simuler des colonnes de texte.

---

## 10.2 Présence du contenu visible sans CSS (Critère 10.2)

### [Test 10.2.1]
Vérifier que lorsque les feuilles de styles (CSS) sont désactivées, l’ensemble des informations visibles et porteuses d’information restent présentes dans la page.

---

## 10.3 Compréhension de l'ordre de lecture sans CSS (Critère 10.3)

### [Test 10.3.1]
Vérifier que lorsque les feuilles de styles sont désactivées, le contenu textuel s'affiche dans un ordre de lecture logique et compréhensible (cohérent avec l'ordre de tabulation et le DOM).

---

## 10.4 Lisibilité lors de l'agrandissement de la taille des caractères (Critère 10.4)

### [Test 10.4.1] Non-perte d'information à 200%
Vérifier que l’augmentation de la taille des caractères jusqu’à 200% (zoom texte ou graphique du navigateur) ne provoque aucune perte d’information (pas de chevauchement, de texte tronqué, ou masqué).

### [Test 10.4.2] Effectivité de l'agrandissement
Vérifier que l'ensemble des textes est effectivement agrandi lors du zoom.

#### Cas particuliers (Critère 10.4) :
Font exception les sous-titres incrustés dans une vidéo, les textes en image, et les textes au sein de `<canvas>`.

---

## 10.5 Déclarations CSS de couleurs de fond et de police (Critère 10.5)

### [Test 10.5.1] Couleur de texte associée à une couleur de fond
Chaque déclaration CSS de couleur de police (`color`) sur un élément contenant du texte doit s'accompagner d'une couleur de fond (`background-color` ou `background`) explicite, ou héritée.

### [Test 10.5.2] Couleur de fond associée à une couleur de texte
Chaque déclaration de couleur de fond d'un élément contenant du texte doit s'accompagner d'une déclaration de couleur de police (`color`) explicite, ou héritée.

### [Test 10.5.3] Image de fond associée à une couleur de fond de secours
Chaque utilisation d’une image pour créer un fond d’un élément de texte doit s’accompagner d’une couleur de fond unie de secours, afin de garantir la lisibilité si l'image ne charge pas.

---

## 10.6 Visibilité des liens signalés uniquement par la couleur (Critère 10.6)

### [Test 10.6.1]
Chaque lien texte signalé uniquement par la couleur par rapport au texte environnant (sans soulignement natif ou bordure constante) doit :
- Avoir un rapport de contraste d'au moins **3:1** entre sa couleur et celle du texte environnant (pour les états non visité, visité, activé, survolé et focus).
- Disposer d’une indication visuelle supplémentaire (soulignement, changement de forme, icône) lors du survol et lors de la prise de focus.

---

## 10.7 Visibilité de la prise de focus (Critère 10.7)

### [Test 10.7.1]
Pour chaque élément pouvant recevoir le focus (liens, boutons, inputs, ou éléments avec `tabindex >= 0`), vérifier que l'indicateur visuel de focus :
- N'est pas supprimé ou dégradé (éviter `outline: none` sans alternative).
- Est visible et dispose d'un rapport de contraste d'au moins **3:1** par rapport au fond.

---

## 10.8 Cohérence des contenus cachés (Critère 10.8)

### [Test 10.8.1]
Chaque contenu caché (avec `hidden`, `display: none`, `visibility: hidden` ou `aria-hidden="true"`) doit :
- Soit avoir vocation à être totalement ignoré par les aides techniques.
- Soit devenir accessible et restituable suite à une action utilisateur au clavier ou pointeur, ou suite au déplacement dynamique du focus.
- L'attribut `aria-hidden="true"` doit être cohérent avec l'état visuel (ne pas appliquer `aria-hidden="true"` sur un élément visible et interactif).

---

## 10.9 & 10.10 Caractéristiques sensorielles (Critères 10.9 & 10.10)

### [Tests 10.9.1 à 10.9.4] Non-exclusivité des indices sensoriels
L'information ne doit jamais être donnée uniquement par la forme, la taille ou la position physique d'un élément (ex. "Cliquez sur le bouton de droite", "Les éléments en petits caractères sont facultatifs").

### [Tests 10.10.1 à 10.10.4] Pertinence des alternatives sensorielles
Vérifier que toute alternative à une indication sensorielle est pertinente et permet la transmission intégrale de l'information dans tous les contextes.

---

## 10.11 Évitement du double défilement / Reflow (Critère 10.11)

### [Test 10.11.1] Lecture horizontale (largeur 320px)
Pour les langues à lecture horizontale, le contenu doit se redistribuer (reflow) de manière à rester lisible sans nécessiter de défilement horizontal dans une fenêtre de **320px CSS** de large.

### [Test 10.11.2] Lecture verticale (hauteur 256px)
Pour les langues à lecture verticale, le contenu doit rester lisible sans défilement vertical dans une fenêtre de **256px CSS** de haut.

#### Cas particuliers (Critère 10.11) :
Font exception les images, cartes, graphiques, vidéos, diaporamas, jeux, et tableaux de données complexes.

---

## 10.12 Redéfinition des propriétés d’espacement du texte (Critère 10.12)

### [Test 10.12.1]
Le texte doit rester entièrement lisible et exploitable sans débordement ni chevauchement lorsque l'utilisateur applique les espacements suivants :
- Hauteur de ligne (`line-height`) augmentée à **1,5** fois la taille de la police.
- Espacement des paragraphes (`margin-bottom` des `<p>`) augmenté à **2** fois la taille de la police.
- Espacement des lettres (`letter-spacing`) augmenté à **0,12** fois la taille de la police.
- Espacement des mots (`word-spacing`) augmenté à **0,16** fois la taille de la police.

---

## 10.13 Contrôle des contenus additionnels au survol ou au focus (Critère 10.13)

### [Test 10.13.1] Possibilité de masquer le contenu (Escapable)
Le contenu additionnel (infobulles, popovers) doit pouvoir être masqué par l'utilisateur sans déplacer le pointeur ou le focus (ex. via la touche `Échap`), sauf s'il ne gêne pas la lecture.

### [Test 10.13.2] Survolable par le pointeur (Hoverable)
Le pointeur de la souris doit pouvoir être déplacé sur le contenu additionnel lui-même sans que celui-ci ne disparaisse.

### [Test 10.13.3] Persistant (Persistent)
Le contenu additionnel doit rester visible tant que le survol ou le focus reste actif, ou que l'utilisateur ne le ferme pas explicitement.

---

## 10.14 Accessibilité des contenus apparaissant via CSS (Critère 10.14)

### [Test 10.14.1]
Les contenus apparaissant au survol via la pseudo-classe `:hover` doivent également apparaître à la prise de focus clavier ou lors de l'activation du composant.

### [Test 10.14.2]
Les contenus apparaissant au focus via `:focus` doivent également apparaître au survol ou lors de l'activation.
