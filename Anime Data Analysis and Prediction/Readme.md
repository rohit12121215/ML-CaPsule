## Title: Anime Data Analysis and Prediction

This project lives in **[ML-CaPsule](https://github.com/Niketkumardheeryan/ML-CaPsule)**. Image links below use **paths relative to this folder**, so they resolve correctly on **your fork** as well as on the upstream repo when you view the file on GitHub.

## Goal: To analyze the Anime Dataset using Exploratory Data Analysis using several parameters and then try to make predictions

## Dataset link:
https://www.kaggle.com/datasets/ayush4807/aad-dataset

## Techniques used:
1. Data Filtering
2. Data Preprocessing
3. Data Extraction
4. Data visualization
5. Data Modelling
6. Pickling the model

## Libraries used:
1. Pandas
2. Pandas profiling (optional / referenced in older flows)
3. Numpy
4. Matplotlib
5. Seaborn
6. Scikit-learn
7. Pickle

## Data visuals created:
1. Histogram
2. Box plot
3. Scatter Plot
4. Bar plot
5. Heatmap
6. Pairplot
7. **Enhanced EDA:** rating/duration histograms, rating-by-year boxplot, top-genre bar chart

## Machine Learning Models used:
1. Linear Regression
2. Ridge regression (L2 regularization)
3. Decision Tree Regressor (depth / leaf constraints to reduce overfitting)
4. Random Forest Regressor (regularized settings)

## Evaluation metrics used:
1. Root Mean Squared error
2. Mean Squared error
3. R2 score (train, test, and **5-fold cross-validation**)
4. Mean Absolute Error
5. Residual histograms (`histplot`) for error shape

## Visuals

Images are stored under `Anime Data Analysis and Prediction/Images/` in this repository.

<img src="./Images/Box%20plot%20pr%20year.png" alt="Box plot by year"/>
<img src="./Images/Heatmap.png" alt="Heatmap"/>
<img src="./Images/Histograms.png" alt="Histograms"/>
<img src="./Images/Normal%20Distributions.png" alt="Normal distributions"/>
<img src="./Images/Pairplot.png" alt="Pairplot"/>

## Conclusion

We predict **Rating** (0–10 scale) from **Year**, **Duration**, and **genre** features. The modeling slice includes genres such as **Animation, Action, Comedy**, **Animation, Adventure, Drama**, and **Animation, Comedy, Fantasy** (see the notebook).

Regression is appropriate because the target is continuous.

**Important:** A **default decision tree** on a small subset (~250 rows) can **overfit** (high training R² but **negative test R²**). The updated notebook compares **train vs test R²**, reports **5-fold CV R²**, and uses **Ridge** plus **regularized** tree and forest settings. Choose the model by **test/CV performance**, not training score alone.

The serialized model from the notebook is **`anime_rating_model.pkl`** (regularized Random Forest in the final training cell).

## Authors

- Created by [@Priyankesh](https://github.com/priyankeshh), GSSoC 2024
