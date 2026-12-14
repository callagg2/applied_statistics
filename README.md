
# Analysis of Petal Measurements in Fisher's Iris Dataset


## Executive Summary
This repository contains my project submission for the Applied Statistics module.<br><br>
The project examines whether Iris setosa, Iris versicolor, and Iris virginica in Fisher's famous Iris dataset (1936) have similar petal lengths across the three species, and similarly consistent petal widths across the three species – testing whether statistically significant differences exist between the species for petal length, and separately for petal width.

The project analyses whether statistically significant differences exist between the petal lengths and petal widths of the three Iris species (setosa, versicolor, and virginica) in Fisher's famous Iris dataset (1936).<br>
<br>
The project is implemented within a single Jupyter notebook and is structured around four distinct problems:<br>

 - <strong>Exploratory data analysis</strong> – Exploring the distribution of petal length using histograms and superimposed normal curves to assess normality.
 - <strong>Data visualisation</strong> - Viewing the various histograms and probability density functions to capture their similarities.
 - <strong>Pearson correlation analysis</strong> – Quantifying the relationship between petal length and petal width using Pearson correlation coefficients and scatter plots.
 - <strong>Independent-samples t-tests</strong> – Comparing petal dimensions between species pairs using independent-samples t-tests.
 - <strong>One-way ANOVA</strong> – Testing for overall differences between species while addressing the multiple comparisons problem.

The notebook demonstrates both statistical reasoning and reproducible analysis using the Python programming language. 


## Viewing the Notebook (without installing anything)
This notebook can be viewed in several different ways: 

- <strong>GitHub</strong> – By clicking on [problems.ipynb](problems.ipynb) in this repository, GitHub will render it in static format.
- <strong>NBViewer</strong> – For a cleaner notebook rendering, use [nbviewer](https://nbviewer.org/).
- <strong>Google Colab</strong> – Finally, you can also view and run the notebook in [Google Colab](https://colab.research.google.com/) by uploading/importing [problems.ipynb](problems.ipynb).


## Running the Notebook Locally
All the necessary code and data are included to ensure the analysis is fully reproducible upon cloning. To run `problems.ipynb` on your local machine, you can follow these steps:

### Prerequisites
Ensure you have **Python 3.13+** installed (while other versions may work, the script was built with Python 3.13 so it is assumed it would only be run on that version). If you do not have Python installed, the easiest methods to install it are:
*   **[uv](https://docs.astral.sh/uv/):** A fast, modern Python package manager (recommended).
*   **[Anaconda](https://www.anaconda.com/download):** A distribution that includes Python and common data science tools.

### Installation & Execution

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
    cd YOUR_REPO_NAME
    ```

2.  **Set up the environment (choose one):**

    *Using `uv` (fastest):*
    ```bash
    uv venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    uv pip install -r requirements.txt
    ```

    *Using `pip` (standard):*
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter:**
    ```bash
    jupyter notebook problems.ipynb
    ```
    or
    ```bash
    jupyter lab problems.ipynb
    ```

## Dependencies
The notebook relies on the following Python libraries, listed in `requirements.txt`:

| Library | Purpose |
| :--- | :--- |
| **[NumPy](https://numpy.org/)** | Numerical computing and array operations. |
| **[Pandas](https://pandas.pydata.org/)** | Data manipulation and loading the dataset. |
| **[Matplotlib](https://matplotlib.org/)** | Data visualization (histograms, scatter plots). |
| **[Seaborn](https://seaborn.pydata.org/)** | Statistical data visualization (for enhanced plots). |
| **[SciPy](https://scipy.org/)** | Statistical functions (t-tests, ANOVA, Pearson correlation). 


## Repository Structure
├── .gitignore         # tells Github what I don't want uploaded<br> 
├── AGENTS.md          #  plain Markdown file placed in a code repository to give AI coding agents project-specific rules, commands, and context<br>
├── README.md          # Just explains what this repository contains<br>
├── problems.ipynb     # Statistical analysis notebook (Jupyter)<br>
└── requirements.txt   # Python dependencies

## Results Summary
My analysis found:<br> 

*   **Normality:** The distribution of petal length for the full dataset appears bimodal (setosa differing greatly to the other two iris types), violating the normality assumption. However, within "individual species", distributions appear approximately normal.
*   **Correlation:** A strong positive correlation exists between petal length and width globally ($r \approx 0.96$), though correlations within species are weaker.
*   **Hypothesis Testing:** t-tests and ANOVA results indicate highly significant differences in petal dimensions across all species pairs ($p < 0.001$ - inferring the observed differences between species were unlikely to have occurred by chance), confirming that petal morphology is a strong discriminator between iris species.

These findings support Fisher's original observation that petal measurements provide strong discriminatory power between iris species.   

## About the Author

I am currently completing a Higher Diploma in Data Analytics with a particular interest in statistics, data analysis, and evidence-based decision-making.
This repository forms part of my academic portfolio and demonstrates the application of statistical techniques using Python and Jupyter notebooks
