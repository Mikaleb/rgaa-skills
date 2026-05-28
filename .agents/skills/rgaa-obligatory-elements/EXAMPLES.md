# RGAA 4.1.2 Exemples - Éléments obligatoires (Thématique 8)

Ce document présente des exemples de code conformes et non conformes pour l'intégration des éléments obligatoires.

---

## 1. Structure de Base & Langue par Défaut (Critères 8.1, 8.3 & 8.4)

### ❌ Non conforme
```html
<!-- DOCTYPE absent ou mal placé, pas d'indication de langue -->
<html>
<head>
  <title>Ma Page</title>
</head>
...
```

###  Conforme
```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <title>Tableau de bord - Plateforme Ramure</title>
</head>
<body>
...
```

---

## 2. Changements de langue (Critères 8.7 & 8.8)

### ❌ Non conforme
```html
<p>
  Bienvenue sur notre site, veuillez cliquer sur le lien de notre 
  newsletter pour vous inscrire à notre webinar du mois prochain.
</p>
```
*Note : "webinar" n'est pas dans le dictionnaire officiel français et sa restitution par synthèse vocale francophone sans attribut lang induira un contresens phonétique.*

###  Conforme
```html
<p>
  Bienvenue sur notre site, veuillez cliquer sur le lien de notre 
  newsletter pour vous inscrire à notre <span lang="en">webinar</span> du mois prochain.
</p>
```

---

## 3. Titre de page dynamique (Critère 8.5 & 8.6)

### ❌ Non conforme (SPA Vue sans gestion dynamique)
```javascript
// router.js
// Toutes les routes affichent le même titre statique défini dans index.html : <title>Application Ramure</title>
```

###  Conforme (SPA Vue avec mise à jour du titre)
```typescript
// router.ts
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/login',
      component: () => import('./views/Login.vue'),
      meta: { title: 'Connexion - Ramure' }
    },
    {
      path: '/dashboard',
      component: () => import('./views/Dashboard.vue'),
      meta: { title: 'Tableau de bord - Ramure' }
    }
  ]
});

router.afterEach((to) => {
  const defaultTitle = 'Ramure';
  document.title = (to.meta.title as string) || defaultTitle;
});
```

---

## 4. Usage des balises sémantiques (Critère 8.9)

### ❌ Non conforme (Détournement sémantique)
```html
<!-- Utilisation d'un titre h2 pour mettre en gras une phrase, ou blockquote pour un retrait graphique -->
<blockquote class="custom-margin">
  <h2>Avertissement : Cette action est irréversible.</h2>
</blockquote>
```

###  Conforme
```html
<div class="alert-box" role="alert">
  <p class="alert-title font-bold">Avertissement : Cette action est irréversible.</p>
</div>
```
