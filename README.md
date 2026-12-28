# Examen OSFS — CASE 2 (`examen-OSFS-CASE-2-`)

Expertise indépendante du dossier **CASE 2** (programme ASTER, marqueur EpCAM, simulations pédagogiques) comparant les mesures des laboratoires (Northbridge et Westhaven, regroupées sous `Raw`) à l'analyse indépendante sous Fiji (`Independent`) : contrôle qualité, synthèse comparative (IHC, immunofluorescence et viabilité cellulaire) et traçabilité Git.

- **Dépôt** : `https://github.com/Madoui-Yacine/examen-OSFS-CASE-2-.git`
- **Branches & historique** : `main` (référence `b912494`, fusion de `work/expertise` au commit `416000f` ; identités complètes et matricules transmis uniquement dans le formulaire)
- **Notebook principal** : `analysis_starter.ipynb` (exécuté dans Google Colab, sorties conservées)

## Contributions (identifiants anonymisés)

- **Membre A** : mesures et preuves Fiji (IHC, IF, viabilité)
- **Membre B** : nettoyage Python/Colab (`analysis_starter.ipynb`) et contrôle qualité
- **Membre C** : synthèses comparatives et tableaux récapitulatifs
- **Membre D** : traçabilité Git, vérification des livrables et rédaction

## FAIR, contrôle qualité et convention d'intégration

- **Évaluation FAIR / Open Science** : métriques brutes non normalisées, absence de calibration physique, écarts de nommage/exports entre laboratoires et fichiers dérivés
- **Nettoyage (`results/measurements_clean.csv`)** : normalisation des colonnes (`lab`, `image`, `condition`, `metric`, `value`), exclusion des valeurs manquantes ou non numériques, déduplication sur `(lab, image, condition, metric)` et filtrage `value >= 0` ; valeurs atypiques conservées pour audit manuel sans invention de données
- **Intégration (`results/comparison_all.csv`)** : fusion des mesures nettoyées avec l'export indépendant Fiji (`lab = Independent`)

## Ordre d'exécution dans Google Colab

1. Importer dans `/content/` (ou `/content/results/`) le CSV brut des laboratoires et l'export Fiji de référence
2. Exécuter séquentiellement les sections **1 à 5** de `analysis_starter.ipynb` (*Exécution > Tout exécuter*) : fonctions `pick_column` et `normalize_measurements`, filtre IHC (`IHC|DAB` et nom d'image), tableau IF (section 4) et calcul de viabilité (`live_count / (live_count + dead_count) * 100`, section 5)
3. Exporter le notebook exécuté (`.ipynb`) et les synthèses vers `C:\osfs_examen\repo_case2` sans écraser les preuves archivées

## Synthèse comparative et verdict

- **IHC (`dab_area_pct`)** : Raw (`Negative` 19.935, `Positive` 35.492, `Treated` 42.608) vs Fiji (`Negative` 0.001, `Positive` 55.367, `Treated` 30.439)
- **IF (`mean_red`)** : Raw (`Negative` 13.782, `Positive` 45.015, `Treated` 27.400) vs Fiji (`Negative` 1.578, `Positive` 64.045, `Treated` 28.813)
- **Viabilité** : Raw (`92.11 %` → `60.22 %`) vs Fiji (`50.88 %` → `8.20 %`)
- **Verdict** : les tendances qualitatives (hausse signal positif/traité, baisse après traitement) se retrouvent, mais les écarts absolus (dont `140 %` sur `IHC_TRT_03.tif` et les écarts de comptage) interdisent de valider sans réserve les affirmations chiffrées des deux laboratoires

## Structure de `results/`

| Fichier | Rôle |
| --- | --- |
| `results/measurements_clean.csv` | Mesures brutes après contrôle qualité |
| `results/fiji_results_clean.csv` | Export Fiji suivi dans le dépôt (référence indépendante) |
| `results/comparison_all.csv` | Jeu consolidé incluant `lab = Independent` |
| `results/ihc_summary.csv` | Moyennes et effectifs IHC par laboratoire et condition |
| `results/viability_summary.csv` | Comptages `live_count`/`dead_count` et pourcentage de viabilité |
| `results/figures/ihc_comparison.png` | Graphique comparatif IHC |
| `results/figures/viability_comparison.png` | Graphique comparatif de viabilité apparente |
| `results/ihc_neg_01_proof.jpg` | Capture preuve IHC (condition négative) |
| `results/ihc_neg_02_proof.jpg.PNG` | Capture preuve IHC (double extension conservée) |
| `results/ihc_neg_03_proof.jpg.PNG` | Capture preuve IHC (double extension conservée) |
| `results/ihc_pos_01_proof.jpg`–`03` | Captures preuves IHC (condition positive) |
| `results/ihc_trt_01_proof.jpg`–`03` | Captures preuves IHC (condition traitée) |
| `results/viab_befor_tif_proof.jpg` | Capture preuve viabilité avant traitement |
| `results/vib_after_if_proof.jpg` | Capture preuve viabilité / IF après traitement |

## Limites, points de vigilance et IA

- **Nom de l'export Fiji** : le fichier archivé dans le dépôt est `results/fiji_results_clean.csv` (et non `fiji_results.csv`)
- **Doubles extensions** : `results/ihc_neg_02_proof.jpg.PNG` et `results/ihc_neg_03_proof.jpg.PNG` sont conservés pour préserver l'historique Git
- **Fin de ligne Windows** : les avertissements `LF will be replaced by CRLF` sous Git Bash n'altèrent pas l'exécution du notebook
- **Assistance IA** : aide à la structuration, la reformulation et la vérification documentaire ; mesures et conclusions validées par le groupe