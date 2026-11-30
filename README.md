# Urban Land Surface Temperature Prediction – Hyderabad

## Project Overview

Hyderabad has experienced rapid urban development over the years, which can influence surface temperatures across the city. Through this project, we wanted to understand how vegetation, built-up areas and water-related surface characteristics affect Land Surface Temperature (LST).

We used satellite-derived environmental indices and machine learning techniques to analyze temperature patterns and predict surface temperatures across different locations in Hyderabad. We also compared three machine learning models to identify which model performs better.

This project was carried out as part of the **Essentials of Data Science (CS5113)** course at Mahindra University.

## Objectives

- Understand the distribution of surface temperatures across Hyderabad.
- Study the relationship between NDVI, NDBI, NDWI and LST.
- Perform statistical hypothesis testing to understand the effect of vegetation on temperature.
- Build and compare different machine learning regression models.
- Identify the most important features contributing to temperature prediction.
- Evaluate model performance on different geographical locations.

## Dataset

The dataset used in this project contains 5,000 observations collected for Hyderabad in 2024. It consists of six numerical attributes with no missing values or duplicate records.

| Attribute | Description |
|---|---|
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |
| NDVI | Normalized Difference Vegetation Index |
| NDBI | Normalized Difference Built-up Index |
| NDWI | Normalized Difference Water Index |
| LST_C | Land Surface Temperature in °C |

NDVI, NDBI and NDWI are used as input features, while LST_C is the target variable.

Latitude and longitude are used for spatial analysis and validation.

The dataset is described as Landsat 8 satellite data in the project code. However, the original data collection and preprocessing details are not documented.

## Technologies Used

- **Python** – Programming language
- **Google Colab** – Development environment
- **Pandas and NumPy** – Data processing and analysis
- **Matplotlib and Seaborn** – Data visualization
- **SciPy** – Statistical analysis and hypothesis testing
- **Scikit-learn** – Machine learning model development and evaluation

## Project Workflow

1. Load the dataset.
2. Check for missing values and duplicate records.
3. Perform exploratory data analysis.
4. Analyze correlations and perform hypothesis testing.
5. Split the dataset into training and testing sets.
6. Train machine learning models.
7. Evaluate and compare model performance.
8. Perform feature importance and ablation analysis.
9. Conduct spatial validation and error analysis.

## Methodology

### 1. Exploratory Data Analysis (EDA)

We first explored the dataset to understand temperature distribution, feature relationships and geographical variations.

Different visualizations, such as histograms, scatter plots, correlation heatmaps and regression plots, were used to better understand the data.

### 2. Statistical Analysis

We performed Pearson correlation analysis to understand the relationship between environmental indices and surface temperature.

Welch's independent-samples t-test was used to compare temperatures between areas with low and high vegetation.

A significance level of 0.05 was considered for hypothesis testing.

### 3. Model Training

The dataset was divided into training and testing sets using an 80:20 ratio.

- Training data: 4,000 observations
- Testing data: 1,000 observations
- Random state: 42

Three regression models were trained using NDVI, NDBI and NDWI as input features.

### 4. Model Evaluation

The models were evaluated using the following performance metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 5. Feature Importance and Ablation Study

Feature importance was used to understand which environmental index contributed the most to temperature prediction.

We also removed one feature at a time and retrained the model to observe how its performance changed.

### 6. Spatial Validation

To evaluate how well the model performs on different geographical locations, we divided the study area into geographic blocks of 0.03 degrees.

GroupShuffleSplit was used to separate the training and testing regions by holding out 20% of the geographic blocks.

## Machine Learning Models

### Linear Regression

Linear Regression was used as a baseline model to understand the linear relationship between environmental indices and surface temperature.

### Random Forest Regressor

Random Forest combines multiple decision trees to make predictions. We used 100 decision trees to capture nonlinear relationships between the input features and temperature.

### Gradient Boosting Regressor

Gradient Boosting builds models sequentially, where each new model tries to correct the errors made by previous models.

Among the three models, Gradient Boosting gave the best performance on the random test dataset.

## Results

### Model Performance

| Model | MAE (°C) | RMSE (°C) | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.346 | 1.728 | 0.555 |
| Random Forest | 1.333 | 1.723 | 0.558 |
| **Gradient Boosting** | **1.254** | **1.641** | **0.599** |

Gradient Boosting performed better than the other two models, with the lowest prediction error and the highest R² score.

The model explained approximately 59.9% of the temperature variation in the random test dataset.

### Correlation Analysis

