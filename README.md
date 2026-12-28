# Examen OSFS CASE 2 | Rapport scientifique et contrôle qualité
**Groupe 27**
| --- | --- |
| Projet | ASTER — Audit d’imagerie du CCR (marqueur EpCAM) |
| Dépôt GitHub | https://github.com/Madoui-Yacine/examen-OSFS-CASE-2- |
| Branche principale | main (branche de travail fusionnée conservée dans l’historique) |
| Notebook principal | analysis_starter.ipynb |
## Résumé :
Dans la présente étude, l’analyse comparative est réalisée entre les mesures expérimentales des données de deux laboratoires différents (Northbridge et Westhaven sous l’appellation des sources Raw) et l’analyse indépendante réalisée avec le logiciel Fiji/ImageJ Independent). Les trois domaines étudiés (l’IHC, immunohistochimie ; l’IF, immunofluorescence, et la viabilité cellulaire avant traitement - après traitement) sont dans un champ scientifique d’apport complémentaire dans le but de vérifier la cohérence des mesures réalisées, le contrôle de qualité des données acquises et l’identification, le cas échéant, des divergences possibles entre les sources de données.
## 1. CASE attribué, objectif scientifique et contributions :
- **CASE attribué :** **CASE 2** (programme ASTER). 
- **Objectif scientifique :** plusieurs laboratoires réalisent leurs propres mesures parallèlement dans des conditions similaires, il faudra vraisemblablement vérifier si leurs résultats sont comparables et cohérents afin de repérer, le cas échéant, la possibilité de divergences dans les méthodes de travail adoptées.
Pour notre étude de recherche, les données acquises dans le laboratoire de Northbridge et l’analyse des données du labo de Westhaven seront confrontées à un traitement Fiji (analyse indépendante)
- **Contributions (identifiants anonymisés) :**
  - **Membre A :** reprise Fiji (IHC, IF, viabilité) et captures de preuves.
  - **Membre B :** nettoyage, normalisation et exécution Python/Colab analysis_starter.ipynb).
  - **Membre C :** synthèses comparatives et tableaux récapitulatifs.
  - **Membre D :** traçabilité Git, contrôle qualité des livrables et rédaction du rapport.
