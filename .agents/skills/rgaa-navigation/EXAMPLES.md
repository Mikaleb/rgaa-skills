# RGAA 4.1.2 Exemples - Navigation (Thématique 12)

Ce document présente des exemples de code conformes et non conformes pour assurer l'accessibilité de la navigation et des interactions au clavier.

---

## 1. Liens d'évitement / Accès rapide (Critère 12.7)

### ❌ Non conforme
```html
<!-- Pas de lien d'évitement en début de document. L'utilisateur clavier doit tabuler 50 fois sur le menu de navigation à chaque page avant de lire le contenu. -->
<body>
  <header>
    <nav>...</nav>
  </header>
  <main>...</main>
</body>
```

###  Conforme
```html
<body>
  <!-- Lien d'évitement masqué visuellement mais visible à la prise de focus clavier -->
  <div class="skip-links">
    <a href="#main-content" class="skip-link">Aller au contenu principal</a>
  </div>

  <header>
    <nav aria-label="Menu principal">...</nav>
  </header>

  <!-- Cible identifiée par l'ID et focusable pour les anciens navigateurs -->
  <main id="main-content" tabindex="-1">
    <h1>Titre du contenu principal</h1>
    ...
  </main>
</body>

<style>
.skip-link {
  position: absolute;
  top: -100px; /* Complètement masqué hors écran */
  left: 0;
  background: #3b82f6;
  color: white;
  padding: 10px 20px;
  z-index: 1000;
  text-decoration: none;
}
.skip-link:focus {
  top: 0; /* Apparaît en haut au focus clavier */
  outline: 3px solid #1e3a8a;
}
</style>
```

---

## 2. Ordre de Tabulation & Focus Trap (Critère 12.8 & 12.9)

### ❌ Non conforme (Modale sans focus trap ni restauration du focus)
```vue
<template>
  <button @click="isOpen = true">Ouvrir</button>
  <div v-if="isOpen" class="modal">
    <!-- Si l'utilisateur tabule ici, le focus s'échappe en arrière-plan sur la page principale -->
    <button @click="isOpen = false">Fermer</button>
  </div>
</template>
```

###  Conforme (Modale avec Focus Trap robuste)
```vue
<template>
  <div>
    <!-- Bouton déclencheur conservant la référence -->
    <button 
      ref="triggerBtn" 
      type="button" 
      @click="openModal"
    >
      Ouvrir les paramètres
    </button>

    <div 
      v-if="isOpen" 
      class="modal-backdrop" 
      role="dialog" 
      aria-modal="true"
      aria-labelledby="modal-title"
      @keydown.tab="handleTab"
      @keydown.escape="closeModal"
    >
      <div class="modal-content" ref="modalContainer">
        <h2 id="modal-title">Paramètres</h2>
        
        <input type="text" id="setting-1" placeholder="Nom complet">
        <button type="button" @click="save">Enregistrer</button>
        <button type="button" ref="closeBtn" @click="closeModal">Fermer</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue';

const isOpen = ref(false);
const triggerBtn = ref(null);
const modalContainer = ref(null);
const closeBtn = ref(null);

async function openModal() {
  isOpen.value = true;
  await nextTick();
  // Déplacer automatiquement le focus sur le premier élément de la modale
  const focusables = getFocusableElements();
  if (focusables.length > 0) {
    focusables[0].focus();
  }
}

function closeModal() {
  isOpen.value = false;
  // RESTAURER impérativement le focus sur le bouton déclencheur (Critère 12.8.2)
  nextTick(() => {
    triggerBtn.value?.focus();
  });
}

function getFocusableElements() {
  if (!modalContainer.value) return [];
  return Array.from(
    modalContainer.value.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    )
  );
}

function handleTab(event) {
  const focusables = getFocusableElements();
  if (focusables.length === 0) return;

  const first = focusables[0];
  const last = focusables[focusables.length - 1];

  // Gérer le bouclage du focus dans la modale (Focus Trap)
  if (event.shiftKey) {
    if (document.activeElement === first) {
      last.focus();
      event.preventDefault();
    }
  } else {
    if (document.activeElement === last) {
      first.focus();
      event.preventDefault();
    }
  }
}
</script>
```
*Cette implémentation garantit :*
1. *Le repositionnement initial du focus dans le nouveau contenu (Test 12.8.2).*
2. *Le piégeage du focus au clavier à l'intérieur de la modale active sans fuite (Test 12.8.1).*
3. *La restauration parfaite du focus sur le bouton de départ après fermeture.*
