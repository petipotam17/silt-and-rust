# SILT & RUST — bodycam speedrun

Prototype jouable de FPS / parkour « bodycam » avec chrono de speedrun, dans une station de pompage noyée. Rendu WebGL (Three.js r169, chargé depuis jsDelivr), aucun asset externe : textures, éclairage, post-traitement et audio sont générés en temps réel.

**Jouer :** ouvrir l'URL GitHub Pages du dépôt, cliquer sur *CLIQUEZ POUR JOUER*.

## Contrôles

| Touche | Action |
| --- | --- |
| ZQSD / WASD | se déplacer |
| Espace | sauter (maintenir = plus haut) |
| Maj | sprint |
| Ctrl / C | glissade |
| Souris | viser |
| R | checkpoint / relancer |
| M / Échap | son / pause |

## Contenu

- Contrôleur Quake-like : friction, air control (strafe-jump), glissade, coyote time 120 ms, saut à hauteur variable.
- Post-traitement bodycam en une passe : fisheye, aberration chromatique, grain, flou temporel, tremblement portable, poussière et gouttes sur l'objectif, ACES.
- Niveau de 8 sections, 4 checkpoints, 62 volumes de collision, 17 sources lumineuses.
- Chrono à la milliseconde, splits par checkpoint, rangs S/A/B/C/D, record local.

## Structure

`index.html` charge `game.part*` (bundle compressé gzip + base64), le décompresse dans le navigateur et l'exécute. Le jeu complet est aussi fourni en sources lisibles dans les fichiers du projet d'origine.
