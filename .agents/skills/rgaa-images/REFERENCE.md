# RGAA 4.1.2 - Thématique 1: Images (Critères 1.1 - 1.6)

Ce document rassemble l'ensemble des critères, tests, et méthodologies exactes de la thématique **Images** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 1. Alternatives des Images Porteuses d'Information (Critère 1.1)

> Chaque image porteuse d’information a-t-elle une alternative textuelle ?

### [Test 1.1.1] Balise `<img>` ou `role="img"`
1. Retrouver les éléments `<img>` ou ayant l'attribut `role="img"`.
2. Déterminer si l'image est porteuse d'information.
3. Pour un élément `<img>`, vérifier la présence d'au moins une alternative parmi :
   - `aria-labelledby` (passage de texte associé)
   - `aria-label` (contenu textuel)
   - `alt` (attribut alt)
   - `title` (attribut title)
4. Pour un élément avec `role="img"`, vérifier la présence d'au moins une alternative parmi :
   - `aria-labelledby`
   - `aria-label`
5. Si au moins une alternative textuelle est trouvée, le test est validé.

### [Test 1.1.2] Zone d'image réactive (`<area>`)
1. Retrouver les éléments `<area>`.
2. Déterminer si la zone réactive est porteuse d'information.
3. Vérifier la présence d'au moins une alternative parmi :
   - `aria-label`
   - `alt`
4. Si au moins une alternative textuelle est trouvée, le test est validé.

### [Test 1.1.3] Bouton graphique (`<input type="image">`)
1. Retrouver les éléments `<input type="image">`.
2. Déterminer si l'image utilisée est porteuse d'information.
3. Vérifier la présence d'au moins une alternative parmi :
   - `aria-labelledby`
   - `aria-label`
   - `alt`
   - `title`
4. Si au moins une alternative textuelle est trouvée, le test est validé.

### [Test 1.1.4] Image réactive côté serveur (`<img>` avec attribut `ismap`)
1. Retrouver les éléments `<img>` avec l'attribut `ismap`.
2. Vérifier la présence d'un lien ou groupe de liens adjacents permettant d'accéder aux mêmes ressources.

### [Test 1.1.5] Image vectorielle (`<svg>`)
1. Retrouver les éléments `<svg>` porteurs d'information.
2. S'assurer que l'élément `<svg>` possède un attribut `role="img"`.
3. Vérifier la présence d'au moins une alternative parmi :
   - Élément `<title>` enfant de `<svg>`
   - `aria-labelledby`
   - `aria-label`
4. Si au moins une alternative textuelle est trouvée, le test est validé.

### [Test 1.1.6] Image objet (`<object>` avec attribut `type="image/..."`)
1. Retrouver les éléments `<object>` pourvus de l'attribut `type="image/..."` porteurs d'information.
2. Vérifier que l'élément `<object>` possède un attribut `role="img"` et au moins une alternative textuelle parmi :
   - `aria-labelledby`
   - `aria-label`
   - `title`
3. Sinon, vérifier qu'il est immédiatement suivi d'un lien/bouton adjacent ou d'un mécanisme de remplacement permettant d'accéder au contenu alternatif.

### [Test 1.1.7] Image embarquée (`<embed>` avec attribut `type="image/..."`)
1. Retrouver les éléments `<embed>` pourvus de l'attribut `type="image/..."` porteurs d'information.
2. Vérifier que l'élément `<embed>` possède un attribut `role="img"` et au moins une alternative textuelle parmi :
   - `aria-labelledby`
   - `aria-label`
   - `title`
3. Sinon, vérifier qu'il est immédiatement suivi d'un lien/bouton adjacent ou d'un mécanisme de remplacement permettant d'accéder au contenu alternatif.

### [Test 1.1.8] Image bitmap (`<canvas>`)
1. Retrouver les éléments `<canvas>` porteurs d'information.
2. Vérifier que l'élément possède un attribut `role="img"` et au moins une alternative textuelle (`aria-labelledby` ou `aria-label`).
3. Sinon, vérifier la présence d'un contenu alternatif entre les balises `<canvas>` et `</canvas>`, ou d'un lien/bouton adjacent d'accès au contenu alternatif.

---

## 2. Décoration et Technologies d'Assistance (Critère 1.2)

> Chaque image de décoration est-elle correctement ignorée par les technologies d’assistance ?

### [Test 1.2.1] Balise `<img>` de décoration
Vérifier que l'image ne possède pas d'attributs `aria-labelledby`, `aria-label` ou `title`, et qu'elle possède :
- Soit un attribut alt vide (`alt=""`).
- Soit un attribut WAI-ARIA `aria-hidden="true"` ou `role="presentation"` (ou `role="none"`).

