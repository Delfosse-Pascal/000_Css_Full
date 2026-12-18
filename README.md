# 000_Css_Full — outils CSS de csstools.io, en français et hors ligne

Copie locale et traduite en français des pages du site [csstools.io](https://csstools.io) :
une page d'accueil et 50 pages, dont 46 outils interactifs (générateurs, convertisseurs,
minificateurs, validateurs, nuanciers). Tout fonctionne dans le navigateur, sans serveur
ni connexion internet.

## Démarrage

1. Téléchargez le dépôt (bouton **Code → Download ZIP**) ou clonez-le :
   ```
   git clone https://github.com/Delfosse-Pascal/000_Css_Full.git
   ```
2. Ouvrez **`index.html`** dans votre navigateur (double-clic).
3. Choisissez un outil dans la page d'accueil, avec la recherche ou dans le menu ☰.

Aucune installation n'est nécessaire.

## Structure

```
000_Css_Full/
├── index.html            page d'accueil (point d'entrée)
├── fonts.css, fonts/     polices de l'accueil
├── notifications.js      dépendances de l'accueil
├── email-decode.min.js
└── 000_Css_Full/         un dossier par page
    ├── _rapport.csv      rapport de génération (source, fichiers copiés)
    ├── gradient/
    │   ├── gradient.html
    │   ├── fonts.css
    │   └── notifications.js
    └── …                 49 autres dossiers sur le même modèle
```

Chaque dossier d'outil est autonome. Il contient sa page et les fichiers dont elle a
besoin, et ses liens mènent vers les autres outils et vers l'accueil (`../../index.html`).

## Les pages

**Dégradés et couleurs**
- [Dégradé](000_Css_Full/gradient/gradient.html) · [Bordure dégradée](000_Css_Full/gradient-border/gradient-border.html) · [Texte dégradé](000_Css_Full/gradient-text/gradient-text.html) · [Palette de couleurs](000_Css_Full/color-palette/color-palette.html)
- Nuances : [bleu](000_Css_Full/shades-of-blue/shades-of-blue.html) · [vert](000_Css_Full/shades-of-green/shades-of-green.html) · [rouge](000_Css_Full/shades-of-red/shades-of-red.html) · [violet](000_Css_Full/shades-of-purple/shades-of-purple.html) · [jaune](000_Css_Full/shades-of-yellow/shades-of-yellow.html) · [rose](000_Css_Full/shades-of-pink/shades-of-pink.html) · [orange](000_Css_Full/shades-of-orange/shades-of-orange.html) · [gris](000_Css_Full/shades-of-gray/shades-of-gray.html) · [marron](000_Css_Full/shades-of-brown/shades-of-brown.html) · [noir](000_Css_Full/shades-of-black/shades-of-black.html)

**Ombres et effets**
- [Box Shadow](000_Css_Full/box-shadow/box-shadow.html) · [Drop Shadow](000_Css_Full/drop-shadow/drop-shadow.html) · [Text Shadow](000_Css_Full/text-shadow/text-shadow.html) · [Texte néon](000_Css_Full/neon-text/neon-text.html) · [Glassmorphism](000_Css_Full/glassmorphism/glassmorphism.html) · [Neumorphism](000_Css_Full/neumorphism/neumorphism.html) · [Filtres CSS](000_Css_Full/css-filter/css-filter.html)

**Formes et mise en page**
- [Border Radius](000_Css_Full/border-radius/border-radius.html) · [Clip Path](000_Css_Full/clip-path/clip-path.html) · [Triangles CSS](000_Css_Full/css-triangle/css-triangle.html) · [Flexbox](000_Css_Full/flexbox/flexbox.html) · [Générateur de grille](000_Css_Full/grid-generator/grid-generator.html) · [Motifs CSS](000_Css_Full/css-pattern/css-pattern.html) · [Barre de défilement](000_Css_Full/scrollbar/scrollbar.html) · [Typographie fluide](000_Css_Full/fluid-typography/fluid-typography.html)

**Animation et mouvement**
- [Animations](000_Css_Full/animations/animations.html) · [Transitions CSS](000_Css_Full/css-transition/css-transition.html) · [Transformations CSS](000_Css_Full/css-transform/css-transform.html) · [Cubic Bezier](000_Css_Full/cubic-bezier/cubic-bezier.html) · [Loaders CSS](000_Css_Full/css-loader/css-loader.html)

