# Contexte du dépôt `mecanique`

Simulateurs interactifs de mécanique pour les CPGE (MPSI/PCSI 1re année, PSI/PSI* 2e année), publiés sur GitHub Pages :
`https://siicpgeamansur.github.io/mecanique/<fichier>.html`. Chaque page est **un fichier HTML autonome** (HTML + CSS + JS dans le même fichier, aucune dépendance, aucun build). Les textes sont en français.

## Gabarit commun des pages (à reprendre pour toute nouvelle page)

Le modèle le plus complet et le plus récent est `trapeze_de_vitesse.html` (repris aussi par `strategie_isolement.html`, `reducteurs.html`, `TdM.html`…). Une nouvelle page part d'une copie de ce squelette et ne remplace que le contenu.

### Forme (charte graphique)
- Fond blanc, thème clair par défaut ; thème sombre via `data-theme="dark"` sur `<html>`, mémorisé dans `localStorage['sii-theme']` (partagé par tout le site). Le script en tête de `<head>` applique le thème avant l'affichage.
- Polices Google Fonts : **IBM Plex Sans** (interface), **IBM Plex Mono** (valeurs numériques), **STIX Two Text** (formules, `var` en italique).
- Variables CSS : `--bg #fff`, `--bar #eee`, `--panel2 #f1f3f6`, `--line #b9bfc7`, `--fg #111`, `--muted #5a6068`, `--accent #2e6da4`, `--accent-soft #dcebf8`, `--accent-ink #1b4a76`, `--ok / --warn / --bad` (+ versions `-soft`), `--node-stroke` pour les traits des schémas. Toute couleur propre à une page est définie en variable avec sa version sombre.
- Composants CSS réutilisés : `.btn` (`.pri`, `.sm`, `.icon`), `.seg` (onglets d'ateliers), `.chip`/`.chips`, `.fld` + `input[type=range]`, `.stat`/`.gstats` (mesures), `.verdict`, `.goal`, `.defi`, `.retain` (à retenir), `.eq`/`.formula`, `.live` (valeurs du simulateur dans le cours), `.ctable`, `.fig`/`figcaption`.
- Responsive : sous 820 px, le panneau Activité devient une feuille basse et le sommaire du cours un `<select>`.

### Structure HTML
```
<header class="band">  marque (logo SVG + « Atelier … » <small>SI · CPGE</small>)
                        boutons : ← Catalogue (lien https://siicpgeamansur.github.io/), Activité, Cours, Quiz, Aide, thème (#bThemeC)
<div class="band" id="modes">  #wsSeg : un onglet par atelier
<main id="work">  #stage (#hint + #scroller > #ws)  +  <aside id="act"> panneau Activité
<section id="course">  vue Cours (sommaire + sections)
<section id="quiz">    vue Quiz
#dlg (boîte d'aide), #toast
```

### Fond (contenu pédagogique), dans le JS
- `WORKSHOPS.push({ id, title, hint, mount(root), reset() })` : un atelier = un onglet ; `mount` construit le simulateur ou les exercices dans `#ws`. Animation via `ANIM.fn = dt => …` (boucle `requestAnimationFrame` commune, `stopSim()` l'arrête).
- `ACT[id] = { title, level, time, goal, steps:[…], defi:{q,a}, course:'idSection', qcm:[{q, o:[…], a:indexBonneRéponse, w:'explication'}] }` : panneau **Activité** (consignes, défi avec réponse repliable, QCM corrigé, mémorisé en `localStorage`).
- `COURSE.push({ id, t, h:`…html…` })` : sections du **Cours** ; `ph('nom')` insère une figure fabriquée par `FIGS.nom()` ; les `<b data-v="clé">` sont remplis par `fillLive()` avec les valeurs courantes du simulateur.
- Le second `<script>` (« Charte commune SII ») construit la vue **Quiz** à partir de tous les QCM de `ACT` et gère le bouton de thème commun : à copier tel quel.
- Aide (`#bHelp`) : utilisation, conventions, « Vos données » (tout reste dans le navigateur).
- Utilitaires : `h(tag, attrs, …enfants)` pour le DOM, `el(tag, attrs, parent)` pour le SVG, `fx(v, d)` pour les nombres à la française (virgule, signe −), `subz()` pour les indices.

### Rédaction
- `<title>` : d’abord les mots que l’on cherche dans Google, puis « — SII CPGE » ou « — SII PSI » (environ 65 caractères). Le niveau précis est dans le catalogue.
- Juste après : `description` (environ 150 caractères), `canonical`, balises `og:` et bloc `application/ld+json` ; les copier depuis une page voisine et adapter textes et adresses. Le nom de la page dans la barre du haut est un `<h1 style="all:unset">`.
- Phrases complètes, vouvoiement des élèves, unités SI, notations du programme de SII.
- Chaque atelier : un objectif, 4 à 6 consignes progressives, un défi, 5 à 8 questions de QCM avec explication.

## Référencement d'une nouvelle page
1. Ajouter la ligne dans le tableau de la bonne rubrique du `README.md` de ce dépôt.
2. Dans le dépôt `siicpgeamansur.github.io` : ajouter l'entrée dans `catalogue.json` (titre `t`, adresse `u`, niveau `lvl` 1/2 et `lvlLabel`, description `d`, `badge` SII), puis lancer `python3 outils/construire.py --sources <dossier des clones>` qui régénère `index.html` et `search-index.json`. Ne jamais modifier `index.html` à la main.

## Publication
Le propriétaire publie directement sur la branche `main` (pas de pull request), sauf demande contraire.
