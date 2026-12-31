# Mécanique – Simulateurs interactifs pour les Sciences de l'Ingénieur

Collection d'interfaces web interactives pour visualiser et comprendre les notions de **mécanique** abordées en classes préparatoires (CPGE – SII) : cinématique, torseurs, liaisons, dynamique, statique, dimensionnement des actionneurs et circuits hydrauliques.

Aucune installation : chaque outil s'ouvre directement dans le navigateur.

---

## Sommaire

- [Géométrie et paramétrage](#géométrie-et-paramétrage)
- [Liaisons et torseurs](#liaisons-et-torseurs)
- [Cinématique des mécanismes](#cinématique-des-mécanismes)
- [Cinétique et inertie](#cinétique-et-inertie)
- [Énergie cinétique et TEC](#énergie-cinétique-et-tec)
- [Statique, frottement et dynamique](#statique-frottement-et-dynamique)
- [Actionneurs et dimensionnement](#actionneurs-et-dimensionnement)
- [Utilisation en local](#utilisation-en-local)
- [Contribuer](#contribuer)

---

## Géométrie et paramétrage

| Outil | Description |
|---|---|
| [Coordonnées d'un point](https://siicpgeamansur.github.io/mecanique/coordonnees.html) | Visualiser les différents systèmes de coordonnées d'un point : cartésiennes, cylindriques et sphériques. |
| [Figures géométriques](https://siicpgeamansur.github.io/mecanique/figures_geometrales.html) | Visualiser et s'entraîner à manipuler les figures géométriques et leurs projections ; écrire correctement un axe (point + vecteur) et un plan (point + deux vecteurs). |
| [Loi entrée-sortie](https://siicpgeamansur.github.io/mecanique/loi_entree_sortie.html) | Visualiser et s'entraîner aux lois entrée-sortie. |

## Liaisons et torseurs

| Outil | Description |
|---|---|
| [Liaisons usuelles](https://siicpgeamansur.github.io/mecanique/liaisons_usuelles.html) | Visualiser et s'entraîner à connaître les torseurs statiques et cinématiques de chaque liaison usuelle. |
| [Dessiner un schéma cinématique](https://siicpgeamansur.github.io/mecanique/schema_cinematique.html) | Passer du schéma cinématique au graphe des liaisons et inversement, puis analyser un plan ou une maquette 3D : 28 mécanismes animés, du plus simple au plus complexe. |
| [Champ vectoriel d'un torseur](https://siicpgeamansur.github.io/mecanique/champ_vectoriel.html) | Visualiser le champ vectoriel associé à un torseur. |

## Cinématique des mécanismes

| Outil | Description |
|---|---|
| [Trajectoires et surfaces atteignables par un point](https://siicpgeamansur.github.io/mecanique/animation_2R.html) | Quelles positions un point d'un mécanisme peut-il atteindre ? Cinq mécanismes animés : bras plan 2R (modèles géométriques direct et inverse), éolienne (portion de sphère), mécanisme de Tchebychev (courbe de bielle quasi droite), robot à épaule déportée (tore) et robot SCARA avec butées (volume). |
| [Vitesse d'un point](https://siicpgeamansur.github.io/mecanique/vitesse_point.html) | Calculer la vitesse d'un point : dériver un vecteur unitaire tournant, formule de Bour, dérivation du vecteur position, relation de Varignon, composition des vitesses. Schémas à manipuler, 14 mécanismes plans et 3D, dont 8 exercices où l'élève construit l'expression de la vitesse. |
| [Roulement sans glissement](https://siicpgeamansur.github.io/mecanique/rsg.html) | Comprendre le glissement et la condition de roulement sans glissement d'une roue sur le sol. |
| [Réducteurs](https://siicpgeamansur.github.io/mecanique/reducteurs.html) | Visualiser des réducteurs à train d'engrenages simple ou à train épicycloïdal. |
| [Théorie des mécanismes](https://siicpgeamansur.github.io/mecanique/TdM.html) | Déterminer le degré de mobilité, l'hyperstatisme et la liaison équivalente d'un mécanisme. |

## Cinétique et inertie

| Outil | Description |
|---|---|
| [Matrices d'inertie et symétries](https://siicpgeamansur.github.io/mecanique/cinetique.html) | Comprendre comment la matrice d'inertie se simplifie selon la géométrie du solide. |

## Énergie cinétique et TEC

| Outil | Description |
|---|---|
| [TEC](https://siicpgeamansur.github.io/mecanique/TEC.html) | Choisir le point où écrire le théorème de l'énergie cinétique. |

## Statique, frottement et dynamique

| Outil | Description |
|---|---|
| [Stratégies d'isolement](https://siicpgeamansur.github.io/mecanique/strategie_isolement.html) | Réfléchir aux stratégies d'isolement. |
| [Arc-boutement](https://siicpgeamansur.github.io/mecanique/arc-boutement.html) | Visualiser le phénomène d'arc-boutement. |
| [Poulies, courroies et palan](https://siicpgeamansur.github.io/mecanique/poulies_courroies_palan.html) | Visualiser les poulies et comprendre le principe du palan. |
| [Équilibrage dynamique d'un rotor](https://siicpgeamansur.github.io/mecanique/equilibrage_dynamique.html) | Visualiser l'équilibrage dynamique d'un rotor. |
| [Équations différentielles du mouvement](https://siicpgeamansur.github.io/mecanique/equation_differentielle_mouvement.html) | Établir et résoudre les équations différentielles du mouvement. |
| [Effets gyroscopiques](https://siicpgeamansur.github.io/mecanique/gyroscope.html) | Visualiser et comprendre les effets gyroscopiques. |
| [Hydro-nettoyeur](https://siicpgeamansur.github.io/mecanique/hydronettoyeur.html) | Visualiser l'hydro-nettoyeur vu en TD. |
| [Pertes dynamiques](https://siicpgeamansur.github.io/mecanique/pertes_dynamiques.html) | Visualiser les pertes dynamiques. |

## Actionneurs et dimensionnement

| Outil | Description |
|---|---|
| [Trapèze de vitesse](https://siicpgeamansur.github.io/mecanique/trapeze_de_vitesse.html) | Dimensionner un actionneur commandé en trapèze de vitesse sur l'exemple d'un palan (moteur, réducteur à deux étages, tambour, charge) : animation du cycle, couple statique de maintien, couple dynamique en accélération, inertie équivalente et vérification du moteur (couple de pic, couple efficace, vitesse, accélération maximale admissible). |
| [Circuits hydrauliques](https://siicpgeamansur.github.io/mecanique/circuits_hydrauliques.html) | Schémas hydrauliques normalisés (NF ISO 1219-1) interactifs, niveau PSI : piloter un vérin simple ou double effet (distributeur 3/2, 4/2 ou 4/3), un moteur hydraulique (centres fermé, tandem ou ouvert, limiteurs de choc) et deux vérins en séquence (soupape de séquence, réducteur de débit unidirectionnel). Distributeurs à commande manuelle ou électrique avec rappel par ressort, accumulateur, vannes, limiteur de pression ; haute pression en rouge, basse pression en bleu. Cours, activités et quiz. |

---

## Utilisation en local

```bash
git clone https://github.com/siicpgeamansur/mecanique.git
cd mecanique
```

Ouvrez ensuite le fichier `.html` de votre choix dans un navigateur récent (Chrome, Firefox, Edge, Safari).

## Contribuer

Les suggestions, corrections et idées de nouveaux simulateurs sont les bienvenues : ouvrez une [issue](https://github.com/siicpgeamansur/mecanique/issues) ou proposez une *pull request*.
