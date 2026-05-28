# Modèles et Exemples de Code - Multimédia (Thématique 4)

Ce document fournit des exemples de code concret (HTML et Vue) illustrant des implémentations non-conformes et conformes aux critères de la thématique Multimédia du RGAA 4.1.2.

---

## 1. Sous-titres Synchronisés (`<track>`) (Critère 4.3 & 4.4)

### ❌ Non-Conforme
La vidéo synchronisée comporte du son et des dialogues mais ne propose aucun fichier de sous-titres, empêchant les personnes sourdes ou malentendantes de comprendre le contenu.
```html
<video controls>
  <source src="demo-intro.mp4" type="video/mp4" />
</video>
```

###  Conforme
Utiliser l'élément `<track>` avec les attributs `kind="captions"`, `srclang="fr"` et `default`.
```html
<video controls aria-label="Présentation de la plateforme Ramure">
  <source src="demo-intro.mp4" type="video/mp4" />
  <track 
    src="subtitles/demo-intro_fr.vtt" 
    kind="captions" 
    srclang="fr" 
    label="Français" 
    default 
  />
</video>
```

---

## 2. Transcription Textuelle Adjacente (Critère 4.1 & 4.2)

###  Conforme
Pour un enregistrement audio seul (ex: podcast), fournir un lien ou un bloc accordéon rétractable contenant la transcription textuelle intégrale.
```vue
<!-- En Vue -->
<template>
  <div class="podcast-player">
    <h3>Épisode 5 : Optimiser sa délivrabilité</h3>
    <audio controls>
      <source src="podcast-ep5.mp3" type="audio/mpeg" />
    </audio>

    <div class="transcript-section">
      <button 
        type="button" 
        :aria-expanded="showTranscript" 
        @click="showTranscript = !showTranscript"
      >
        {{ showTranscript ? 'Masquer la transcription' : 'Afficher la transcription textuelle' }}
      </button>

      <div class="transcript-content" v-if="showTranscript">
        <p><strong>Transcription intégrale :</strong></p>
        <p>Animateur : Bonjour à tous et bienvenue dans ce nouvel épisode...</p>
        <p>Invité : Bonjour, ravi d'être là. Aujourd'hui nous allons parler de la configuration SPF/DKIM...</p>
      </div>
    </div>
  </div>
</template>
```

---

## 3. Contrôle du son automatique (Critère 4.10)

### ❌ Non-Conforme
Un son d'ambiance se lance automatiquement au chargement de la page pendant plus de 3 secondes, sans aucun moyen pour l'utilisateur de le mettre en pause ou de couper le son.
```html
<audio autoplay src="background-music.mp3"></audio>
```

###  Conforme
Éviter l'autoplay ou, si essentiel, fournir un bouton de contrôle immédiat du son en haut de la page.
```html
<!-- Bouton d'arrêt immédiat pour le son automatique -->
<button type="button" @click="toggleMuteAudio" aria-label="Couper la musique de fond">
  Couper le son
</button>
```
