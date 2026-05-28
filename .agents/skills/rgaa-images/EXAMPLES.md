# Modèles et Exemples de Code - Images (Thématique 1)

Ce document fournit des exemples de code concret (HTML et Vue) illustrant des implémentations non-conformes et conformes aux critères du RGAA 4.1.2.

---

## 1. Images Informatives Standard (Critère 1.1 & 1.3)

### ❌ Non-Conforme
L'image transmet une information clé mais manque d'attribut `alt`, ou utilise un nom de fichier générique.
```html
<img src="/assets/icons/check-green.png" />
<!-- OU -->
<img src="/assets/icons/check-green.png" alt="check-green.png" />
```

###  Conforme
```html
<img src="/assets/icons/check-green.png" alt="Succès : l'action a été validée." />
```

---

## 2. Images Vectorielles Informatives (`<svg>`) (Critère 1.1.5)

### ❌ Non-Conforme
L'icône SVG transmet un avertissement d'erreur mais n'a pas de `role` ni d'alternative accessible. Les lecteurs d'écran l'ignoreront ou liront les données vectorielles.
```html
<svg class="w-6 h-6 text-red-500" viewBox="0 0 24 24">
  <path d="M12 2C6.48 2 2 6.48 ..."/>
</svg>
```

###  Conforme
Ajouter `role="img"` et une alternative textuelle via `aria-label` ou un élément `<title>` avec `aria-labelledby`.
```html
<!-- Option A: Utilisation de aria-label -->
<svg role="img" aria-label="Erreur : Connexion perdue" class="w-6 h-6 text-red-500" viewBox="0 0 24 24">
  <path d="M12 2C6.48 2 2 6.48 ..."/>
</svg>

<!-- Option B: Utilisation d'un élément title enfant -->
<svg role="img" aria-labelledby="error-title" class="w-6 h-6 text-red-500" viewBox="0 0 24 24">
  <title id="error-title">Erreur : Connexion perdue</title>
  <path d="M12 2C6.48 2 2 6.48 ..."/>
</svg>
```

---

## 3. Images de Décoration (Critère 1.2)

### ❌ Non-Conforme
L'image est purement esthétique. Sans attribut `alt`, le synthétiseur vocal lira son chemin d'accès `/images/decorations/blobs.svg`.
```html
<img src="/images/decorations/blobs.svg" class="absolute top-0" />
```

###  Conforme
Ajouter un attribut `alt` vide (`alt=""`) ou un attribut `aria-hidden="true"`.
```html
<img src="/images/decorations/blobs.svg" alt="" class="absolute top-0" />
<!-- OU -->
<img src="/images/decorations/blobs.svg" aria-hidden="true" class="absolute top-0" />
```

---

## 4. Graphiques Complexes et Descriptions Détaillées (Critère 1.6)

### ❌ Non-Conforme
L'alternative textuelle est trop longue (plus de 150 caractères) ou le graphique complexe n'a aucun texte alternatif permettant de comprendre les données.
```html
<img src="/charts/reply-rates.png" alt="Graphique montrant l'évolution des taux de réponse par semaine. En semaine 1 nous avions 12%, en semaine 2 nous avions 15%, en semaine 3 nous avions..." />
```

###  Conforme
Fournir une alternative courte résumant le graphique, accompagnée d'une description détaillée adjacente sous forme de tableau ou de liste structurée.
```html
<figure>
  <img 
    src="/charts/reply-rates.png" 
    alt="Taux de réponse moyen aux campagnes de prospection au cours du premier trimestre (hausse globale de 15%). Détails dans le tableau ci-dessous." 
  />
  <figcaption class="sr-only">Tableau détaillé des taux de réponse</figcaption>
  <table class="metrics-table">
    <thead>
      <tr>
        <th scope="col">Semaine</th>
        <th scope="col">Taux de réponse</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Semaine 1</th>
        <td>12%</td>
      </tr>
      <tr>
        <th scope="row">Semaine 2</th>
        <td>15%</td>
      </tr>
    </tbody>
  </table>
</figure>
```
