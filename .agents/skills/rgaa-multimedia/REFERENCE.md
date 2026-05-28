# RGAA 4.1.2 Reference - Thématique 4: Multimédia (Critères 4.1 - 4.13)

Ce document rassemble l'ensemble des critères, tests, et méthodologies exactes de la thématique **Multimédia** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 4.1 Chaque média temporel pré-enregistré a-t-il, si nécessaire, une transcription textuelle ou une audiodescription ?

### [Test 4.1.1] Média seulement audio
Vérifier la présence d’une transcription textuelle accessible :
- Soit au moyen d’un bouton ou d’un lien adjacent (une URL ou une ancre).
- Soit adjacente clairement identifiable.

### [Test 4.1.2] Média seulement vidéo
Vérifier la présence de l'une de ces conditions :
- Une version alternative "audio seulement" accessible via un lien/bouton adjacent ou adjacente clairement identifiable.
- Une transcription textuelle accessible via un lien/bouton adjacent ou adjacente.
- Une audiodescription synchronisée (ou version alternative audiodécrite).

### [Test 4.1.3] Média synchronisé (audio + vidéo)
Vérifier la présence de l'une de ces conditions :
- Une transcription textuelle accessible ou adjacente.
- Une audiodescription synchronisée (ou version alternative audiodécrite).

---

## 4.2 Pertinence de la transcription ou de l'audiodescription (Critère 4.2)

### [Tests 4.2.1 - 4.2.3]
Vérifier la pertinence et l'exactitude de la transcription textuelle, de l'audiodescription synchronisée ou de l'alternative audio-seulement fournie.

---

## 4.3 Chaque média temporel synchronisé pré-enregistré a-t-il des sous-titres synchronisés ?

### [Test 4.3.1] Présence des sous-titres
Vérifier la présence de sous-titres synchronisés (ou version alternative sous-titrée).

### [Test 4.3.2] Balise `<track>`
Si le média utilise l'élément HTML5 `<track>` pour les sous-titres, vérifier que la balise possède l'attribut `kind="captions"`.

---

## 4.4 Pertinence des sous-titres synchronisés (Critère 4.4)

### [Test 4.4.1]
Vérifier que les sous-titres sont parfaitement synchronisés et contiennent toutes les informations sonores et dialogues importants.

---

## 4.5 & 4.6 Audiodescription synchronisée (Critères 4.5 & 4.6)

### [Tests 4.5.1 - 4.5.2] Présence
Vérifier la présence d'une audiodescription synchronisée (ou d'une version alternative audiodécrite) pour les vidéos contenant des informations visuelles non oralisées.

### [Tests 4.6.1 - 4.6.2] Pertinence
Vérifier que l'audiodescription est pertinente (elle doit vocaliser toutes les informations visuelles importantes dans les blancs de la bande son principale, notamment les textes incrustés).

---

## 4.7 Identification des médias (Critère 4.7)

### [Test 4.7.1]
Vérifier qu'un passage de texte adjacent (titre ou paragraphe précédant/suivant immédiatement le média) permet d'identifier clairement son sujet ou sa nature.

---

## 4.8 & 4.9 Médias non temporels (Critères 4.8 & 4.9)

### [Test 4.8.1 - 4.8.2] Alternative accessible
Vérifier qu'un lien ou bouton adjacent, clairement identifiable, permet d'accéder à une alternative accessible (dans la page ou externe) reprenant toutes les fonctionnalités et données du média non temporel.

### [Test 4.9.1] Pertinence
Vérifier que l'alternative fournie est pertinente et permet d'accéder aux mêmes contenus.

---

## 4.10 Contrôle du son automatique (Critère 4.10)

### [Test 4.10.1]
Si une séquence sonore se déclenche automatiquement au chargement de la page :
- Soit sa durée est inférieure ou égale à 3 secondes.
- Soit l'utilisateur dispose d'un bouton pour arrêter la lecture.
- Soit l'utilisateur peut contrôler son volume indépendamment du volume général du système.

---

## 4.11 & 4.12 Contrôle de la consultation par le clavier et le pointeur (Critères 4.11 & 4.12)

### [Test 4.11.1] Fonctionnalités obligatoires de contrôle
Vérifier la présence des contrôles de base :
- Lecture, pause ou stop.
- Activation/désactivation du son.
- Affichage/masquage des sous-titres et de l'audiodescription (le cas échéant).

### [Tests 4.11.2 - 4.11.3 & 4.12.1 - 4.12.2] Opérabilité clavier et pointeur
Vérifier que chaque contrôle de lecture/consultation (temporel et non temporel) est entièrement accessible et activable via le clavier (touches standards type Tab, Entrée, Espace) et tout dispositif de pointage (souris, tactile).

---

## 4.13 Compatibilité technologies d'assistance (Critère 4.13)

### [Test 4.13.1] API d'accessibilité
Vérifier que le nom, le rôle, la valeur, les paramètres et les changements d'état du lecteur média sont transmis aux technologies d'assistance via une API d'accessibilité (ex: utilisation d'attributs WAI-ARIA adéquats).

### [Test 4.13.2] Liaison de l'alternative
L'alternative compatible avec les APIs d'accessibilité doit être adjacente, accessible via un lien/bouton adjacent ou remplaçable via un mécanisme de contrôle.
