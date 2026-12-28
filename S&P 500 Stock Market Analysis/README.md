# Analyse statistique du S&P 500 (2014-2017)

Projet de data science réalisé dans le cadre de la **Semaine 6 de l'AnalystLab Africa** (Experience Lab Internship Programme, Batch F, Track Data Science). Il étudie cinq actions du S&P 500 sur la période 2014-2017 : rendements, volatilité, tests d'hypothèses, séries temporelles et corrélations, puis traduit les résultats en recommandations pour des questions business.

## Problématique

Sur 2014-2017, les cinq actions étudiées (AAPL, MSFT, AMZN, JPM, XOM) ont-elles offert des couples rendement/risque différents, et leurs mouvements sont-ils liés au volume échangé et entre eux ?

## Données

Fichier `S&P 500 Stock Prices 2014-2017.csv` (non inclus dans ce dépôt) :

- 497 472 lignes, 7 colonnes (`symbol`, `date`, `open`, `high`, `low`, `close`, `volume`) ;
- 505 actions, 1 007 jours de bourse (2 janvier 2014 au 29 décembre 2017) ;
- 11 prix d'ouverture, 8 plus hauts et 8 plus bas manquants, aucun doublon.

Placez le fichier dans le même dossier que le notebook avant de l'exécuter.

## Contenu du projet

| Fichier | Description |
|---|---|
| `Notebook_SP500_FR.ipynb` | Notebook d'analyse complet, en français |
| `Notebook_SP500_EN.ipynb` | Notebook d'analyse complet, en anglais |
| `Rapport_SP500_FR.docx` / `Rapport_SP500_EN.docx` | Rapport en 10 sections, avec le logo et les tableaux de résultats |
| `Rapport_SP500_FR.md` / `Rapport_SP500_EN.md` | Même rapport au format Markdown (à garder avec `logo.png`) |
| `Recommandations_Business_SP500_FR.docx` / `..._EN.docx` | Recommandations pour les questions business (4 pages) |
| `logo.png` | Logo AnalystLab Africa utilisé par les documents |

## Installation et exécution

```bash
pip install numpy pandas scipy statsmodels seaborn matplotlib plotly
```

Ouvrez le notebook avec Jupyter, puis lancez *Kernel > Restart & Run All*. Pour changer les actions étudiées, modifiez `TICKERS` dans la première cellule de code. Pour changer l'action des séries temporelles, modifiez `TS_SYMBOL`.

## Méthodologie

1. **Nettoyage** : conversion des dates, suppression des prix manquants, tri par action puis par date.
2. **Rendements journaliers** : variation en pourcentage du cours de clôture, calculée action par action.
3. **Statistiques descriptives** : moyenne, médiane, écart-type, volatilité annualisée (× √252), asymétrie et kurtosis en excès.
4. **Tests d'hypothèses** (seuil de 5 %) :
   - H1 : rendement moyen nul ? (test t, Wilcoxon, correction de Bonferroni)
   - H2 : lien entre volume et rendement ? (corrélation de Spearman)
   - H3 : distributions identiques ? (Kruskal-Wallis, Levene)
5. **Séries temporelles** : moyennes mobiles, volatilité mobile, test ADF, décomposition, autocorrélation.
6. **Corrélations** : matrices de Pearson et Spearman, corrélation des volatilités mobiles.

## Principaux résultats

- **Rendement et risque** : AMZN a le rendement moyen le plus élevé (0,12 % par jour) et la volatilité la plus forte (29,6 % par an). XOM est la moins volatile (17,9 %) et n'a pas progressé.
- **H1** : significatif au seuil de 5 % pour AMZN et MSFT avec le test t, mais aucune action ne passe la correction de Bonferroni. Résultat fragile.
- **H2** : aucun lien entre volume et sens du mouvement (|ρ| ≤ 0,04), mais un lien fort avec son amplitude (ρ entre 0,44 et 0,51).
- **H3** : pas de différence nette de position centrale (Kruskal-Wallis, p ≈ 0,15), mais des dispersions très différentes (Levene, p ≈ 3·10⁻¹⁶).
- **Séries temporelles** : les prix ne sont pas stationnaires, les rendements le sont, et leurs autocorrélations restent dans le bruit.
- **Corrélations** : modérées et positives (0,23 à 0,50). La plus forte concerne JPM et XOM.

## Limites

- Période de quatre ans, sans crise comparable à 2008.
- Biais de survivant : seules les entreprises présentes en fin de période figurent dans le fichier.
- Ajustement des prix pour les dividendes non confirmé ; coûts de transaction ignorés.
- Tests multiples non corrigés dans toutes les analyses ; p-values indicatives.
- Projet descriptif et inférentiel : aucun modèle prédictif n'a été construit.

## Recommandations

Les recommandations business (dimensionnement des positions selon la volatilité, suivi des corrélations, alerte sur les anomalies de volume, test hors échantillon des règles de tendance) sont détaillées dans `Recommandations_Business_SP500_FR.docx`. Les pistes techniques (correction de Holm, log-rendements, test de Ljung-Box, modèle GARCH, intervalles de confiance des corrélations) sont dans la section 10 du rapport.

> Ces résultats décrivent la période 2014-2017. Ils ne sont pas des prévisions et ne constituent pas un conseil en investissement.