## 2. Arrière-plan et descriptif général :
- **IHC :** comparaison des mesures selon 3 conditions (*Negative*, Positive, Treated).
- **IF :** conservation de l’intensité fluorescente mean_red) entre les sources.
- **Viabilité cellulaire :** le calcul du pourcentage de cellules vivantes par rapport au nombre total de cellules est réalisé avant et après traitement dans les deux cas de situations à partir des cellules comptées dans chaque groupe.
- **Rôle de Fiji :** test de contrôle indépendant pour repérer les incohérences et renforcer la reproductibilité.
## 3. Matériel, méthodes, contrôle qualité et FAIR :
### - Matériel, livrables et fichiers sources préservés :
Les fichiers attendus sont organisés pour faciliter la vérification (aucun rapport Word/PDF supplémentaire dans le dépôt) :
- images/ : 14 images originales inchangées.
- NORTHBRIDGE REPORT.md et WESTHAVEN_MEMO.md : rapports fournis (ainsi que la note interne fictive du dossier initial, hors données sensibles).
- measurements_raw.csv : export brut intact des deux laboratoires.
- fiji_results.csv : 16 lignes renseignées dans la colonne value uniquement (point décimal, identifiants/conditions/métriques conservés).
- analysis_starter.ipynb : notebook complété et exécuté avec sorties visibles.
- .gitignore : exclusion des fichiers non publiables.
- results/ : exports Fiji (dont les 4 tableaux de comptage), preuves visuelles, measurements_clean.csv, comparison_all.csv, ihc_summary.csv, viability_summary.csv et results/fiji_results_clean.csv.
- results/figures/ : ihc_comparison.png et viability_comparison.png.
### - Méthodes, paramètres et preuves :
- **IHC dab_area_pct) :** quantification sur l’intégralité des 9 images IHC_NEG_01..03 : contrôles techniques sans anticorps primaire ; IHC_POS_01..03 : CCR non traité anti-EpCAM ; IHC_TRT_01..03 : CCR traité anti-EpCAM) après déconvolution/seuillage reproductible. Les contrôles négatifs servent à estimer le bruit de fond et les conditions d’interprétation.
- **Mise à l’épreuve d’un choix méthodologique :** sur un champ représentatif, la sensibilité au seuillage/périmètre de mesure explique une part des écarts entre Raw et Independent, particulièrement lorsque les contrôles négatifs ne sont pas soustraits ou qu’un seuil est mal borné.
- **IF mean_red) :** mesure du signal EpCAM (canal rouge, marquage nucléaire en bleu) sur IF_NEG_01, IF_POS_01 et IF_TRT_01.
- **Viabilité live_count, dead_count) :** comptage sur VIAB_BEFORE.tif et VIAB_AFTER.tif (vert = vivantes, rouge = mortes).
### - Évaluation FAIR, insuffisances du dossier et nettoyage :
- **Insuffisances identifiées :** métriques brutes non normalisées, absence de calibration physique, variations de nommage/exports entre laboratoires, fichiers dérivés et valeur atypique 140 % sur IHC_TRT_03.tif, hors plage [0–100 %]).
- **Conséquences et améliorations nécessaires :** risque de sur-interprétation chiffrée et de confusion entre sources ; améliorations : schémas de colonnes uniformisés, métadonnées de calibration, séparation stricte bruts/dérivés et règles .gitignore.
- **Décisions de nettoyage :**
  1. Uniformisation des colonnes vers value, metric, condition, image et lab.
  2. Exclusion des entrées non numériques ; conservation et revue manuelle des valeurs numériques inhabituelles (aucune donnée manquante inventée ni supprimée automatiquement).
  3. Déduplication sur (lab, image, condition, metric).
  4. Export nettoyé dans results/measurements_clean.csv et regroupement dans results/comparison_all.csv (effectifs avant/après nettoyage tracés dans le notebook).
### - Contrôle qualité :
Vérification de la structure des colonnes, de l’absence d’invalides/doublons selon la clé, de l’attribution aux sources et de la cohérence de comparison_all.csv.
## 4. Résultats :
### 4.1. Immunohistochimie (IHC) :
#### - Tableaux récapitulatifs des résultats IHC :
**A. Surface DAB (%) — dab_area_pct :**
| Condition | Source | Effectif (n) | Moyenne (%) |
| --- | --- | --- | --- |
| Negative | Raw | 7 | 19.935 |
| Negative | Independent (Fiji) | 3 | 0.001 |
| Positive | Raw | 6 | 35.492 |
| Positive | Independent (Fiji) | 3 | 55.367 |
| Treated | Raw | 6 | 42.608 |
| Treated | Independent (Fiji) | 3 | 30.439 |

**B. Intensité moyenne rouge — mean_red :**
| Condition | Source | Effectif (n) | Moyenne |
| --- | --- | --- | --- |
| Negative | Raw | 2 | 13.782 |
| Negative | Independent (Fiji) | 1 | 1.578 |
| Positive | Raw | 2 | 45.015 |
| Positive | Independent (Fiji) | 1 | 64.045 |
| Treated | Raw | 2 | 27.400 |
| Treated | Independent (Fiji) | 1 | 28.813 |
#### - Variation associée au traitement et observations :
![Comparaison IHC](results/figures/ihc_comparison.png)
Figure 1 : Comparaison graphique des résultats IHC entre les laboratoires (Raw) et la référence indépendante (Fiji).

