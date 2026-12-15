# Assessment Submission

This repository contains a submission for the Applied Statistics assessment.
The analysis is completed in [problems.ipynb](problems.ipynb) and uses the Iris
dataset stored in [data/iris.csv](data/iris.csv).

## Assessment overview

The notebook analyses 150 observations from the Iris dataset. It combines
descriptive statistics, probability distributions, correlation analysis,
hypothesis tests, and visualisations to answer four main problems:

1. **Exploring petal length**
   - Plot the distribution of petal length for all flowers.
   - Superimpose a normal distribution using the sample mean and standard
     deviation.
   - Compare the distributions for the setosa, versicolor, and virginica
     species.
   - Calculate and interpret the mean and standard deviation.

2. **Correlation between petal length and petal width**
   - Calculate Pearson's correlation coefficient for all flowers.
   - Create a scatter plot with a fitted trend line.
   - Calculate correlations separately for each species.
   - Compare species-specific scatter plots and trend lines.

3. **Comparing species with t-tests**
   - Compare mean petal lengths and petal widths between species pairs.
   - State the null and alternative hypotheses for each test.
   - Interpret t-statistics and p-values using a significance level of
     α = 0.05.
   - Summarise the decisions for all pairwise tests.

4. **Comparing species with ANOVA**
   - Use one-way ANOVA to compare petal length across all three species.
   - Interpret the F-statistic and p-value.
   - Use the same 0.05 significance level for the overall hypothesis test.

## Project files

- [problems.ipynb](problems.ipynb) - the assessment notebook containing code,
  plots, calculations, hypotheses, and written interpretations.
- [data/iris.csv](data/iris.csv) - the Iris dataset with 150 observations and
  the variables
  `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, and `species`.
- [requirements.txt](requirements.txt) - the declared Python dependencies.
- [AGENTS.md](AGENTS.md) - repository-specific guidance for AI-assisted work.

## Dataset

The dataset contains measurements for 50 flowers from each of three Iris species:

- Setosa
- Versicolor
- Virginica

Each row contains one flower's two sepal and two petal measurements. The
analysis mainly focuses on petal length and petal width.

## Requirements

The notebook uses pandas, NumPy, Matplotlib, and SciPy. Install the declared
dependencies from the repository root with:

```bash
pip install -r requirements.txt
```

The notebook also requires Jupyter or a compatible notebook environment such
as VS Code with a Python kernel.

## Running the notebook

From the repository root, start Jupyter with:

```bash
jupyter notebook
```

Then open `problems.ipynb`. It is designed to be run from the repository root
because `data/iris.csv` is loaded with a relative path.

You can also run the notebook in VS Code by opening `problems.ipynb` and
choosing a Python kernel. If the required packages are not available, install
the dependencies listed in `requirements.txt` first.

## Main methods

- **Histogram:** Displays the frequency distribution of petal lengths.
- **Normal curve:** Uses the sample mean and standard deviation to show the
  shape expected from a normal distribution.
- **Descriptive statistics:** Reports the mean and standard deviation for
  overall and species-specific distributions.
- **Pearson correlation:** Measures the strength and direction of the linear
  relationship between petal length and petal width.
- **Scatter plots and trend lines:** Visualise petal measurements and fitted
  linear relationships.
- **Independent-samples t-test:** Compares means between pairs of Iris species.
- **One-way ANOVA:** Compares petal length means across all three species.

## Key results

- Petal length differs substantially between the three species.
- Across all 150 flowers, petal length and petal width have a strong positive
  Pearson correlation (`r = 0.963`).
- Within each species, the correlation is weaker than across the combined
  dataset.
- The pairwise t-tests reject equal mean hypotheses for the reported species
  pairs at α = 0.05.
- The one-way ANOVA for petal length rejects the hypothesis that all three
  species have the same mean (`F = 1180.161`, `p = 2.86e-91`).
