# Examen OSFS — CASE 2 (`examen-OSFS-CASE-2-`)

**USTHB | Faculté des Sciences Biologiques | 2026–2027**  
**Dépôt** : `https://github.com/Madoui-Yacine/examen-OSFS-CASE-2-.git`  
**Branche principale** : `main` (historique de travail conservé sur `work/expertise`)  

## 1. CASE attribué, objectif scientifique et contributions
- **CASE attribué** : **CASE 2** (programme ASTER — audit d'imagerie du CCR, marqueur EpCAM, simulations pédagogiques).
- **Objectif scientifique** : vérifier la cohérence, la qualité et la reproductibilité des mesures déclarées par **Northbridge** et **Westhaven** (`Raw`) en les confrontant à une expertise indépendante sous **Fiji/ImageJ** (`Independent`) sur l'immunohistochimie (IHC), l'immunofluorescence (IF) et la viabilité cellulaire (avant/après traitement).
- **Contributions (identifiants anonymisés)** :
  - **Membre A** : reprise Fiji (IHC, IF, viabilité) et captures de preuves.
  - **Membre B** : nettoyage, normalisation et exécution Python/Colab (`analysis_starter.ipynb`).
  - **Membre C** : synthèses comparatives et tableaux récapitulatifs.
  - **Membre D** : traçabilité Git, contrôle des livrables et rédaction du rapport.

## 2. Méthodes d'analyse, paramètres et preuves
- **IHC (`dab_area_pct`)** : quantification sur les séries `IHC_NEG_01..03` (contrôles techniques sans anticorps primaire), `IHC_POS_01..03` et `IHC_TRT_01..03` après déconvolution/seuillage reproductible.
- **IF (`mean_red`)** : mesure de l'intensité du canal rouge sur `IF_NEG_01`, `IF_POS_01` et `IF_TRT_01`.
- **Viabilité (`live_count`, `dead_count`)** : comptage cellulaire sur `VIAB_BEFORE.tif` et `VIAB_AFTER.tif` (surfaces en pixels², sans calibration physique réelle).
- **Preuves archivées** : captures Fiji et exports suivis dans `results/`, dont `results/fiji_results_clean.csv` (16 lignes, point décimal) et les figures dans `results/figures/`.

## 3. Évaluation FAIR, qualité des données et nettoyage
- **Évaluation FAIR / Open Science** : métriques brutes non normalisées, absence de calibration physique, variations de nommage/exports entre laboratoires et fichiers dérivés.
- **Problèmes identifiés** : valeurs manquantes ou non numériques, doublons potentiels, écarts de format et valeur atypique signalée (`140 %` sur `IHC_TRT_03.tif`, hors plage `[0-100 %]`).
- **Décisions et conséquences** : uniformisation des colonnes (`lab`, `image`, `condition`, `metric`, `value`), exclusion des entrées non numériques, filtrage `value >= 0`, déduplication sur `(lab, image, condition, metric)` et conservation manuelle des valeurs inhabituelles pour audit (sans imputation artificielle).

## 4. Comparaison, tableaux, graphiques et limites

### IHC — Surface DAB (`dab_area_pct`)

| Condition | Source | Effectif (n) | Moyenne (%) |
| --- | --- | --- | --- |
| Negative | Raw | 7 | 19.935 |
| Negative | Independent (Fiji) | 3 | 0.001 |
| Positive | Raw | 6 | 35.492 |
| Positive | Independent (Fiji) | 3 | 55.367 |
| Treated | Raw | 6 | 42.608 |
| Treated | Independent (Fiji) | 3 | 30.439 |

### Immunofluorescence (`mean_red`)

| Condition | Raw — Moyenne | Independent (Fiji) — Moyenne |
| --- | --- | --- |
| Negative | 13.782 | 1.578 |
| Positive | 45.015 | 64.045 |
| Treated | 27.400 | 28.813 |

### Viabilité cellulaire (Before / After)

| Source | Condition | Cellules vivantes | Cellules mortes | Viabilité (%) |
| --- | --- | --- | --- | --- |
| Raw | Before | 87.5 | 7.5 | 92.11 % |
| Raw | After | 54.5 | 36.0 | 60.22 % |
| Independent (Fiji) | Before | 29.0 | 28.0 | 50.88 % |
| Independent (Fiji) | After | 5.0 | 56.0 | 8.20 % |

### Graphiques et fichiers de preuve

![Comparaison IHC](results/figures/ihc_comparison.png)
![Comparaison viabilité](results/figures/viability_comparison.png)

- [measurements_clean.csv](results/measurements_clean.csv)
- [fiji_results_clean.csv](results/fiji_results_clean.csv)
- [comparison_all.csv](results/comparison_all.csv)
- [ihc_summary.csv](results/ihc_summary.csv)
- [viability_summary.csv](results/viability_summary.csv)

### Verdict et limites techniques
- **Verdict** : hausse du signal en conditions positive/traitée et baisse de viabilité après traitement visibles, mais les écarts absolus (notamment `IHC_TRT_03.tif` à `140 %` et les écarts de comptage) imposent de vérifier les mesures avant toute validation chiffrée.
- **Limites** : export archivé sous `results/fiji_results_clean.csv`, double extension historique sur deux preuves (`results/ihc_neg_02_proof.jpg.PNG`, `results/ihc_neg_03_proof.jpg.PNG`) conservée pour préserver l'historique Git, et avertissements `LF`/`CRLF` sous Windows.

## 5. Reproduction et assistance IA
- **Reproduction** : ouvrir `analysis_starter.ipynb` dans Google Colab avec les fichiers/preuves attendus et exécuter toutes les cellules dans l'ordre (*Exécution > Tout exécuter*).
- **Assistance IA** : utilisation d'un assistant IA pour la structuration, la mise en forme et la vérification documentaire ; mesures, calculs et décisions validés par le groupe.

## Conclusion
L'analyse par comparaison des données de mesure de laboratoire pour la série de données Northbridge et Westhaven avec le traitement indépendant des données fait sous Fiji confirme qu'une cohérence générale dans les tendances dans les signaux biologiques et observés est maintenue (que ce soit par des marques dans le IHC ou en IF et la diminution de la viabilité cellulaire par traitement). l'importance du processus de nettoyage des données en analyse des données scientifiques ainsi que la traçabilité de git et la validation indépendante pour des analyses des données reproductible et fiable a été montrée