**Composants**
- [Générateur de boutons](000_Css_Full/button-generator/button-generator.html) · [Infobulles CSS](000_Css_Full/css-tooltip/css-tooltip.html)

**Code : convertir, minifier, valider**
- Minificateurs : [CSS](000_Css_Full/css-minifier/css-minifier.html) · [HTML](000_Css_Full/html-minifier/html-minifier.html) · [JavaScript](000_Css_Full/js-minifier/js-minifier.html) · [JSON](000_Css_Full/json-minifier/json-minifier.html)
- Validateurs : [CSS](000_Css_Full/css-validator/css-validator.html) · [HTML](000_Css_Full/html-validator/html-validator.html) · [JavaScript](000_Css_Full/js-validator/js-validator.html)
- Convertisseurs : [SCSS → CSS](000_Css_Full/scss-converter/scss-converter.html) · [Tailwind → CSS](000_Css_Full/tailwind-converter/tailwind-converter.html) · [Visualiseur HTML](000_Css_Full/html-viewer/html-viewer.html)

**Pages d'information**
- [Blog](000_Css_Full/blog/blog.html) · [Référence CSS](000_Css_Full/reference/reference.html) · [Confidentialité](000_Css_Full/privacy/privacy.html) · [Conditions d'utilisation](000_Css_Full/terms/terms.html)

## Ce qui a été fait par rapport au site d'origine

- **Hors ligne** : les liens et les dépendances (feuilles de style, scripts, polices)
  pointent vers des fichiers locaux. Les traceurs (Google Analytics, AdSense) ont été
  retirés.
- **Traduction française** : textes, boutons, messages, infobulles et aide sont en
  français. Le code CSS/HTML/JS présenté ou généré par les outils n'a pas été modifié ;
  il est identique à celui du site d'origine.
- **Lisibilité** : contrastes corrigés selon le niveau WCAG AA (≥ 4,5:1 pour le texte,
  ≥ 3:1 pour les icônes et grands textes) dans les thèmes sombre et clair. Le correctif
  se trouve dans la balise `<style id="fr-contraste">` de chaque page.
- **Pages retirées** : la page « À propos » et ses liens ont été supprimés.
- **Pages absentes en local** : Contact, Collection de dégradés, Plan du site et les
  versions espagnole, portugaise et chinoise du sélecteur de langue ouvrent la version en
  ligne de csstools.io.

Restent volontairement en anglais : les noms de couleurs, les mots-clés CSS et les
étiquettes de catégories (HTML, Brand…), ainsi que quelques messages techniques des
validateurs.

## Ce qui n'est pas dans ce dépôt

Les fichiers suivants sont exclus par le [`.gitignore`](.gitignore) :

- **Images, PDF, vidéos, archives, musique et livres numériques.** La seule image concernée
  est l'icône d'onglet `favicon.svg`, qui ne s'affiche donc pas.
- **Les dossiers au-delà du 2ᵉ niveau**, c'est-à-dire le sous-dossier `fonts/` de chaque
  outil. Les outils fonctionnent normalement, mais avec une police de secours du système au
  lieu des polices d'origine. Seul l'accueil garde ses polices.

## Régénération

Les pages sont produites à partir de la copie du site faite avec Cyotek WebCopy. Les
scripts se trouvent dans le dossier `_tools` du dossier parent et ne font pas partie de
ce dépôt :

```
python -I _tools/make_drawers.py . --racine --out 000_Css_Full --accueil index --sous 000_Css_Full
python -I _tools/traduire.py apply 000_Css_Full
```

- `make_drawers.py` crée la structure, copie les dépendances et réécrit les liens. Il
  retire aussi les traceurs et les liens « À propos », et injecte le correctif de contraste.
- `traduire.py` applique la traduction française à partir des dictionnaires `fr.json`
  et `fr_js.json`.

## Crédits

Contenu, outils et code d'origine : [csstools.io](https://csstools.io), propriété de
leurs auteurs. Ce dépôt est une copie personnelle traduite, faite pour un usage hors
ligne. Pour la version à jour, consultez le site d'origine.
