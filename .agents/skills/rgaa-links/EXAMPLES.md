# Modèles et Exemples de Code - Liens (Thématique 6)

Ce document fournit des exemples de code concret (HTML et Vue) illustrant des implémentations non-conformes et conformes aux critères de la thématique Liens du RGAA 4.1.2.

---

## 1. Intitulés Explicites et Contexte (Critère 6.1)

### ❌ Non-Conforme
Des liens génériques comme "Cliquez ici" ou "En savoir plus" sont extrêmement ambigus hors de leur contexte visuel pour les utilisateurs de lecteurs d'écran.
```html
<p>Pour consulter les fonctionnalités de notre produit, <a href="/features">cliquez ici</a>.</p>
<!-- OU -->
<div class="card">
  <h3>Campagne Smart Rotations</h3>
  <a href="/campaigns/1">En savoir plus</a>
</div>
```

###  Conforme
Fournir un intitulé descriptif directement ou enrichir le lien avec une étiquette accessible.
```html
<!-- Option A: Intitulé explicite directement -->
<p>Consulter les <a href="/features">fonctionnalités de la plateforme de messagerie</a>.</p>

<!-- Option B: Utilisation d'un attribut aria-label complétant l'intitulé visible (Label in Name) -->
<div class="card">
  <h3>Campagne Smart Rotations</h3>
  <a href="/campaigns/1" aria-label="En savoir plus sur la campagne Smart Rotations">En savoir plus</a>
</div>
```

---

## 2. Correspondance du Nom Accessible (Label in Name) (Test 6.1.5)

### ❌ Non-Conforme
L'attribut `aria-label` écrase complètement le texte visible du bouton/lien sans l'inclure. Cela empêche les utilisateurs de commande vocale de cibler le lien en prononçant son étiquette visible.
```html
<!-- L'intitulé visible "Acheter" n'apparaît pas dans le label accessible -->
<a href="/buy" aria-label="Finaliser la commande du forfait premium">Acheter</a>
```

###  Conforme
Le label accessible doit commencer par ou contenir exactement l'intitulé visible "Acheter".
```html
<!-- Conforme : Le label commence par l'intitulé visible exact -->
<a href="/buy" aria-label="Acheter le forfait premium">Acheter</a>
```

---

## 3. Liens Images (Icon Links) (Critère 6.2)

### ❌ Non-Conforme
Le lien contient uniquement un SVG décoratif sans aucune alternative textuelle. Il est vu comme vide par les synthétiseurs de parole.
```html
<a href="/settings">
  <svg class="h-5 w-5"><path d="..." /></svg>
</a>
```

###  Conforme
Ajouter un attribut `aria-label` explicite sur le lien parent.
```html
<a href="/settings" aria-label="Accéder aux paramètres du compte">
  <svg aria-hidden="true" focusable="false" class="h-5 w-5"><path d="..." /></svg>
</a>
```
