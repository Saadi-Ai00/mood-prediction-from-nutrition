# Mood Prediction from Nutrition Data

Data science project for predicting mood categories from nutrition and body-profile data using exploratory analysis and CatBoost classification.

## Overview

This project analyzes a nutrition dataset referenced as `nutrition_labels (1) (1).csv`, cleans nutrient fields, encodes mood labels, trains a CatBoost multi-class classifier, and reports cross-validation metrics. The repository includes a Jupyter notebook and a LaTeX report with generated figures.

The source dataset referenced by the notebook is not included in the repository. The notebook expects the CSV file to be placed at the project root using the exact filename referenced in the notebook.

## Features

- Nutrition data cleaning for gram-based nutrient columns
- Mood label encoding
- CatBoost multi-class classification
- Stratified 5-fold cross-validation
- Accuracy, precision, recall, and F1-score reporting
- Confusion matrix visualization
- LaTeX project report with figures and bibliography

## Technologies Used

- Python
- Jupyter Notebook
- pandas, NumPy
- Matplotlib
- scikit-learn
- CatBoost
- LaTeX

## Project Structure

```text
.
├── code_commanders.ipynb
├── code_commanders/
│   ├── main.tex
│   ├── body.tex
│   ├── Packages.tex
│   ├── CodeSettings.tex
│   ├── OtherSettings.tex
│   ├── TheReport.tex
│   ├── TitleAndTeam.tex
│   ├── references.bib
│   ├── main.pdf
│   └── *.png
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   └── ci.yml
│   └── pull_request_template.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── RELEASE_NOTES.md
├── REPOSITORY_INFO.md
├── requirements.txt
└── SECURITY.md
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Requirements

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab
- A local copy of `nutrition_labels (1) (1).csv`
- A LaTeX distribution if rebuilding the report PDF

## How to Run

1. Place `nutrition_labels (1) (1).csv` in the project root.
2. Open the notebook:

```bash
jupyter notebook code_commanders.ipynb
```

3. Run the notebook cells from top to bottom.

To rebuild the report:

```bash
cd code_commanders
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Usage

Use the notebook to reproduce the CatBoost mood classification results and the LaTeX report to review the analysis narrative, figures, and conclusions.

## Example Output

The notebook reports mean cross-validation performance:

```text
Accuracy : 0.9681
Precision: 0.9203
Recall   : 0.9703
F1-Score : 0.9421
```

## Screenshots

Screenshots are unavailable. Existing report figures are stored in `code_commanders/`.

## Future Improvements

- Add the dataset source instructions and checksum
- Parameterize the CSV filename
- Split notebook logic into reusable Python modules
- Add tests for cleaning and label encoding
- Store generated figures in a dedicated `figures/` directory

## Author

Code Commanders: Yousef Abdelqader, Ahmad Al Tarawneh, Yousef Naser, and Dalaa Darwish.

## License

MIT License.
