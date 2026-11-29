# فكر 3D — plan de conception

## Périmètre
Construire un jeu de quiz 3D hors ligne, en arabe et RTL, jouable sur mobile et desktop. Le cœur de jeu propose un hub 3D, quatre catégories visibles, 8 questions à choix multiples, un chronomètre par question, un score, une série de bonnes réponses, une progression et un résultat final. Les données restent locales au navigateur ; aucune connexion, aucun compte et aucun classement en ligne.

## Approche d’implémentation
- Conserver le starter Three.js/Vite, le renderer, le canvas, la boucle fixe et l’audio synthétique.
- Remplacer le gameplay Sky Cores par une boucle de quiz : `title` → sélection de catégorie → question → feedback → question suivante → résultats.
- Maintenir une scène 3D légère et lisible : atrium circulaire, podiums de catégories, anneaux lumineux, particules et cristal de quiz généré, avec caméra orbitale douce.
- Garder l’interface en HTML/CSS au-dessus du canvas pour des boutons accessibles, tactiles et navigables au clavier.
- Utiliser une sauvegarde locale minimale pour la catégorie récente, le meilleur score et les réglages audio/qualité existants.
- Servir les routes via `public/manus-routes.json` et préparer le partage avec un favicon spécifique au jeu.

## Structure principale
- `src/main.ts` : bootstrap renderer, assets, GameLoop et Ui.
- `src/game/game.ts` : états de jeu, banque de questions, score, timer et transitions.
- `src/game/world.ts` : atrium 3D, podiums, cristal, animation de caméra et feedback visuel.
- `src/ui/ui.ts` : écrans RTL, catégories, cartes question, feedback et résultats.
- `src/styles/main.css` : direction visuelle et responsive mobile.
- `src/i18n/ar.json` : textes de l’interface arabe.
- `assets/models/quiz-crystal.glb` : asset 3D généré autorisé par le Blueprint Fast.

## Design

### Directions envisagées
- **Néon céleste** — 0,07 : espace sombre, halos cyan/or, panneaux en verre et silhouettes de constellations.
- **Manuscrit solaire** — 0,06 : sable, encre indigo, or et ornements géométriques inspirés d’un carnet de connaissances.
- **Arcade corail** — 0,05 : couleurs vives, volumes doux, panneaux inclinés et énergie de jeu mobile.

### Direction choisie : Néon céleste
- **Mouvement design** : musée interactif de science-fiction, entre planétarium et salle de défis.
- **Principes** : lisibilité avant spectacle ; une catégorie = une couleur ; profondeur calme ; feedback immédiat et généreux.
- **Philosophie couleur** : fond bleu nuit pour faire ressortir les connaissances comme des constellations ; cyan pour l’action et la progression ; or pour la récompense ; corail pour le risque et le temps.
- **Paradigme de layout** : composition en diagonale, avec le cristal au centre de la scène et les panneaux de quiz ancrés sur les bords plutôt qu’une grille centrée.
- **Éléments signature** : grand cristal-question flottant, anneaux orbitaux, cartes de catégories avec ligne d’accent lumineuse.
- **Interaction** : chaque tap donne une réponse visuelle ; les bons choix alimentent l’anneau de combo, les mauvaises réponses fissurent brièvement l’écran.
- **Animation** : orbites lentes en attract, apparition en cascade des cartes, micro-bounce sur les boutons et pulse doux du temps restant.
- **Typographie** : police ManusCC0 existante en fallback système arabe ; titres lourds, corps aérés, chiffres tabulaires.
- **Essence de marque** : un quiz arabe qui transforme chaque question en petite expédition cosmique. Adjectifs : curieux, vif, rassurant.
- **Voix** : directe, encourageante, jamais infantilisante. Exemples : « هل أنت مستعد للتحدي؟ » et « إجابة رائعة — حافظ على السلسلة! ».
- **Wordmark / logo** : le mot « فكر » accompagné d’un cristal à point d’interrogation et d’un anneau orbital, plutôt qu’un simple titre typographique.
- **Couleur propriétaire** : `#63E6FF`, cyan électrique utilisé comme fil conducteur de la marque.

## Contraintes
- Contenu de jeu en arabe uniquement, interface RTL, sans sélecteur de langue hérité.
- Fonctionnement hors ligne et sans fonctionnalités serveur.
- Design mobile-first, boutons de réponse suffisamment grands pour le tactile.
- Asset généré en mode Fast P1, texture rapide, sans PBR, intégré sans dépendance externe.
