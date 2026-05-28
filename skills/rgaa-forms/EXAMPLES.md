# RGAA 4.1.2 Exemples - Formulaires (Thématique 11)

Ce document présente des exemples de code conformes et non conformes pour la conception de formulaires accessibles.

---

## 1. Liaison Étiquette / Champ & Autocomplete (Critères 11.1, 11.2 & 11.13)

### ❌ Non conforme
```html
<!-- Pas de liaison sémantique label/input, pas d'autocomplete pour des données personnelles -->
<div class="field">
  <span>Votre Prénom :</span>
  <input type="text" id="prenom">
</div>
```

###  Conforme
```html
<div class="field">
  <label for="user-firstname">Votre Prénom :</label>
  <input 
    type="text" 
    id="user-firstname" 
    autocomplete="given-name"
  >
</div>
```

---

## 2. Regroupement et Positionnement (Critères 11.4 & 11.5)

### ❌ Non conforme (Cases à cocher sans regroupement, label à gauche au lieu de droite)
```html
<label for="newsletter">S'abonner à la newsletter</label>
<input type="checkbox" id="newsletter">
```

###  Conforme
```html
<fieldset>
  <legend>Options d'abonnement</legend>
  
  <div class="checkbox-group">
    <!-- Pour une case à cocher, le label est visuellement positionné à droite de l'input -->
    <input type="checkbox" id="newsletter-opt" name="newsletter">
    <label for="newsletter-opt">S'abonner à la newsletter d'actualités</label>
  </div>
</fieldset>
```

---

## 3. Contrôle de saisie, Erreurs & Aide (Critère 11.10)

### ❌ Non conforme (Pas d'indication d'obligation dans le label, message d'erreur non lié)
```html
<!-- L'astérisque seul n'est pas explicité en début de formulaire, pas d'attribut required ni d'invalidité lié -->
<label for="user-email">Email *</label>
<input type="text" id="user-email">
<span class="error">Veuillez entrer une adresse e-mail valide</span>
```

###  Conforme
```html
<p class="form-instructions">Tous les champs marqués d'un astérisque (*) sont obligatoires.</p>

<div class="field">
  <label for="user-email">
    Email <span aria-hidden="true">*</span>
    <span class="sr-only">(obligatoire)</span>
  </label>
  <input 
    type="email" 
    id="user-email" 
    required 
    aria-required="true"
    :aria-invalid="hasEmailError ? 'true' : 'false'"
    aria-describedby="email-error email-format-hint"
    autocomplete="email"
  >
  <span id="email-format-hint" class="hint">Format attendu : nom@exemple.com</span>
  <span 
    v-if="hasEmailError" 
    id="email-error" 
    class="error-message" 
    role="alert"
  >
    Erreur : L'adresse e-mail est invalide ou manquante.
  </span>
</div>
```

---

## 4. Prévention des erreurs sur données sensibles (Critère 11.12)

###  Conforme (Mécanisme de double confirmation pour suppression)
```vue
<template>
  <div class="delete-account-zone">
    <h2>Supprimer le compte</h2>
    <p>Cette action supprimera définitivement l'ensemble de vos données personnelles.</p>
    
    <form @submit.prevent="submitDeletion">
      <div class="checkbox-group">
        <input 
          type="checkbox" 
          id="confirm-delete" 
          v-model="isConfirmed" 
          required 
          aria-required="true"
        >
        <label for="confirm-delete">
          Je confirme vouloir supprimer définitivement mon compte et toutes mes données (obligatoire).
        </label>
      </div>
      
      <button 
        type="submit" 
        :disabled="!isConfirmed"
        class="btn btn-danger"
      >
        Valider la suppression définitive
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const isConfirmed = ref(false);

function submitDeletion() {
  if (isConfirmed.value) {
    // Exécution de l'action de suppression sensible...
  }
}
</script>
```
*L'utilisation de la double confirmation par case à cocher obligatoire valide précisément le test 11.12.2.*