| Feature | Correlation with LST |
|---|---:|
| NDVI | -0.1383 |
| NDBI | 0.7169 |
| NDWI | -0.1172 |

From the correlation analysis, we observed that:

- NDBI has a strong positive relationship with surface temperature.
- NDVI has a weak negative relationship with temperature.
- NDWI also has a weak negative relationship with temperature.
- Areas with high vegetation were approximately 0.69°C cooler than areas with low vegetation, on average.

These observations suggest that built-up areas tend to have higher surface temperatures, while vegetation is associated with lower temperatures.

### Feature Importance

| Feature | Importance |
|---|---:|
| NDBI | 73.3% |
| NDWI | 16.2% |
| NDVI | 10.5% |

NDBI was identified as the most important feature in the Gradient Boosting model.

### Ablation Study

| Features Used | R² Score | RMSE (°C) |
|---|---:|---:|
| All Features | 0.599 | 1.641 |
| Without NDVI | 0.550 | 1.738 |
| Without NDBI | 0.528 | 1.779 |
| Without NDWI | 0.562 | 1.714 |

Removing NDBI resulted in the largest decrease in model performance. This further supports the importance of NDBI in predicting surface temperature.

### Spatial Validation Results

| Evaluation Method | MAE (°C) | RMSE (°C) | R² Score |
|---|---:|---:|---:|
| Random Split | 1.254 | 1.641 | 0.599 |
| Spatial Split | 1.195 | 1.533 | 0.626 |

The spatial validation was performed using 970 test observations from held-out geographical blocks.

The model showed promising results on these locations. However, additional spatial validation is required to understand its performance across different regions.

## Visualizations

The project includes the following visualizations:

- Land Surface Temperature distribution
- Geographical temperature distribution
- Correlation heatmap
- NDVI vs LST
- NDBI vs LST
- NDWI vs LST
- Vegetation comparison boxplot
- Machine learning model comparison
- Feature importance
- Actual vs predicted temperature
- Spatial residual distribution

## Repository Structure

    Hyderabad-Urban-Heat-Prediction/
    │
    ├── README.md
    ├── kaanyarasi_eds_project.py
    ├── Hyderabad_Urban_Heat_2024.csv
    └── Hyderabad_Urban_Heat_Project_Report.pdf

## How to Run the Project

### Using Google Colab

1. Download the Python file and dataset from this repository.

2. Open [Google Colab](https://colab.research.google.com/).

3. Create a new notebook and upload the Python file and CSV dataset.

4. Make sure the dataset is available at:

       /content/Hyderabad_Urban_Heat_2024.csv

5. Install the required libraries if necessary:

       !pip install pandas numpy "matplotlib>=3.9" seaborn scipy scikit-learn

6. Run the Python script:

       %run /content/kaanyarasi_eds_project.py

After execution, the statistical analysis, visualizations and machine learning results will be displayed.

The current implementation is designed for Google Colab. Minor changes to imports and file paths are required to run it locally.

## Key Findings

- Built-up areas showed a stronger relationship with surface temperature than the other environmental indices.
- Areas with more vegetation had lower average surface temperatures.
- Gradient Boosting performed better than Linear Regression and Random Forest.
- NDBI was the most important feature for temperature prediction.
- Spatial validation showed promising results on held-out geographical locations.

## Limitations

- The project considers only three environmental indices for temperature prediction.
- Land Surface Temperature is different from air temperature.
- Correlation does not necessarily indicate causation.
- Spatial dependence may influence statistical test results.
- The model was evaluated using a single spatial split.
- Detailed information about the original dataset collection and preprocessing is unavailable.

## Future Scope

- Include additional features such as rainfall, humidity, elevation and population density.
- Use larger datasets covering different years and seasons.
- Explore advanced machine learning and deep learning models.
- Improve model performance through hyperparameter tuning.
- Perform repeated spatial validation.
- Develop an interactive dashboard for visualizing urban temperature patterns.
- Document dataset sources and verify data redistribution permissions.

## Conclusion

Through this project, we gained a better understanding of how vegetation, built-up areas and water-related surface characteristics are associated with land surface temperature in Hyderabad.

Among the three models, Gradient Boosting achieved the best performance, while NDBI was found to be the most important predictor.

This project helped us apply data analysis, statistical testing, machine learning and spatial validation techniques to a real-world environmental problem. The findings can be useful for further studies related to urban heating, environmental monitoring and sustainable city planning.

## Team Members

- Ch Kaartheeka
- Deeksha Nemivant
- Alluri Divya
- Banala Shriya

 M.Tech – Artificial Intelligence & Data Science