Par rapport à la condition Positive, le passage à Treated correspond à une variation de dab_area_pct de +7.116 points 35.492 % → 42.608 %) pour Raw et de -24.928 points 55.367 % → 30.439 %) pour Independent, et de mean_red de -17.615 45.015 → 27.400) pour Raw et de -35.232 64.045 → 28.813) pour Independent. Dans comparison_all.csv, Northbridge est proche de Fiji, alors que Westhaven présente des écarts notables (marquage plus élevé en Negative et Treated, plus bas en Positive), avec l’anomalie à 140 % sur IHC_TRT_03.tif.
### 4.2. Immunofluorescence (IF) :
| Condition | Raw — Moyenne mean_red) | Independent (Fiji) — Moyenne mean_red) |
| --- | --- | --- |
| Negative | 13.782 | 1.578 |
| Positive | 45.015 | 64.045 |
| Treated | 27.400 | 28.813 |

L’immunofluorescence présente un léger signal en Negative, un fort signal en Positive et un signal moyen en Treated (variation Positive → Treated : -17.615 pour Raw, -35.232 pour Independent), en cohérence qualitative avec l’IHC.
### 4.3. Viabilité cellulaire (Before/After) :
**A. Comptages cellulaires moyens :**
| Source | Condition | Cellules vivantes | Cellules mortes |
| --- | --- | --- | --- |
| Raw | Before | 87.5 | 7.5 |
| Raw | After | 54.5 | 36.0 |
| Independent (Fiji) | Before | 29.0 | 28.0 |
| Independent (Fiji) | After | 5.0 | 56.0 |

**B. Pourcentage de viabilité cellulaire :**
| Source | Before (%) | After (%) |
| --- | --- | --- |
| Raw | 92.11 % | 60.22 % |
| Independent (Fiji) | 50.88 % | 8.20 % |
#### - Comparaison graphique et observation :
![Comparaison viabilité](results/figures/viability_comparison.png)
Figure 3 : Comparaison du pourcentage de viabilité cellulaire avant et après traitement (Raw et Independent (Fiji)).
Les deux sources indiquent une baisse du taux de viabilité après traitement -31.89 points pour Raw, -42.68 points pour Independent), plus marquée dans l’analyse indépendante.
## 5. Discussion, limites techniques, reproduction et assistance IA :
- **Verdict scientifique :** les tendances qualitatives sont globalement conservées, mais les écarts absolus (anomalie à 140 % sur IHC_TRT_03.tif, différences de comptage cellulaire et variations d’effectifs) interdisent de valider sans réserve les affirmations chiffrées des laboratoires.
- **Limites de l’étude :** simulations pédagogiques (pas d’acquisitions biologiques indépendantes), absence de calibration physique, export indépendant archivé sous results/fiji_results_clean.csv, doubles extensions historiques sur results/ihc_neg_02_proof.jpg.PNG et results/ihc_neg_03_proof.jpg.PNG, et absence de tests statistiques avancés (non exigés).
- **Reproduction et liens relatifs :** ouvrir analysis_starter.ipynb dans Google Colab avec les fichiers du dépôt et exécuter toutes les cellules dans l’ordre :
  - [measurements_clean.csv](results/measurements_clean.csv)
  - [fiji_results_clean.csv](results/fiji_results_clean.csv)
  - [comparison_all.csv](results/comparison_all.csv)
  - [ihc_summary.csv](results/ihc_summary.csv)
  - [viability_summary.csv](results/viability_summary.csv)
  - [ihc_comparison.png](results/figures/ihc_comparison.png)
  - [viability_comparison.png](results/figures/viability_comparison.png)
- **Responsabilité académique et assistance IA :** utilisation d’un assistant IA pour la structuration, la mise en forme et la vérification documentaire ; mesures, calculs, paramètres et conclusions restent sous la responsabilité du groupe.
### - Conclusion :
L’analyse par comparaison des données de mesure de laboratoire pour la série de données Northbridge et Westhaven avec le traitement indépendant des données fait sous Fiji confirme qu’une cohérence générale dans les tendances dans les signaux biologiques et observés est maintenue (que ce soit par des marques dans le IHC ou en IF et la diminution de la viabilité cellulaire par traitement).  l’importance du processus de nettoyage des données en analyse des données scientifiques ainsi que la traçabilité de git et la validation indépendante pour des analyses des données reproductible et fiable a été montrée.