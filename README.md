# SILT & RUST

Jeu de **speedrun FPS / parkour** en vue bodycam, jouable dans le navigateur.

**Jouer :** https://petipotam17.github.io/silt-and-rust/

## Concept

Vous êtes l'opérateur d'une caméra-piéton lors d'une intervention dans une station de
pompage abandonnée. Le chrono démarre au premier clic. Traversez le complexe, coupez les
quatre checkpoints, atteignez l'extraction — chaque dixième compte.

## Contrôles

| Touche | Action |
| --- | --- |
| `ZQSD` / `WASD` | se déplacer |
| `Espace` | sauter (maintenir pour sauter plus haut) |
| `Ctrl` / `Shift` | glissade au sol, accélération en l'air |
| Souris | viser (clic pour verrouiller le pointeur) |
| `R` | revenir au dernier checkpoint / rejouer |
| `M` | son |
| `Echap` | pause |

## Fonctionnalités

- Rendu **bodycam** : aberration chromatique, distorsion de lentille, bloom/HDR, grain,
  traînées de capteur, saleté et gouttes sur l'objectif, regrading colorimétrique.
- Physique de parkour : saut à hauteur variable, coyote time, saut mural, glissade,
  accélération aérienne, montée de marches.
- Chrono, checkpoints, splits et comparaison au meilleur temps, rangs S/A/B/C/D.
- **Fantôme** : votre meilleure course est rejouée en silhouette translucide, avec
  l'écart live affiché en mètres.
- Audio procédural (pas de fichiers) : pas, glissades, atterrissages, ambiance.

## Technique

- Three.js r169 (chargé via CDN), modules ES, aucun build nécessaire côté visiteur.
- Le code est livré compressé (gzip + base64) en quatre morceaux `parts/p0..p3`,
  décompressés dans le navigateur via `DecompressionStream`.
- Meilleur temps et fantôme stockés en `localStorage`.

## Structure

```
index.html      page de chargement (décompresse et lance le jeu)
parts/p0..p3    bundle du jeu (gzip + base64)
```
