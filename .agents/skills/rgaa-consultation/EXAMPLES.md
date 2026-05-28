# RGAA 4.1.2 Exemples - Consultation (Thématique 13)

Ce document présente des exemples de code conformes et non conformes pour l'orientation, les mouvements, les délais de session et le contrôle des animations.

---

## 1. Prolongation d'expiration de session (Critère 13.1)

###  Conforme (Dialogue d'alerte et renouvellement de session)
```vue
<template>
  <div>
    <!-- Modale d'avertissement d'expiration imminente (déclenchée 60 secondes avant l'expiration) -->
    <div 
      v-if="showWarning" 
      class="session-modal" 
      role="alertdialog" 
      aria-modal="true"
      aria-labelledby="warning-title"
      aria-describedby="warning-desc"
    >
      <h2 id="warning-title">Votre session va expirer</h2>
      <p id="warning-desc">
        Par mesure de sécurité, vous allez être déconnecté dans {{ timeLeft }} secondes. 
        Souhaitez-vous prolonger votre session ?
      </p>
      
      <button type="button" @click="extendSession">Prolonger la session</button>
      <button type="button" @click="logoutNow">Se déconnecter</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const showWarning = ref(false);
const timeLeft = ref(60);
let warningTimer = null;
let countdownTimer = null;

function startSessionMonitor() {
  // Déclencher l'alerte après 19 minutes (pour une session de 20 minutes)
  warningTimer = setTimeout(() => {
    showWarning.value = true;
    startCountdown();
  }, 19 * 60 * 1000);
}

function startCountdown() {
  timeLeft.value = 60;
  countdownTimer = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--;
    } else {
      logoutNow();
    }
  }, 1000);
}

function extendSession() {
  showWarning.value = false;
  clearInterval(countdownTimer);
  clearTimeout(warningTimer);
  
  // Appeler l'API de rafraîchissement de session...
  
  startSessionMonitor(); // Relancer le moniteur
}

function logoutNow() {
  // Nettoyer et rediriger
}

onMounted(() => {
  startSessionMonitor();
});

onUnmounted(() => {
  clearTimeout(warningTimer);
  clearInterval(countdownTimer);
});
</script>
```
*Cette implémentation respecte parfaitement le test 13.1.4 en avertissant l'utilisateur au moins 20 secondes à l'avance et en lui permettant de prolonger ou réinitialiser la limite de temps.*

---

## 2. Contrôle d'un Carrousel / Contenu en Mouvement (Critère 13.8)

### ❌ Non conforme
```html
<!-- Carrousel automatique défilant indéfiniment sans possibilité d'arrêt -->
<div class="carousel-track auto-play">
  <div class="slide">Slide 1</div>
  <div class="slide">Slide 2</div>
</div>
```

###  Conforme
```vue
<template>
  <div class="carousel-container" aria-roledescription="carousel">
    <!-- Bouton de contrôle global conforme au critère 13.8 -->
    <button 
      type="button" 
      :aria-label="isPlaying ? 'Mettre en pause le carrousel' : 'Lancer le carrousel'" 
      @click="togglePlay"
    >
      {{ isPlaying ? 'Pause' : 'Lecture' }}
    </button>

    <div class="carousel-slides">
      <!-- Diapositives... -->
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const isPlaying = ref(true);

function togglePlay() {
  isPlaying.value = !isPlaying.value;
  if (isPlaying.value) {
    // Relancer l'animation automatique
  } else {
    // Figer immédiatement l'animation/défilement
  }
}
</script>
```

---

## 3. Gestes tactiles complexes et alternative (Critère 13.10)

### ❌ Non conforme
```html
<!-- Fonctionnalité de tri de liste accessible uniquement par glisser-déposer (Drag & Drop) tactile -->
<div class="draggable-list" @touchmove="handleDrag">...</div>
```

###  Conforme
```html
<!-- La liste supporte le Drag & Drop MAIS propose également des boutons simples de flèches (haut/bas) pour réordonner chaque ligne -->
<div class="list-item">
  <span>Tâche 1</span>
  <div class="action-buttons">
    <button type="button" aria-label="Déplacer vers le haut" @click="moveUp(1)">▲</button>
    <button type="button" aria-label="Déplacer vers le bas" @click="moveDown(1)">▼</button>
  </div>
</div>
```
*Le fait de proposer des flèches simples (gestes simples en un point unique) à côté du drag-and-drop valide pleinement le test 13.10.1.*
