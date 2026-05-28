# RGAA 4.1.2 Reference - Thématique 6: Liens (Critères 6.1 - 6.2)

Ce document rassemble l'ensemble des critères, tests, et méthodologies de la thématique **Liens** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 6.1 Chaque lien est-il explicite (hors cas particuliers) ? Critère 6.1

> L'intitulé ou le contexte du lien doit permettre d'en comprendre clairement la fonction et la destination.

### [Test 6.1.1] Liens Texte
1. Retrouver les liens texte.
2. Pour chaque lien, vérifier que ce qui permet d'en comprendre la fonction et la destination est soit l'intitulé du lien seul, soit l'intitulé additionné à son contexte immédiat (ex: le paragraphe de texte parent, le titre de section précédent).

### [Test 6.1.2] Liens Image
1. Retrouver les liens contenant uniquement une image (`<img>`, `role="img"`, `<area href="...">`, `<object>`, `<canvas>`, `<svg>`).
2. Vérifier que la fonction et la destination sont compréhensibles à partir de l'alternative textuelle de l'image ou de son contexte direct.

### [Test 6.1.3] Liens Composites
1. Retrouver les liens composites contenant à la fois du texte et des images.
2. Vérifier que la fonction et la destination sont compréhensibles via la combinaison du texte et de l'alternative textuelle de l'image (ou de son contexte).

### [Test 6.1.4] Liens SVG
1. Retrouver les liens SVG (éléments `<svg>` avec un élément enfant `<a>` pourvu de l'attribut `href` ou `xlink-href`).
2. Vérifier que la fonction/destination sont compréhensibles à partir de l'intitulé accessible du SVG (fourni par un élément `<text>` ou l'élément de nom accessible).

### [Test 6.1.5] Correspondance entre Intitulé Visible et Nom Accessible (Label in Name)
1. Pour tout lien possédant un intitulé textuel visible et un nom accessible redéfini (via `aria-label`, `aria-labelledby`, ou `title`) :
2. Vérifier que le nom accessible contient **exactement l'intitulé visible** (il est fortement recommandé de le placer au début du nom accessible).
- *Exception* : La ponctuation et les majuscules peuvent être ignorées. Si l'intitulé sert de symbole (ex: "B" pour "Gras", ">" pour "Suivant"), le nom accessible doit exprimer la fonction et non le caractère littéral.

---

## 6.2 Dans chaque page web, chaque lien a-t-il un intitulé ? Critère 6.2

> Chaque lien de la page doit posséder un intitulé.

### [Test 6.2.1]
1. Retrouver tous les liens (`<a>` ou éléments avec `role="link"`).
2. Vérifier que l'élément contient un intitulé textuel, une alternative textuelle ou un nom accessible non vide.
- *Note technique* : Les ancres pures (liens sans attribut `href` servant de point d'ancrage historique) ne sont pas concernées par ce critère.
