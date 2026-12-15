# Changelog — minigo

Format : [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versions
SemVer. Chaque entrée dit **quoi · où · migrer**. « Non publié » = ce que
reçoivent les sites qui suivent `main`. Politique :
`lowtech-dev-method/docs/TAGS-MODULES-HUGO.md`.

## Non publié

- **Liens d'export d'une page : appel conditionnel.** `layouts/_default/single.html` n'appelle plus `exports/links.html` qu'à condition que la partial existe (`templates.Exists`). La fonction avait quitté minigo pour le kit, puis été retirée par l'extraction « kit v1 » (lowdit-kit `48fb000`, `contract/api.json` → `removed`) : tout site sur minigo échouait au rendu. La page redevient rendable ; les liens d'export ne reviennent que si un site ou un module fournit sa propre partial. Migrer : rien pour rendre le site ; qui tenait aux liens fournit `layouts/_partials/exports/links.html`.
- **R5a K1f : l'accueil `home/presentations` (decks) passe à la carte du kit.** `catalog/card` avec `forme: lowdit`, grille `lowdit-cards`, `catalog/styles.html` retiré ; `components/card-visual` chargé sur l'accueil des seuls sites au modèle `decks` (`quand: { accueil: true, site: { lowdit.model: decks } }`) : sinon lowdit-site, qui importe minigo, passait à 5 feuilles. Migrer : rien.
- **R5a K1b : la galerie de liste (`layout: gallery`) passe à la carte unique du kit.** `layouts/_default/list.html` appelle `catalog/section-gallery.html` avec `forme: lowdit` ; cartes `lowdit-card` avec visuel au lieu de `catalog-card` ; feuille `components/card-visual` déclarée dans `data/lowdit/modules/minigo.yaml` (`quand: { layouts: [gallery] }`). Visible : grille à 2 colonnes à 1280 px (20,5 rem minimum au lieu de 16 rem), titre de carte plus grand (`type-lg`), style de carte du modèle. **Migrer** : rien (les sites qui surchargent `catalog-card` dans leur CSS de galerie : déplacer leurs règles sur `.lowdit-card`).

Changement d'architecture : minigo devient le **site navigable minimal**
(accueil, rubriques, listes, recherche). Le visuel et la coque viennent de
`lowdit-kit`, que minigo importe : rien à ajouter côté site.

### Retiré

- `require` figé de `exampleSite/go.mod` (F8) : l'exampleSite suit la
  dernière version (`replace` sur le module gardé).

### Modifié

- **Modèles inscrits par données** : `data/lowdit/modules/minigo.yaml`
  (accueil et feuille de `catalog`, `hub`, `showroom`, `decks`) remplace les
  tables `[params.lowdit.models.*]` de `config.toml`. L'accueil est lu par
  `lowdit/model` (kit) : `[params.lowdit.models.<m>] home` d'un site
  l'emporte toujours. Rien à migrer côté site.
- **Feuille Pagefind déclarée, plus liée à la main (F5)** : la feuille
  `pagefind/pagefind-ui.css` est une feuille « après build » de
  `data/lowdit/modules/minigo.yaml` (`feuilles:`, `apres-build:`, condition
  `lowdit.search: pagefind`) ; le partial `search/pagefind-assets` ne pose plus
  que le `<script>`. Le lien passe après toutes les couches, juste après la
  feuille assemblée. Où : un site qui appelait `search/pagefind-assets` seul,
  sans la coque du kit, n'a plus la feuille. Migrer : rien si la coque est
  celle du kit.

### Cassé

- **Retiré : copies des logos et favicons des modules** (`assets/logos/{repogo,sligo,resugo,fromago}.png`,
  `assets/favicons/{repogo,sligo,resugo,fromago}/`) : chaque module porte les siens.
  Où : un site qui importe minigo **sans** le module et écrit `logo = "logos/repogo.png"`.
  Migrer : importer le module, ou fournir le fichier au même chemin dans le site.
- **Classe de modèle renommée** : la feuille `assets/css/views/*.css` cible
  `.lowdit--model-<feuille>` (posée par le kit) au lieu de `.lowdit--view-<feuille>`.
  Où : CSS d'un site qui ciblait `.lowdit--view-*`. Migrer : renommer à l'identique.
- **Recherche Pagefind inscrite par registre** : les fichiers
  `lowdit/hooks/{head,header,body-end}` de minigo deviennent
  `search/hook-{head,header,body-end}` et sont inscrits dans
  `[params.lowdit.hooks]`. Où : un site qui redéfinissait un de ces points
  d'accroche en écrasant Pagefind. Migrer : inscrire son partial dans
  `[params.lowdit.hooks.<point>]` au lieu de redéfinir le fichier.
- **`siteProfile = "catalog"` n'est plus posé par défaut** par minigo : le
  modèle par défaut (`catalog`) vient du kit. Même rendu.
  Où : un site qui lisait `site.Params.lowdit.siteProfile` dans ses gabarits.
  Migrer : lire `partial "lowdit/resolve-model.html" .`.
- **Classes `minigo-*` renommées `lowdit-*`** dans tous les gabarits
  (correspondance 1:1 : `minigo-hero` → `lowdit-hero`, `minigo-header__inner`
  → `lowdit-header__inner`, `minigo-card-grid` → `lowdit-card-grid`…).
  Classes de `<body>` `minigo` et `minigo--<kind>` retirées (restent `lowdit`
  et `lowdit--<kind>`).
  Où : CSS ou JS d'un site qui cible `.minigo-*` (ex. `site-overrides.css`,
  feuilles propres au site). Aucune erreur au build : le style ne s'applique
  plus, c'est tout.
  Migrer : remplacer `minigo-` par `lowdit-` dans les sélecteurs du site.
