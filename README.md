# Titanic Dataset Exploratory Data Analysis

This project explores the Kaggle Titanic passenger dataset using a Jupyter notebook. It summarizes the data and visualizes distributions, relationships, patterns, trends, and anomalies. The notebook currently performs exploratory data analysis only; it does not train or evaluate a prediction model.

## Project files

- `main.ipynb` - loads the dataset and performs the exploratory analysis.
- `Titanic-Dataset.csv` - Titanic passenger data used by the notebook.
- `README.md` - setup and usage information.

## Requirements

- Python 3.11 or later
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

Install the dependencies with:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Setup and run

1. Keep `main.ipynb` and `Titanic-Dataset.csv` in the same directory.
2. Before running the notebook, update the data-loading cell to use the local dataset path:

   ```python
   df = pd.read_csv("Titanic-Dataset.csv")
   ```

   The current notebook contains a machine-specific absolute path for a copy of the dataset in another task directory.

3. Start Jupyter from the project directory:

   ```bash
   jupyter notebook main.ipynb
   ```

4. Run the cells from top to bottom.

## Exploratory analysis

The notebook includes:

- Dataset shape and column information
- Summary statistics for passenger attributes
- Median, mode, and standard-deviation calculations
- Histograms and boxplots for numerical variables
- A pairplot and correlation matrix for `Survived`, `Pclass`, `Age`, `SibSp`, `Parch`, and `Fare`
- Distribution plots for survival status, passenger class, age, siblings/spouses, parents/children, and fare
- Observations about skew, common passenger characteristics, and likely data biases
