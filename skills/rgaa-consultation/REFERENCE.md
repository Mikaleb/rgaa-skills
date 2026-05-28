# RGAA 4.1.2 Reference - Thématique 13: Consultation (Critères 13.1 - 13.12)

Ce document rassemble l'ensemble des critères, tests, méthodologies et cas particuliers de la thématique **Consultation** du Référentiel Général d'Amélioration de l'Accessibilité (RGAA 4.1.2).

---

## 13.1 Contrôle des limites de temps (Critère 13.1)

### [Test 13.1.1] Rafraîchissements automatiques (balise `<meta>`, etc.)
Pour chaque procédé de rafraîchissement initié automatiquement (par `<meta http-equiv="refresh">`, `<object>`, `<embed>`, etc.) :
- L’utilisateur doit pouvoir arrêter ou relancer le rafraîchissement.
- Ou pouvoir multiplier le délai initial par dix au moins.
- Ou être averti d'une expiration imminente avec au moins 20 secondes pour prolonger la limite de temps.
- Ou le délai entre deux rafraîchissements doit être d'au moins 20 heures.

### [Test 13.1.2] Redirections `<meta>` immédiates
Toute redirection automatique via `<meta http-equiv="refresh" content="0;URL='...'"` doit s'exécuter **immédiatement (délai de 0 seconde)**.

### [Test 13.1.3] Redirections par script
Pour toute redirection par script (compteur) :
- Offrir à l'utilisateur un moyen de suspendre/relancer, multiplier le temps par dix ou prolonger le temps dans une alerte préalable d'au moins 20 secondes.

### [Test 13.1.4] Expiration de Session
Si la session a un délai d'expiration (ex. après déconnexion automatique) :
- Permettre à l'utilisateur de supprimer la limite de temps, de la prolonger, ou s'assurer que sa durée est d'au moins 20 heures.

#### Cas particuliers (Critère 13.1) :
- Les limites de temps essentielles ou indissociables de la fonctionnalité (ex. enchère en ligne en temps réel, billet de concert limité, etc.) sont non applicables.

---

## 13.2 Ouverture de nouvelles fenêtres sans action de l'utilisateur (Critère 13.2)

### [Test 13.2.1] pop-ups et pop-unders
Vérifier qu'aucune nouvelle fenêtre de navigateur (ou onglet) n'est ouverte au chargement de la page sans une action directe de l'utilisateur.

---

## 13.3 & 13.4 Documents bureautiques en téléchargement (Critères 13.3 & 13.4)

### [Test 13.3.1]
Pour chaque document bureautique proposé en téléchargement (.pdf, .doc, .docx, .odt, .epub, etc.) :
- S'assurer que le fichier est lui-même entièrement accessible (validé par PAC pour les PDF, ou l'assistant d'accessibilité MS Office pour Word).
- Ou fournir une version HTML équivalente entièrement accessible de ce document sur la même page.

### [Test 13.4.1] Équivalence de l'information
Vérifier que la version alternative offre exactement la même information et les mêmes fonctionnalités que le document bureautique d'origine.

---

## 13.5 & 13.6 Contenus cryptiques (Critères 13.5 & 13.6)

### [Test 13.5.1] Présence d'alternative
Chaque contenu cryptique (art ASCII, émoticônes complexes textuels, syntaxes inhabituelles) doit être pourvu :
- Soit d'un attribut `title` pertinent explicitant sa fonction.
- Soit d'une définition en toutes lettres placée dans le contexte adjacent immédiat.

### [Test 13.6.1] Pertinence de l'alternative
S'assurer du caractère pertinent et explicite de l'alternative textuelle fournie.

---

## 13.7 Changements brusques de luminosité et flashs (Critère 13.7)

### [Tests 13.7.1 à 13.7.3]
Toute animation, vidéo, script ou effet CSS provoquant des flashs ou alternances brusques de luminosité doit :
- Avoir une fréquence d'oscillation inférieure à **3 flashs par seconde**.
- Ou occuper une surface totale cumulée inférieure à **21 824 pixels CSS**.

---

## 13.8 Contrôle des contenus en mouvement ou clignotants (Critère 13.8)

### [Tests 13.8.1 & 13.8.2]
Chaque contenu en mouvement (ex. carrousel automatique, animations graphiques, clignotements CSS ou JS) déclenché automatiquement doit :
- S'arrêter automatiquement en moins de **5 secondes**.
- Ou disposer d'un mécanisme visible permettant à l'utilisateur de l'arrêter, de le mettre en pause ou de masquer le mouvement.
- Ou offrir un accès complet aux informations sous une forme statique sans animation.

---

## 13.9 Orientation d'écran (Critère 13.9)

### [Test 13.9.1] Portrait et Paysage
Vérifier que la page web reste exploitable et lisible, et que l'ensemble du contenu est préservé, quelle que soit l'orientation de l'écran (portrait ou paysage) choisie par l'utilisateur.

---

## 13.10 Simplification des gestes tactiles complexes (Critère 13.10)

### [Tests 13.10.1 & 13.10.2] gestes simples en un point unique
Toute fonctionnalité activable par des gestes tactiles multipoints (pincement, zoom) ou basés sur le tracé d'une trajectoire spécifique (balayage horizontal) doit également être réalisable via des gestes simples à point unique (ex. bouton cliquable standard).

---

## 13.11 Annulation du pointeur (Critère 13.11)

### [Test 13.11.1] Déclenchement au relâchement
Pour toute interaction déclenchée par un pointeur (souris, tactile, stylet) :
- L’action doit être exécutée au relâchement (`mouseup`, `touchend`, ou `click` natif), et non à la pression (`mousedown`, `touchstart`).
- Ou pouvoir être annulée/abandonnée si l'utilisateur déplace son pointeur en dehors de l'élément cible avant de relâcher le bouton.
- Ou un mécanisme d'annulation clair après exécution doit être proposé (ex. popup de confirmation).

---

## 13.12 Mouvements de l'appareil (Critère 13.12)

### [Tests 13.12.1 à 13.12.3]
Si une fonctionnalité utilise des capteurs de mouvements physiques de l'appareil (secouer l'appareil pour annuler, incliner pour faire défiler) :
- Fournir une commande classique équivalente via l'interface (bouton).
- Permettre à l'utilisateur de désactiver la détection de mouvement pour éviter tout déclenchement accidentel.