- **CSS retirées de minigo** (41 fichiers : jetons, base, composants, vues,
  `minigo.css`). Elles sont servies par `lowdit-kit` aux mêmes chemins
  publiés (`assets/css/…`, alias `minigo.css` et `lowdit-colors.css`
  conservés).
  Où : un site qui chargeait minigo **sans** passer par les modules Hugo
  (copie dans `themes/minigo`).
  Migrer : charger minigo par chemin de module
  (`theme = ["github.com/lowdit/minigo", …]`), qui apporte le kit.
- **Partials `brand/*` retirés** (`brand/lowdit-home`,
  `brand/lowdit-home-sections`, `brand/ds-diagram-strip`) : copies du site
  Brand, qui garde les siennes.
  Où : un site qui les appelle. Migrer : les copier depuis `lowdit-brand`.
- **`home/publisher` retiré** : copie ancienne de l'accueil éditorial de
  repogo, qui fournit le sien (c'est lui qui s'affichait déjà).
  Où : un site `siteProfile = "publisher"` **sans** repogo : l'accueil
  par défaut s'affiche (plus d'erreur). Migrer : ajouter repogo. Les clés
  `[params.lowdit] featuredBook` et `pinned` sont lues par repogo.
- **Logo et favicons** : valeurs par défaut minigo désormais dans la config du
  module (`[params.lowdit] logo`, `faviconDir`) ; inchangé pour un site qui
  n'y touche pas.

- **Retiré : `_default/list.gallery.html`**, sans effet : Hugo ne le choisit
  pas pour une rubrique `layout: gallery`. La galerie vient de la liste du kit,
  qui lit `layout: gallery`. Où, migrer : rien à faire.

### Déprécié

- **`partial "minigo/main-nav.html"`** → `lowdit/main-nav.html` (kit).
  Warning `lowdit-minigo-main-nav` ; retrait en v0.8.0.

### Déplacé vers le kit (transparent)

Mêmes noms, rien à changer : `_default/baseof`, `_default/single.product`,
`section/installation`, `lowdit/*` (tête, logo, favicon, social-meta, vues,
affichage), `catalog/*`, `components/*`, `debug/*`, `exports/links`,
`home/catalog-grid`, `product/layout`, `assets/js/*` (Mermaid, css-doodle,
débogage), shortcodes `mermaid` et `css-doodle`.

### Ajouté

- **Masques déclarés** (`data/lowdit/modules/minigo.yaml`, `masque:`) :
  `_default/single.html` (date, liens d'export) et `_default/list.html`
  (liste riche, pagination) remplacent les replis du kit, raison écrite
  (contrôle F4 de `lowdit-kit/scripts/check-frontieres.mjs`). Rien à migrer.
- Modèles `catalog`, `hub`, `showroom` et l'accueil de `decks` déclarés dans
  `[params.lowdit.models]` ; l'accueil suit `[params.lowdit] model`.
- Feuilles des modèles `thinktank` et `catalog` (`assets/css/views/`),
  venues de `lowdit-kit` (même chemin : transparent).
- La recherche Pagefind se branche par les points d'accroche du kit
  (`lowdit/hooks/{head,header,body-end}`).
- Contrat `contract/api.json` (contrôle : `node ../lowdit-kit/scripts/check-public-api.mjs .`).

### Corrigé

- `thinktank.css, catalog.css` lit les rôles du kit (`--lowdit-color-*`) au lieu de la palette
  Lowdit : une marque déclinée s'y applique. Même rendu pour Lowdit.
- **Doc : activation des outils de test** (`docs/A11Y-DEVELOPMENT.md`, `scripts/page-test-plan.py`) : `HUGO_ENV=dev` est déprécié par le kit pour afficher le rail Test, checka11y et le debug (warning `lowdit-hugo-env-dev`, retrait en lowdit-kit v0.4.0). Migrer : `HUGO_LOWDIT_DEBUG=1 hugo server` ou `[params.lowdit] debug = true`.

## v0.5.0 — 2026-11-02

Fondation `color-scheme`, copie de la marque Brand (dernière version
distribuée par copie). Historique antérieur : `git log`.
