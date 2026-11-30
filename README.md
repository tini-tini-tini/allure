# Allure : coach de mouvement dans le navigateur

Comptage de répétitions et correction de la forme en temps réel avec **MediaPipe Pose Landmarker** (Google AI Edge). Un seul fichier `index.html`, sans serveur ni build. Tout le calcul se fait dans le navigateur et aucune image ne quitte l'appareil.

## Mise en ligne (5 min, gratuit, permanent)

La caméra exige une page en **HTTPS**.

**Option A : GitHub Pages**
1. Crée un dépôt public `allure` sur github.com.
2. *Add file → Upload files* : dépose `index.html` (et ce README), puis *Commit*.
3. *Settings → Pages → Source : Deploy from a branch → main / (root) → Save*.
4. Après environ 1 minute, l'app est disponible sur `https://<ton-pseudo>.github.io/allure/`.

**Option B : Netlify Drop** (encore plus rapide)
Glisse le dossier sur https://app.netlify.com/drop pour obtenir une URL HTTPS immédiatement.

**En local** : `python3 -m http.server 8000` dans le dossier, puis ouvre http://localhost:8000 (localhost est autorisé pour la caméra).

## Exercices

| Exercice | Placement | Mesure | Contrôles de forme |
|---|---|---|---|
| Squat | face ou profil | angle hanche-genou-cheville | buste trop penché, genoux qui rentrent |
| Pompes | profil, caméra au sol | angle du coude | hanches basses ou hautes |
| Fentes | profil / 3/4 | genou le plus fléchi | buste penché |
| Curl biceps | face / profil | angle du coude | coude décollé, élan du buste |
| Développé épaules | face | angle du coude, poignets au-dessus des épaules | dos cambré, asymétrie |
| Jumping jacks | face | ouverture des bras | jambes non écartées |
| Pont fessier | profil, allongé | angle épaule-hanche-genou | pause en haut |
| Gainage | profil | chrono et alignement | hanches basses ou hautes |
| **Imiter** | libre | similarité sur 8 angles | articulations hors tolérance en rouge |

Pour chaque répétition : amplitude complète ou **partielle** (dans ce cas elle n'est pas comptée et une consigne s'affiche), tempo minimum et pause au sommet si l'exercice l'exige.

## Fonctionnalités
- Squelette en surimpression, articulations fautives en rouge, angle affiché en direct, jauge d'amplitude.
- Coaching vocal en français (comptage et corrections), bips, flash vert/orange à chaque rep.
- Séries, répétitions et repos automatiques avec compte à rebours.
- **Défi 60 s** avec classement local : pratique pour la démo avec les collègues.
- Mode **Imiter** : capture une ou plusieurs poses, puis reproduis la séquence avec un « fantôme » de la pose cible superposé à ton corps.
- Historique local (export CSV), 3 modèles (lite / full / heavy), GPU avec repli CPU, écran maintenu allumé, analyse d'une vidéo importée.
- Raccourcis : Espace, R, M, V, F, C.

## Pourquoi Pose Landmarker et pas Gesture Recognizer
Gesture Recognizer ne suit que la main (21 points, gestes prédéfinis). Pose Landmarker suit 33 points du corps entier en 3D, en coordonnées métriques. Les angles sont calculés en 3D, ce qui limite l'effet de l'angle de la caméra.

## Ajouter un exercice
Les exercices sont déclaratifs (objet `EX`) :
```js
monExo:{name:'…', joints:{l:[…],r:[…]}, rest:160, peak:100, minDur:1,
  metric:c => c.bi(s => c.A(s.h, s.k, s.a)),
  checks:[{id:'x', msg:'…', from:.5, hl:[25,26], bad:c => …}]}
```

## Vers le Tai-chi (pistes)
1. **Enregistrer une forme de référence complète** (une série d'angles dans le temps) au lieu de poses isolées.
2. **Alignement temporel DTW** (Dynamic Time Warping) pour comparer la pratique de l'élève à celle du maître, quel que soit le rythme.
3. Mesurer ce qui compte en Tai-chi : fluidité (dérivée de la vitesse), répartition du poids (projection du bassin entre les pieds), enracinement, synchronisation bras-jambes.
4. Utiliser le modèle `heavy` et ajouter éventuellement Hand Landmarker pour la position des mains.
