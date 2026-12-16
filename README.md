# Le bureau d'Anita — CV interactif en 3D

**[Voir le site en ligne](https://niniblbl.github.io/interractive_cv/)**

![Aperçu du bureau 3D](docs/apercu.png)

Mon CV présenté comme un petit bureau en 3D, vu depuis la chaise. On clique sur les objets pour découvrir mon parcours :

| Objet | Ce qu'il montre |
|---|---|
| L'écran | Un zoom de caméra vers un mini bureau d'ordinateur avec mes compétences informatiques |
| La photo au mur | Qui je suis et le stage que je recherche |
| Le tableau en liège | Mes expériences |
| Les livres | Ma formation |
| Le globe | Mes langues |
| Les diplômes encadrés | Mes certifications |
| Le carnet | Mes projets |
| La tasse | Mes qualités |
| L'enveloppe | Me contacter |

Et quelques surprises : la lampe s'allume, la tour de PC démarre avec ses ventilateurs RGB, et le chat ronronne.

## Technique

- **Three.js** (WebGL) : scène construite entièrement en code, sans modèle 3D importé. Les objets sont des formes simples (boîtes arrondies, cylindres, sphères) et les détails (photo, post-it, écran, bois) sont dessinés dans des textures Canvas.
- Éclairage réaliste : lumière du jour par la fenêtre, ombres douces, lampe de bureau, rendu ACES.
- **Raycasting** pour savoir quel objet est survolé ou cliqué, animation de caméra pour le zoom sur l'écran.
- **Mode sombre** automatique : la pièce passe en version nuit (lune, phare allumé, lampe allumée).
- Un seul fichier `index.html`, sans étape de build, hébergé gratuitement sur GitHub Pages.

## Lancer en local

Ouvre simplement `index.html` dans un navigateur récent (une connexion internet est nécessaire pour charger Three.js et les polices) ou bien clique sur le lien: **[Voir le site en ligne](https://niniblbl.github.io/interractive_cv/)**
