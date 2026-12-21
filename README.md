# Machine Learning Projects

A collection of applied machine learning and data analysis projects covering public health, financial fraud detection, traffic data, and market price comparison. The repository contains Python scripts and Jupyter notebooks developed for exploratory analysis, model experimentation, and practical data-science workflows.

## Projects

### COVID-19 data analysis
- `Covid.ipynb` and `RealCovid.ipynb` contain notebook-based COVID-19 analysis.
- `covidtrain.csv` is included as the dataset for this work.

### Credit card fraud detection
- Python scripts: `CreditCardFraud.py` and `CreditCardFraud3.py`.
- Notebooks: `CreditCardFraud2.ipynb` and `FRAUDCREDITSYSTEM1 (1).ipynb`.
- Some versions expect `creditcard.csv` in a parent directory. This dataset is not included, so provide it and update the input path before running those files.

### Traffic data analysis
- `TrafficData.ipynb` contains the traffic-data analysis.
- It expects `traffic.csv`, which is not included. Add the dataset or update the notebook's input path.

### Market price comparison
- `PriceComparison.ipynb` compares market prices.
- Accompanying spreadsheets: `priceIgbesa.xlsx` and `priceL.xlsx`.

## Technology

- Python and Jupyter Notebook
- pandas and NumPy for data manipulation
- Matplotlib and other visualization libraries where used
- scikit-learn and related machine-learning tools where used
- Excel workbooks for tabular data

Dependencies may vary by notebook or script. Review the imports in the specific file you intend to run.

## Getting started

Clone the repository:

```bash
git clone https://github.com/Biosticianenoch/Machine-Learning.git
cd Machine-Learning
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install common packages for notebook-based analysis:

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the relevant notebook and confirm that its dataset paths point to files available in your environment.

## Data and reproducibility notes

- The repository includes `covidtrain.csv`, `priceIgbesa.xlsx`, and `priceL.xlsx`.
- Some notebooks reference external files (`creditcard.csv` and `traffic.csv`) that are not included in the repository.
- File paths may need to be adjusted for your local environment.
- Reproducibility depends on the input data, preprocessing, package versions, and model settings used in each project.
- These projects are intended for learning, exploration, and demonstration. They are not presented as validated production systems or decision-support tools.

## Author

**Enock Bereka**  
Data Scientist | Epidemiology | Biostatistics | Health Data Science

- GitHub: [Biosticianenoch](https://github.com/Biosticianenoch)
- LinkedIn: [Enock Bereka](https://www.linkedin.com/in/enock-bereka/)
- Website: [DataQuest Solutions](https://dataquestsolutions.co.ke)
