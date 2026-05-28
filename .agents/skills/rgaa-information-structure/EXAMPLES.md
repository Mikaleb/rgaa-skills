# RGAA 4.1.2 Exemples - Structuration de l'information (Thématique 9)

Ce document présente des exemples de code conformes et non conformes pour la structuration sémantique de l'information.

---

## 1. Hiérarchie des Titres (Critère 9.1)

### ❌ Non conforme
```html
<!-- Saut de niveau direct de h1 à h4, et fausse structure de titre à l'aide d'un span en gras -->
<h1>Mon Profil</h1>
<span class="custom-title-style">Informations de contact</span>
<h4>Mes Préférences</h4>
```

###  Conforme
```html
<h1>Mon Profil</h1>
<h2>Informations de contact</h2>
<h3>Détails du numéro</h3>
<h2>Mes Préférences</h2>
```

---

## 2. Structure Sémantique et Landmarks (Critère 9.2)

### ❌ Non conforme
```html
<!-- Utilisation de divs sans aucune valeur sémantique pour délimiter les zones clés -->
<div class="top-header">
  <div class="menu">...</div>
</div>
<div class="content-wrapper">
  <h1>Accueil</h1>
</div>
<div class="footer-area">...</div>
```

###  Conforme
```html
<header>
  <nav aria-label="Menu principal">...</nav>
</header>
<main id="main-content">
  <h1>Accueil</h1>
</main>
<footer>...</footer>
```

---

## 3. Structuration des Listes (Critère 9.3)

### ❌ Non conforme
```html
<!-- Utilisation de retours à la ligne avec des puces manuelles pour simuler une liste -->
<div>
  • Option 1 <br>
  • Option 2 <br>
  • Option 3
</div>
```

###  Conforme
```html
<ul>
  <li>Option 1</li>
  <li>Option 2</li>
  <li>Option 3</li>
</ul>
```

---

## 4. Structuration des Citations (Critère 9.4)

### ❌ Non conforme
```html
<p>
  Jean a dit : "Le web doit être accessible à tous" et je suis entièrement d'accord.
</p>
```

###  Conforme
```html
<p>
  Jean a dit : <q>Le web doit être accessible à tous</q> et je suis entièrement d'accord.
</p>
```
