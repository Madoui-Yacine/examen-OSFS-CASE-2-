# Examen OSFS — CASE 2 (`examen-OSFS-CASE-2-`)

Dépôt d'archive et d'analyse pour l'examen pratique OSFS CASE 2 : contrôle qualité des mesures de laboratoires, intégration avec l'analyse indépendante sous Fiji, synthèse comparative (IHC, immunofluorescence et viabilité cellulaire) et traçabilité Git.

- **Dépôt** : `https://github.com/Madoui-Yacine/examen-OSFS-CASE-2-.git`
- **Branches** : `main` (commit de référence `b912494`, fusion de `work/expertise` au commit `416000f`)
- **Notebook principal** : `analysis_starter.ipynb` (exécuté dans Google Colab, sorties conservées)

## Contrôle qualité et convention d'intégration

- **Nettoyage (`results/measurements_clean.csv`)** : normalisation des colonnes (`lab`, `image`, `condition`, `metric`, `value`), suppression des valeurs manquantes ou non numériques, déduplication sur la clé `(lab, image, condition, metric)` et filtrage des valeurs négatives (`value >= 0`).
- **Intégration (`results/comparison_all.csv`)** : fusion des mesures nettoyées avec l'export indépendant Fiji attribué à `lab = Independent`.

## Ordre d'exécution dans Google Colab

1. Importer dans `/content/` (ou `/content/results/`) le CSV brut des laboratoires et l'export Fiji de référence.
2. Exécuter séquentiellement les sections **1 à 5** de `analysis_starter.ipynb` (via *Exécution > Tout exécuter* ou *Exécuter la sélection et les suivantes*) afin de vérifier les fonctions utilitaires (`pick_column`, `normalize_measurements`), le filtre IHC (`IHC|DAB` et nom d'image), l'affichage du tableau d'immunofluorescence (section 4) et le calcul de viabilité (`live_count / (live_count + dead_count) * 100`, section 5).
3. Exporter le notebook exécuté (`.ipynb`) et les fichiers de synthèse vers `C:\osfs_examen\repo_case2` sans écraser les preuves archivées.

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

## Limites et points de vigilance

- **Nom de l'export Fiji** : le fichier archivé dans le dépôt est `results/fiji_results_clean.csv` (et non `fiji_results.csv`).
- **Doubles extensions** : `results/ihc_neg_02_proof.jpg.PNG` et `results/ihc_neg_03_proof.jpg.PNG` sont conservés tels quels pour préserver l'historique Git et la traçabilité des commits.
- **Fin de ligne Windows** : les avertissements `LF will be replaced by CRLF` lors des commits sous Git Bash n'altèrent pas l'exécution du notebook.