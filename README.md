# Urban Land Surface Temperature Prediction – Hyderabad

![Python](https://img.shields.io/badge/Python-3-blue) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green) ![Google Colab](https://img.shields.io/badge/Google-Colab-orange)

## Project Overview

This project explores urban surface heating in Hyderabad using satellite-derived environmental indices and machine learning. It investigates how vegetation, built-up areas and water-related surface characteristics are associated with Land Surface Temperature (LST), and compares regression models to estimate temperature at sampled locations.

The project was developed as part of the **Essentials of Data Science (CS5113)** course at Mahindra University.

## Objectives

- Analyze the distribution and spatial variation of land surface temperature.
- Investigate relationships between NDVI, NDBI, NDWI and temperature.
- Perform statistical hypothesis testing and compare vegetation groups.
- Train and evaluate three machine learning regression models.
- Identify important predictors through feature importance and ablation studies.
- Evaluate model performance on geographically separated locations.

## Dataset

The 2024 Hyderabad dataset contains **5,000 observations and 6 numerical attributes**, with no missing values or duplicate rows.

| Attribute | Description | Role |
| --- | --- | --- |
| latitude | Latitude in degrees | Spatial grouping |
| longitude | Longitude in degrees | Spatial grouping |
| NDVI | Normalized Difference Vegetation Index | Input feature |
| NDBI | Normalized Difference Built-up Index | Input feature |
| NDWI | Normalized Difference Water Index | Input feature |
| LST_C | Land Surface Temperature (°C) | Target variable |

The project code describes the dataset as Landsat 8 satellite data. Original acquisition dates, sampling and preprocessing details are not documented in the supplied materials.

## Technologies Used

- Python and Google Colab
- Pandas and NumPy – data analysis
- Matplotlib and Seaborn – visualization
- SciPy – statistical hypothesis testing
- Scikit-learn – machine learning and evaluation

## Project Workflow

```mermaid
flowchart TD
    A[Dataset loading] --> B[Data quality checks]
    B --> C[Exploratory data analysis]
    C --> D[Statistical hypothesis testing]
    D --> E[80:20 train-test split]
    E --> F[Regression model training]
    F --> G[Performance evaluation]
    G --> H[Feature importance and ablation]
    H --> I[Spatial validation and error analysis]
```

## Methodology

1. **Data exploration:** Descriptive statistics, temperature histogram, spatial scatter plot, correlation heatmap and regression plots.
2. **Statistical analysis:** Pearson correlation tests and Welch's independent-samples t-test comparing the lowest and highest NDVI quartiles, using a significance level of 0.05.
3. **Model training:** Train on 4,000 observations and test on 1,000 observations using a random seed of 42.
4. **Model evaluation:** Compare MAE, RMSE and R² across all three models.
5. **Feature analysis:** Examine Gradient Boosting feature importance and retrain after removing one feature at a time.
6. **Spatial validation:** Use GroupShuffleSplit with 0.03-degree geographic blocks, holding out 20% of the blocks.

## Machine Learning Models

- **Linear Regression:** Baseline model that estimates temperature using a linear combination of the three environmental indices.
- **Random Forest Regressor:** Ensemble of 100 decision trees that captures nonlinear relationships.
- **Gradient Boosting Regressor:** Sequential tree-based ensemble that improves predictions by correcting previous errors.

## Results

### Model Performance (Random Test Split)

| Model | MAE (°C) ↓ | RMSE (°C) ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| Linear Regression | 1.346 | 1.728 | 0.555 |
| Random Forest | 1.333 | 1.723 | 0.558 |
| **Gradient Boosting** | **1.254** | **1.641** | **0.599** |

Gradient Boosting performed best among the tested models, explaining approximately 59.9% of the temperature variation in the random test set.

### Correlation Analysis

| Index | Pearson correlation with LST |
| --- | ---: |
| NDVI | -0.1383 |
| NDBI | 0.7169 |
| NDWI | -0.1172 |

NDBI showed the strongest positive association with temperature. The high-vegetation group was 0.69°C cooler on average than the low-vegetation group.

### Feature Importance

| Feature | Gradient Boosting importance |
| --- | ---: |
| NDBI | 73.3% |
| NDWI | 16.2% |
| NDVI | 10.5% |

### Ablation Study

| Features used | R² | RMSE (°C) |
| --- | ---: | ---: |
| All three | 0.599 | 1.641 |
| Without NDVI | 0.550 | 1.738 |
| Without NDBI | 0.528 | 1.779 |
| Without NDWI | 0.562 | 1.714 |

Removing NDBI caused the largest reduction in R², supporting its predictive importance.

### Spatial Validation

| Evaluation | MAE (°C) | RMSE (°C) | R² |
| --- | ---: | ---: | ---: |
| Random split | 1.254 | 1.641 | 0.599 |
| Spatial split | 1.195 | 1.533 | 0.626 |

The spatial test used 970 observations from held-out geographic blocks. These results are promising, but a single split does not establish generalization across all locations.

## Visualizations

The Python script generates temperature distribution plots, spatial temperature plots, correlation heatmaps, environmental index regression plots, vegetation comparison boxplots, model comparison charts, feature importance charts, actual-versus-predicted plots and spatial residual histograms.

## Repository Structure

Suggested layout (rename uploaded files as shown):

```text
Hyderabad-Urban-Heat-Prediction/
├── README.md
├── kaanyarasi_eds_project.py
├── Hyderabad_Urban_Heat_2024.csv
└── Hyderabad_Urban_Heat_Project_Report.pdf
```

## How to Run

### Using Google Colab (Recommended)

1. Download the Python script and CSV from the repository.
2. Open [Google Colab](https://colab.research.google.com/) and create a notebook.
3. Upload both files using the Files panel. Ensure their names match the repository structure above; the script expects `/content/Hyderabad_Urban_Heat_2024.csv`.
4. Install dependencies in a notebook cell if needed:

   ```python
   !pip install pandas numpy 'matplotlib>=3.9' seaborn scipy scikit-learn
   ```

5. Execute the script in a notebook cell:

   ```python
   %run /content/kaanyarasi_eds_project.py
   ```

The script displays statistical results, model evaluation metrics and visualizations. The original script is Colab-specific and requires changes to its import and dataset path for standalone local execution.

## Limitations and Future Scope

- LST measures surface temperature, not air temperature or urban–rural heat island intensity.
- Correlation and feature importance do not establish causation.
- Spatial dependence may affect statistical significance tests.
- Document dataset provenance and preprocessing, and verify redistribution permissions.
- Incorporate additional environmental and meteorological features.
- Explore hyperparameter tuning, repeated spatial validation and independent datasets from other periods.

## Conclusion

The study demonstrates the potential of environmental indices for estimating land surface temperature in Hyderabad. NDBI emerged as the strongest predictor, and Gradient Boosting achieved the best random-split performance among the three models. The findings may support further research into urban heating and sustainable urban planning.

## Team Members

- Ch Kaartheeka
- Deeksha Nemivant
- Alluri Divya
- Banala Shriya

**Course:** Essentials of Data Science (CS5113)  
**Institution:** Mahindra University  
**Program:** M.Tech – Artificial Intelligence & Data Science  
**Academic Year:** 2026–27  
**Faculty Guide:** Dr. Nidhi Goyal

## Acknowledgments

We thank our course instructor for guidance throughout this academic project and acknowledge the open-source Python libraries used in the analysis.
