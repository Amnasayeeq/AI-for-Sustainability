# AI-for-Sustainability
End-to-End Data Science Project 
# AI for Sustainability: Predicting a Lifestyle Carbon Footprint

B198 End-to-End Data Science Project, Gisma University of Applied Sciences
Author: [Your name]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/Carbon_Footprint_Project.ipynb)

## Project summary

Many people want to lower their carbon footprint but do not know which habits matter most. This project builds a pipeline that estimates a person's monthly carbon footprint from lifestyle answers (transport, flights, diet, home energy, shopping, waste) and compares simple and flexible models.

**Research question:** Do tree-based models (random forest, gradient boosting) predict an individual's calculated carbon footprint significantly better than a linear regression baseline?

## Important note about the data

The dataset is **synthetic**. The emissions column was calculated by the dataset's creators, it was not measured from real people. The results therefore show how well models reproduce a carbon calculator. They do not show how real people's emissions behave.

## Dataset

- **Name:** Individual Carbon Footprint Calculation
- **Author:** Mesut Duman (Kaggle)
- **URL:** https://www.kaggle.com/datasets/dumanmesut/individual-carbon-footprint-calculation
- **License:** CC0 (public domain)
- **Size:** 10,000 rows, 20 columns, target `CarbonEmission` in kg CO2e per month

## Method

1. **Data checks and cleaning:** no duplicates. A missing `Vehicle Type` means the person has no private vehicle, so it becomes the category `none`. The list-like columns `Recycling` and `Cooking_With` are expanded to 0/1 columns. Text columns are one-hot encoded.
2. **Exploratory analysis:** target distribution and group medians for flights, vehicle type and diet.
3. **Split:** 80% training (8,000 rows) and 20% test (2,000 rows), random seed 42.
4. **Models:** mean predictor (reference), linear regression (baseline), random forest and gradient boosting. The two tree models are tuned with 5-fold cross-validation on the training data only.
5. **Evaluation:** MAE (main metric), RMSE and R² on the test set.
6. **Significance:** paired comparison of each model's errors against linear regression, using a Wilcoxon signed-rank test and a 95% bootstrap interval.
7. **Explanation check:** a linear model with one distance column per vehicle type.
8. **Feature importance:** permutation importance for the best model.
9. **What-if suggestions:** how the model's estimate changes when one habit changes.

## Main results (test set, 2,000 people)

| Model | Test MAE (kg CO2e/month) | R² |
|---|---|---|
| Mean predictor | 777.2 | 0.00 |
| Linear regression (baseline) | 175.2 | 0.93 |
| Random forest | 207.6 | 0.93 |
| **Gradient boosting** | **78.3** | **0.99** |

- Gradient boosting reduced the error against the baseline by 96.9 kg (95% CI 88.9 to 105.0, Wilcoxon p < 0.001).
- Random forest was *worse* than the baseline by 32.4 kg (95% CI -42.2 to -22.3, p < 0.001). Non-linear does not automatically mean better.
- Letting driving distance depend on vehicle type closed about 61% of the gap between linear regression and gradient boosting (MAE 115.7).
- Distance driven and flight frequency were the most important inputs.

The what-if scenarios are responses of a model of a synthetic calculator. They are not measured savings.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── Carbon Emission.csv      # dataset (CC0)
│   └── README.md                # data source notes
├── notebooks/
│   └── Carbon_Footprint_Project.ipynb   # full analysis, run top to bottom
├── src/                         # script version of the pipeline (optional)
│   ├── data.py
│   ├── models.py
│   ├── evaluate.py
│   └── recommend.py
├── tests/
│   └── test_data.py
└── results/                     # saved metrics and figures
```

Keep only the folders you actually uploaded. The notebook is the main deliverable.

## How to run

### Option 1: Google Colab (easiest)
Click the Colab badge above, then choose **Runtime > Run all**. It takes about 3 to 5 minutes. The notebook downloads the dataset from Kaggle. If that fails, it asks you to upload `Carbon Emission.csv`.

### Option 2: Locally
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
pip install -r requirements.txt
jupyter notebook notebooks/Carbon_Footprint_Project.ipynb
```
Start Jupyter from the repository root so the notebook can find `data/Carbon Emission.csv`.

### Script version
```bash
python src/evaluate.py     # metrics, tests, figures
python src/recommend.py    # what-if scenarios
python -m pytest           # data preparation tests
```

## Limitations

- The target is synthetic, so high accuracy is expected and may not carry over to real, measured emissions.
- One train/test split is used, and the bootstrap only captures variation from the choice of test people, not from retraining.
- The tuning grids are small, so a wider search might improve the random forest.
- `Sex` and `Body Type` influence the model but should not be used to give personal advice.

## Report

The written report (PDF, under 3,000 words) is submitted separately on Canvas.

## References

- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5-32. https://doi.org/10.1023/A:1010933404324
- Friedman, J. H. (2001). Greedy function approximation: A gradient boosting machine. *The Annals of Statistics*, 29(5), 1189-1232. https://doi.org/10.1214/aos/1013203451
- Grinsztajn, L., Oyallon, E. and Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? *NeurIPS 2022, Datasets and Benchmarks*. https://arxiv.org/abs/2207.08815
- Ivanova, D. et al. (2020). Quantifying the potential for climate change mitigation of consumption options. *Environmental Research Letters*, 15, 093001. https://doi.org/10.1088/1748-9326/ab8589
- Pedregosa, F. et al. (2011). Scikit-learn: Machine learning in Python. *JMLR*, 12, 2825-2830. https://jmlr.org/papers/v12/pedregosa11a.html
- Wynes, S. and Nicholas, K. A. (2017). The climate mitigation gap: education and government recommendations miss the most effective individual actions. *Environmental Research Letters*, 12, 074024. https://doi.org/10.1088/1748-9326/aa7541

## License

Code: add a license of your choice (for example MIT). Data: CC0, see `data/README.md`.