### [Test 1.2.2] Zone non cliquable (`<area>` sans attribut `href`)
Vérifier que l'élément ne possède pas d'attributs alternatives et possède :
- Soit un attribut alt vide (`alt=""`).
- Soit un attribut `aria-hidden="true"` ou `role="presentation"`.

### [Test 1.2.3] Image objet (`<object>`) de décoration
Vérifier que la balise ouvrante `<object>` ne possède pas d'attributs alternatives et :
- Possède un attribut `aria-hidden="true"`.
- Est dépourvue d'alternative textuelle (y compris entre les balises).

### [Test 1.2.4] Image vectorielle (`<svg>`) de décoration
Vérifier que l'élément `<svg>` ne possède pas d'attributs `aria-labelledby` ou `aria-label` et :
- Possède un attribut `aria-hidden="true"`.
- Ne contient pas d'éléments `<title>` et `<desc>` (ou vides).
- Est dépourvu d'attribut `title` (y compris sur ses enfants).

### [Test 1.2.5] Image bitmap (`<canvas>`) de décoration
Vérifier que l'élément `<canvas>` ne possède pas d'attributs alternatives et :
- Possède un attribut `aria-hidden="true"`.
- Ne contient aucun texte ou contenu alternatif entre `<canvas>` et `</canvas>`.

### [Test 1.2.6] Image embarquée (`<embed>`) de décoration
Vérifier que l'élément `<embed>` ne possède pas d'attributs alternatives et :
- Possède un attribut `aria-hidden="true"`.
- Est dépourvu de toute alternative textuelle.

---

## 3. Pertinence des Alternatives Textuelles (Critère 1.3)

> Pour chaque image porteuse d’information ayant une alternative textuelle, cette alternative est-elle pertinente ?

### [Tests 1.3.1 - 1.3.7] Pertinence par élément (`<img>`, `<area>`, `<input>`, `<object>`, `<embed>`, `<svg>`, `<canvas>`)
1. Pour chaque élément porteur d'information, vérifier que son alternative (`alt`, `title`, `aria-label`, `aria-labelledby`, ou contenu de l'élément) est courte, concise et décrit fidèlement l'information véhiculée par l'image.
2. Éviter les répétitions ("image de...", "logo de...") et les informations superflues.

### [Test 1.3.8] Restitution du contenu alternatif de `<canvas>`
Vérifier que le contenu textuel de repli placé entre les balises `<canvas>` et `</canvas>` est correctement restitué par les technologies d'assistance.

### [Test 1.3.9] Brièveté de l'alternative
L'alternative textuelle doit être courte et concise (généralement moins de 150 caractères). Si l'image requiert des explications détaillées, utiliser le critère 1.6.

---

## 4. CAPTCHAs et Images-Test (Critère 1.4)

> Pour chaque image utilisée comme CAPTCHA ou comme image-test, ayant une alternative textuelle, cette alternative permet-elle d’identifier la nature et la fonction de l’image ?

### [Tests 1.4.1 - 1.4.7] Identification de la fonction
Pour chaque type d'élément utilisé comme CAPTCHA ou image-test, vérifier que son alternative textuelle identifie clairement sa fonction (ex: `alt="Code de sécurité CAPTCHA à saisir"` ou `alt="Image de test visuel"`), plutôt que d'essayer de décrire l'image elle-même (ce qui annulerait la sécurité du test).

---

## 5. Solution d'Accès Alternatif pour les CAPTCHAs (Critère 1.5)

> Pour chaque image utilisée comme CAPTCHA, une solution d’accès alternatif au contenu ou à la fonction du CAPTCHA est-elle présente ?

### [Test 1.5.1 & 1.5.2] Forme alternative de CAPTCHA
Vérifier qu'il existe à proximité :
- Soit une autre forme de CAPTCHA non graphique (ex: un CAPTCHA audio pour les utilisateurs malvoyants).
- Soit une autre solution d'accès à la fonctionnalité sécurisée par le CAPTCHA (ex: une double authentification par e-mail ou SMS).

---

## 6. Descriptions Détaillées (Critère 1.6)

> Chaque image porteuse d’information a-t-elle, si nécessaire, une description détaillée ?

### [Tests 1.6.1 - 1.6.10] Présence et liaison de la description détaillée
Pour toute image complexe (ex: diagrammes, graphiques de données) nécessitant des explications longues :
- Vérifier la présence d'un attribut `longdesc` pointant vers l'URL d'une page de description détaillée.
- Ou vérifier la présence d'une alternative textuelle faisant explicitement référence à une description détaillée adjacente.
- Ou vérifier qu'un lien ou bouton d'accès direct à la description détaillée est présent immédiatement à côté de l'image.
- Ou pour les SVGs et Canvas, utiliser l'attribut WAI-ARIA `aria-describedby` pointant vers l'id du conteneur de la description détaillée.
- Vérifier que la description détaillée est correctement restituée par les technologies d'assistance.
