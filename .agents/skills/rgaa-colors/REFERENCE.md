# RGAA 4.1.2 Reference - Theme 3: Colors & Contrast

This document compiles all the criteria, tests, and verification methodologies for the **Colors & Contrast** topic of the General Accessibility Improvement Framework (RGAA 4.1.2).

---

## 3.1 Dans chaque page web, l’information ne doit pas être donnée uniquement par la couleur. Critère 3.1

### [Test 3.1.1] Mots ou ensembles de mots
1. Retrouver dans le document les informations données par la couleur dans un mot ou un ensemble de mots.
2. Pour chacune de ces informations, vérifier qu’il existe un autre moyen de récupérer cette information (présence d’un attribut title, d’une icône ou d’un effet graphique de forme ou de position, un effet typographique comme le gras ou le soulignement).
3. Si c’est le cas, **le test est validé**.

### [Test 3.1.2] Indication de couleur dans un texte
1. Retrouver les indications de couleur données par un texte (ex: "les champs en rouge sont obligatoires").
2. Vérifier qu'un autre moyen de repérer l'information est disponible (ex: un symbole comme une astérisque `*`).

### [Test 3.1.3] Image transmettant des informations par la couleur
1. Retrouver les images transmettant des informations par la couleur (ex: diagrammes ou cartes).
2. Vérifier qu'un autre moyen (légendes textuelles directes, hachures géométriques distinctes) permet de distinguer les zones.

### [Test 3.1.4] Propriété CSS déterminant une couleur informative
1. Retrouver les changements d'états ou informations gérées uniquement par des couleurs en CSS (ex: coloration au survol/focus ou coloration de fond d'une cellule active).
2. Vérifier qu'une autre modification de style (soulignement, épaisseur de bordure) accompagne le changement.

### [Test 3.1.5 & 3.1.6] Médias temporels et non temporels
Vérifier que les informations transmises par la couleur dans les vidéos, audios ou médias statiques sont doublées d'une alternative textuelle ou sonore.

#### References
- **WCAG 2.1**: Success criterion(a) [1.3.1 (A)](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html), [1.4.1 (A)](https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html)
- **Sufficient technique(s) and/or failure(s)**: G14, G182, G111, G117, G138, G205
- **EN 301 549 V2.1.2 (2018-08)**: 9.1.3.1 Info and Relationships (A), 9.1.4.1 Use of color (A)

---

## 3.2 On each web page, is the contrast between the text color and its background color sufficiently high? Criterion 3.2

### [Test 3.2.1] Text and text-as-images without bold (< 24px)
The contrast ratio between the text and its background must be at least **4.5:1** (or a mechanism allows the user to switch to a compliant contrast ratio).

### [Test 3.2.2] Bold text and bold text-as-images (< 18.5px)
The contrast ratio between the text and its background must be at least **4.5:1** (or a mechanism allows the user to switch to a compliant contrast ratio).

### [Test 3.2.3] Text and text-as-images without bold (>= 24px)
The contrast ratio between the text and its background must be at least **3:1** (or a mechanism allows the user to switch to a compliant contrast ratio).

### [Test 3.2.4] Bold text and bold text-as-images (>= 18.5px)
The contrast ratio between the text and its background must be at least **3:1** (or a mechanism allows the user to switch to a compliant contrast ratio).

### [Test 3.2.5] Contrast mechanism accessibility
Verify that the high contrast switcher/mechanism itself has a sufficiently high contrast ratio (at least **4.5:1**).

#### Special Cases (Not Applicable):
- Organisation or company logos and brand names.
- Purely decorative text.
- Text inside disabled interface elements.

---

## 3.3 Dans chaque page web, les couleurs utilisées dans les composants d’interface ou les éléments graphiques porteurs d’informations sont-elles suffisamment contrastées ? Critère 3.3

### [Test 3.3.1] États des composants d'interface
Le rapport de contraste entre les couleurs d'un composant d'interface dans ses différents états (normal, focus, hover, actif, sélectionné) et l'arrière-plan contigu doit être de **3:1** au moins (ou un mécanisme de thème contrasté doit être disponible).

### [Test 3.3.2] Éléments graphiques informatifs
Le rapport de contraste entre les parties nécessaires à la compréhension d'un élément graphique (lignes de graphiques, icônes d'action) et l'arrière-plan doit être de **3:1** au moins.

### [Test 3.3.3] Couleurs contiguës au sein d'un graphique
Les couleurs contiguës entre elles nécessaires à la compréhension du graphique (ex: tranches adjacentes d'un camembert de données) doivent présenter un rapport de contraste de **3:1** au moins.

### [Test 3.3.4] Mécanisme de contraste des graphiques
S'assurer que le mécanisme d'affichage alternatif de contraste pour les graphiques respecte les ratios cibles.

#### Special Cases & Non Applicabilités:
- Composants d'interface inactifs (\`disabled\`).
- Bordure de focus native gérée par le navigateur sans modification.
- Icône accompagnée d'un texte d'explication conforme.
- Drapeaux réels, logotypes de marque, photos réelles, cartes thermiques (heatmaps).
