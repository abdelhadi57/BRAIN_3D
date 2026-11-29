# TODO — فكر 3D

## Hub 3D et identité du jeu
- [x] Remplacer l’univers hérité par une scène 3D d’atrium de quiz avec cristal central, podiums de catégories, ambiance néon céleste et caméra lisible.
- [x] Remplacer l’écran de chargement hérité par un chargement propre à فكر 3D avec titre arabe, progression et favicon du jeu.
- [x] Ajouter le favicon spécifique et les métadonnées de partage cohérentes avec le jeu.

## Boucle de quiz hors ligne
- [x] Proposer les catégories ألغاز وذكاء, رياضيات, ثقافة عامة et ثقافة إسلامية dans la scène et dans l’interface.
- [x] Faire choisir une catégorie avant la partie, puis afficher 8 questions arabes à choix multiples avec un chronomètre pour chaque question.
- [x] Calculer les points, la série de bonnes réponses et la progression ; fournir un feedback immédiat après chaque réponse.
- [x] Terminer par un écran de résultat avec score total, bonnes réponses, meilleure série et bouton rejouer/retour.
- [x] Conserver les meilleurs résultats localement, sans connexion, compte ni classement en ligne.

## Interface et accessibilité
- [x] Rendre l’interface RTL en arabe, responsive mobile, utilisable au tactile et au clavier.
- [x] Afficher à l’entrée un choix entre العربية et Français, puis appliquer la langue choisie à l’interface avec RTL en arabe et LTR en français.
- [x] Permettre de changer la langue à tout moment depuis les paramètres sans quitter l’écran des paramètres.
- [x] Adapter les chiffres, le compteur, le chronomètre, le score et les touches de réponse à la langue choisie : chiffres arabes en arabe et chiffres occidentaux en français.
- [x] Jouer un effet sonore de réussite après une bonne réponse et un effet sonore d’erreur après une mauvaise réponse ou une expiration du temps, avec respect du volume et du mode muet.
- [x] Préserver les réglages de qualité, audio, réduction de mouvement et pause sans afficher de langue héritée inutile.
- [x] Maintenir un rendu Three.js performant, sans erreurs console et avec une route `/manus-routes.json` valide.
