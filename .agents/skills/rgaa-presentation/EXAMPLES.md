# RGAA 4.1.2 Exemples - Présentation des informations (Thématique 10)

Ce document présente des exemples de code conformes et non conformes pour la présentation des informations, le focus et le reflow.

---

## 1. Association Fond / Couleur de texte (Critère 10.5)

### ❌ Non conforme
```css
/* Déclaration d'une couleur de texte spécifique sans spécifier de couleur de fond de secours */
.alert-text {
  color: #d32f2f;
}
```
*Si l'utilisateur a configuré une couleur de fond sombre par défaut sur son navigateur, le texte rouge foncé risquerait de devenir totalement illisible.*

###  Conforme
```css
.alert-text {
  color: #d32f2f;
  background-color: #ffffff; /* Couleur de fond explicitée */
}
```

---

## 2. Visibilité des Liens dans le Texte (Critère 10.6)

### ❌ Non conforme
```html
<!-- Lien inséré dans un paragraphe, différencié uniquement par une couleur bleu clair sans soulignement -->
<p>
  Pour plus de détails, lisez notre <a href="/docs" style="color: #007bff; text-decoration: none;">guide d'utilisation</a>.
</p>
```

###  Conforme
```html
<!-- Lien souligné de manière constante, ou avec un ratio de contraste >= 3:1 + soulignement au survol/focus -->
<p>
  Pour plus de détails, lisez notre <a href="/docs" class="compliant-link">guide d'utilisation</a>.
</p>

<style>
.compliant-link {
  color: #0056b3;
  text-decoration: underline; /* Souligné par défaut */
}
.compliant-link:hover,
.compliant-link:focus {
  color: #003366;
  outline: 2px solid #003366; /* Indicateur de focus clair */
}
</style>
```

---

## 3. Prise de focus visible (Critère 10.7)

### ❌ Non conforme
```css
/* Suppression pure et simple du contour de focus sans alternative */
*:focus {
  outline: none;
}
```

###  Conforme
```css
*:focus-visible {
  outline: 3px solid #3b82f6; /* Contour bleu contrasté et net */
  outline-offset: 2px;
}
```

---

## 4. Contenus Additionnels au Survol ou Focus / Tooltips (Critère 10.13)

###  Conforme (Composant d'infobulle accessible)
```vue
<template>
  <div class="tooltip-container" @mouseleave="hideTooltip" @mouseenter="showTooltip">
    <button 
      type="button" 
      aria-describedby="tooltip-desc" 
      @focus="showTooltip"
      @blur="hideTooltip"
      @keydown.escape="handleEscape"
    >
      Aide
    </button>
    <div 
      v-if="isVisible" 
      id="tooltip-desc" 
      class="tooltip-box" 
      role="tooltip"
    >
      Informations additionnelles sur l'action.
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const isVisible = ref(false);

function showTooltip() {
  isVisible.value = true;
}
function hideTooltip() {
  isVisible.value = false;
}
function handleEscape(event) {
  if (isVisible.value) {
    isVisible.value = false;
    event.stopPropagation();
  }
}
</script>
```
*Cette implémentation permet :*
1. *De masquer le contenu en pressant `Échap` sans perdre le focus (Test 10.13.1).*
2. *De survoler l'infobulle elle-même sans qu'elle disparaisse (Test 10.13.2).*
3. *De l'afficher de manière identique au survol et au focus clavier (Test 10.14).*
