## Project Summary

The Price Engine Analysis notebook provides a complete workflow for analyzing logistics and transportation pricing data. Its overall purpose is to help users understand how various factors—such as distance, product type, account, and time—affect transport prices, and to build predictive models for price estimation.

### Detailed Workflow

**1. Data Loading and Cleaning**
- Loads raw CSV data containing logistics transactions.
- Standardizes postal codes to a consistent 5-digit format.
- Converts German price formats (e.g., "1.195,50") to standard floating-point numbers.
- Removes incomplete records and filters out low-value transactions to ensure data quality.

**2. Automated Translation**
- Translates key text fields (product names, departure/receiving days) from German to English using the `deep-translator` library.
- Caches translations to avoid redundant API calls and speed up future runs.

**3. Feature Engineering**
- Extracts temporal features such as the year from order dates.
- Encodes categorical variables (Account ID, Product Code) into numerical form for analysis and modeling.
- Prepares location data for geospatial analysis.

**4. Distance and Duration Calculation**
- Integrates with the Google Maps API to calculate real-world distances and travel durations between departure and receiving locations.
- Handles API errors and logs failed requests for transparency.
- Adds calculated distance and duration as new features to the dataset.

**5. Statistical Analysis and Visualization**
- Explores relationships between price and other features using scatterplots, boxplots, and heatmaps.
- Analyzes price distributions by year, account, and product.
- Computes feature correlations to identify which factors most strongly influence price.

**6. Machine Learning Modeling**
- Trains a linear regression model to predict price based on distance.
- Evaluates model performance using R² score and visualizes predictions versus actual prices.
- Provides a reusable function for price prediction given any distance.

**7. Summary and Insights**
- Outputs key statistics, such as average price per kilometer, strongest feature correlations, and dataset summaries.
- Presents findings in a clear, business-friendly format for stakeholders.

### Overall Purpose
The notebook is designed to empower logistics analysts and data scientists to clean, enrich, and model pricing data, enabling data-driven decision-making and more accurate price estimation for transportation services. It demonstrates best practices in data preprocessing, feature engineering, geospatial analysis, and machine learning, all within a reproducible and well-documented workflow.

### How to Run
1. Install required Python packages: 
```
pip install pandas numpy matplotlib seaborn scikit-learn tqdm deep-translator googlemaps
```
2. Place your raw CSV data in the data directory.
3. Add your Google Maps API key in the notebook if you want to run distance calculations.
