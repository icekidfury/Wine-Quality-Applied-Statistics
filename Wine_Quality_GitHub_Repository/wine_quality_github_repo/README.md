# Wine Quality Applied Statistics — CMP7205

Reproducible Python analysis for the project **A Comparative Statistical Investigation of Physicochemical Properties and Wine Quality**.

## Run in Google Colab
1. Upload this repository to your GitHub account.
2. Open `Wine_Quality_Applied_Statistics.ipynb` on GitHub.
3. Select **Open in Colab** (or use Colab's GitHub tab and paste the notebook URL).
4. In Colab, run **Runtime → Run all**. The notebook installs its Python packages and reads the two CSV files from `data/`.
5. After it finishes, download the `outputs/` folder from the Colab session or commit the generated results/figures back to GitHub if you want to preserve them.

## Run locally
```bash
python -m pip install -r requirements.txt
jupyter notebook Wine_Quality_Applied_Statistics.ipynb
```

## Repository structure
- `Wine_Quality_Applied_Statistics.ipynb` — complete Colab/Jupyter notebook.
- `data/winequality-red.csv` — red wine observations.
- `data/winequality-white.csv` — white wine observations.
- `data/winequality.names` — dataset documentation.
- `outputs/` — generated statistical tables and figures (created when the notebook runs).

## Dataset source
Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009) ‘Modeling wine preferences by data mining from physicochemical properties’, *Decision Support Systems*, 47(4), pp. 547–553. DOI: https://doi.org/10.1016/j.dss.2009.05.016. Dataset page: https://archive.ics.uci.edu/dataset/186/wine+quality.

## Research questions and methods
1. Red vs white mean quality — Welch independent-samples t-test.
2. Alcohol and quality association — Spearman rank correlation, stratified by wine type.
3. Alcohol, volatile acidity and sulphates jointly associated with quality — multiple OLS regression, stratified by wine type, with HC3 robust standard errors and diagnostics.
4. Residual sugar across quality groups — Kruskal–Wallis, stratified by wine type, with Dunn/Holm post-hoc comparisons.

## Important methodological note
The main analyses retain all supplied observations. Exact repeated rows are reported and investigated through a separate deduplication sensitivity analysis; they are not automatically discarded because identical recorded measurements do not prove an erroneous duplicate. Associations are not interpreted causally. Quality is an ordinal score, so OLS is treated as an interpretable approximation rather than an ordinal-response model.

## Academic integrity
Review, run and understand the notebook yourself. Verify that the generated numerical results match the final report, and disclose AI assistance in accordance with the CMP7205 assessment brief.
