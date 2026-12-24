## Résultats d'analyse

Nettoyage de `fiji_results.csv` (correction du séparateur `;;`) et fusion avec `measurements_raw.csv` via `analysis_starter.ipynb` dans Google Colab.

### Tableaux (`results/`)
- `fiji_results_clean.csv` : données FIJI nettoyées (métriques `dab_area_pct`, `mean_red`, `live_count`, `dead_count`).
- `measurements_clean.csv` : jeu de données fusionné et filtré.
- `comparison_all.csv` : statistiques descriptives complètes par métrique, condition et source.
- `ihc_summary.csv` : synthèse IHC (`dab_area_pct`, `mean_red`).
- `viability_summary.csv` : synthèse viabilité cellulaire (`live_count`, `dead_count`).

### Figures (`results/figures/`)
- `ihc_comparison.png` : comparaison des métriques IHC.
- `viability_comparison.png` : comparaison des métriques de viabilité.