---
name: rgaa-multimedia
description: Effectue des audits d'accessibilité numérique sur les éléments multimédias temporels et non temporels (audio, vidéo, lecteurs média) selon le RGAA 4.1.2.
---

# RGAA 4.1.2 - Thématique Multimédia (Critères 4.1 à 4.13)

Ce skill permet d'auditer et de corriger l'accessibilité des contenus multimédias temporels (audio, vidéo) et non temporels dans les templates Vue et fichiers HTML selon les normes du RGAA 4.1.2.

## Quick Start
- **Sous-titres** : Ajouter un élément `<track kind="captions">` pour les dialogues et bruits importants.
- **Audio et Vidéo** : Fournir une transcription textuelle structurée adjacente ou liée.
- **Contrôles** : Le lecteur média doit être navigable au clavier (lecture, pause, réglage son).

## Workflow principal
1. **Identifier les éléments multimédias** : Scanner `<video>`, `<audio>`, `<object>`, `<embed>` et `<bgsound>`.
2. **Vérifier les alternatives d'accès** :
   - Pour les médias seulement audio -> [Critère 4.1.1 (Transcription)](REFERENCE.md#41-chaque-media-temporel-pre-enregistre-a-t-il-si-necessaire-une-transcription-textuelle-ou-une-audiodescription).
   - Pour les médias seulement vidéo -> [Critère 4.1.2 (Description/Transcription)](REFERENCE.md#41-chaque-media-temporel-pre-enregistre-a-t-il-si-necessaire-une-transcription-textuelle-ou-une-audiodescription).
   - Pour les vidéos synchronisées -> Vérifier les sous-titres [Critère 4.3](REFERENCE.md#43-chaque-media-temporel-synchronise-pre-enregistre-a-t-il-des-sous-titres-synchronises) et l'audiodescription [Critère 4.5](REFERENCE.md#45--46-audiodescription-synchronisee-criteres-45--46).
3. **Vérifier le contrôle utilisateur** :
   - Son déclenché automatiquement stoppable ou réglable -> [Critère 4.10](REFERENCE.md#410-controle-du-son-automatique-critere-410).
   - Lecteur opérationnel au clavier et à la souris -> [Critère 4.11 & 4.12](REFERENCE.md#411--412-controle-de-la-consultation-par-le-clavier-et-le-pointeur-criteres-411--412).
4. **Consulter les exemples** : Voir [EXAMPLES.md](EXAMPLES.md) pour les modèles de code.

## Fichiers de Référence
- [Consulter les critères et tests complets (REFERENCE.md)](REFERENCE.md)
- [Consulter les exemples conformes et non-conformes (EXAMPLES.md)](EXAMPLES.md)
