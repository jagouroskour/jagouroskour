# Portfolio — Kenny FELICIEN

Site statique (HTML, CSS, JavaScript, sans framework).

```
portfolio/
├── index.html          le site complet
└── docs/               CV, rapports de stage, fiches projets, grille E5 (PDF)
```

## Mettre en ligne sur GitHub Pages (gratuit)

1. Crée un dépôt public sur GitHub, par exemple `portfolio`.
2. Dépose le contenu de ce dossier (`index.html` et le dossier `docs/`) à la racine du dépôt.
3. Dans le dépôt : **Settings → Pages → Source : Deploy from a branch → main / (root)**.
4. Après une minute, le site est en ligne à l'adresse `https://jagouroskour.github.io/`.

Pense ensuite à remplacer l'ancienne adresse Webnode dans ta grille E5 (champ « Adresse URL du portfolio »).

## Modifier le contenu

Tout le contenu vient des tableaux au début du `<script>` dans `index.html` :
`parcours`, `skills`, `xp` (expériences), `pj` (projets), `veille`, `e5` (grille de compétences).
Dans la grille, chaque réalisation a un code de 6 chiffres, un par bloc de compétences, dans l'ordre :
patrimoine, incidents, présence en ligne, mode projet, mise à disposition d'un service, développement pro (`1` = coché).

## À savoir

- Le flux RSS de veille est un widget FeedWind (n° 177492). Il ne s'affiche que sur le site en ligne, pas en ouvrant le fichier en local.
- Dans les rapports de stage, l'adresse postale et le numéro de téléphone ont été masqués.
