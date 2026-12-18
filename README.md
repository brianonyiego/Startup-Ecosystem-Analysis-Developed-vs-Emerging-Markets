# Startup Ecosystem Analysis: Developed vs Emerging Markets

A Jupyter Notebook (`.ipynb`) that explores the global startup landscape with Python. It compares **developed** and **emerging** markets on startup counts, density, success and failure rates, funding, market-entry strategies, and ease of doing business.

---

## Table of Contents

- [Overview](#overview)
- [Analyses Included](#analyses-included)
- [Key Findings](#key-findings)
- [Requirements](#requirements)
- [Installation](#installation)
- [Data Sources](#data-sources)
- [Usage](#usage)
- [Known Issues and Notes](#known-issues-and-notes)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

This notebook uses **Matplotlib**, **Seaborn**, **Pandas**, and **NumPy** to visualize how startup ecosystems differ between developed and emerging economies. It covers:

- How many startups exist in each country
- How densely startups are distributed relative to population
- How often startups succeed or fail, by country and by founder experience
- Which market-entry strategies perform best
- How easy it is to start and run a business in each market type

---

## Analyses Included

| # | Analysis | Chart Type |
|---|----------|------------|
| 1 | Number of startups by country (US, India, Others) | Bar chart |
| 2 | Global startup success vs failure rate (10% / 90%) | Pie chart |
| 3 | Success rate by founder experience (first-time vs previous failure) | Bar chart |
| 4 | Global venture funding, Q3 2024 (USD 66.5B) | Bar chart |
| 5 | Startup totals: developed vs emerging (sample of 10 countries) | Bar chart |
| 6 | Top 20 countries by number of startups | Bar chart |
| 7 | Average startup density per million people, developed vs emerging | Bar chart |
| 8 | Startup failure vs success rates by country | Grouped bar chart |
| 9 | Success vs failure by market-entry strategy (joint ventures vs franchising) | Grouped bar chart |
| 10 | Projected revenue growth by region and cap size (small vs large cap) | Grouped bar chart |
| 11 | Unicorn startups: count and average valuation by market type | Bar charts |
| 12 | Total startups and startup density per million, top 20 countries | Bar charts and table |
| 13 | Total startups and average density by market type | Bar charts and summary table |
| 14 | Ease of Doing Business indicators, developed vs emerging | Heatmap and summary table |

---

## Key Findings

**Startup totals and density (20-country dataset)**

| Market Type | Total Startups | Avg. Startups per Country | Avg. Density (per million people) | Countries |
|-------------|----------------|---------------------------|-----------------------------------|-----------|
| Developed   | 5,240,141      | 349,343                   | 4,994.9                           | 15        |
| Emerging    | 1,216,883      | 243,377                   | 374.4                             | 5         |

**Ease of Doing Business: average rank (lower is better)**

| Market Type | Starting a Business | Getting Electricity | Registering Property | Getting Credit | Paying Taxes | Trading Across Borders |
|-------------|---------------------|---------------------|----------------------|----------------|--------------|------------------------|
| Developed   | 49.2                | 40.28               | 44.04                | 68.56          | 31.8         | 30.04                  |
| Emerging    | 100.7               | 76.95               | 106.55               | 63.25          | 113.5        | 110.50                 |

**Takeaways**

- Developed markets have roughly **13x** the average startup density of emerging markets.
- Emerging markets rank better only on **Getting Credit**. They rank notably worse on paying taxes, trading across borders, and registering property.
- Franchising shows a higher success rate (80%) than joint ventures (50%) in the entry-strategy data.
- Small-cap growth projections far exceed large-cap projections in every region shown.

---

## Requirements

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Libraries:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `openpyxl` (needed by `pandas.read_excel` for `.xlsx` files)

---

## Installation

```bash
# 1. Clone the repository
https://github.com/brianonyiego/Startup-Ecosystem-Analysis-Developed-vs-Emerging-Markets.git
cd brianonyiego

# 2. (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

---

## Data Sources

Most of the data is **hardcoded** in the notebook as Python dictionaries and lists. Two sections depend on external data:

| Section | Requirement |
|---------|-------------|
| Ease of Doing Business heatmap | An Excel file named `Rankings.xlsx` with an `Economy` column and the indicator columns listed below |
| Unicorn startup analysis | A DataFrame `df` with `Valuation_($B)`, `Total_Raised`, and `Country` columns, which you must load yourself |

**Indicator columns expected in `Rankings.xlsx`:**
`Starting a business`, `Getting electricity`, `Registering property`, `Getting credit`, `Paying taxes`, `Trading across borders`

> Statistics in the notebook (startup counts, populations, success rates, funding figures) are estimates compiled from various sources. Verify them against primary sources before using them in research or publications.

---

## Usage

1. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open the notebook file (`.ipynb`).
3. Update the Excel path to match your machine:
   ```python
   file_path = r"path/to/Rankings.xlsx"
   ```
4. Run all cells with **Kernel > Restart & Run All**, or run them one by one.

---

## Known Issues and Notes

- **Hardcoded file path:** The Excel path (`C:\Users\...\Rankings.xlsx`) is specific to one machine. Change it to a relative path such as `data/Rankings.xlsx`.
- **Undefined `df` in the unicorn section:** The cell that cleans `Valuation_($B)` and `Total_Raised` expects a DataFrame that is never loaded in the notebook. Load your unicorn dataset first.
- **Seaborn deprecation warning:** Passing `palette` without `hue` in `sns.barplot` is deprecated in newer Seaborn versions. Use `hue=<x_variable>, legend=False` to silence it.
- **Inconsistent datasets:** The notebook uses different startup counts for the same countries (for example, the US appears as 82,038, 84,639, and 3,525,421). Use one consistent source per analysis.
- **Questionable "Others" value:** The first chart computes "Others" as `150,000,000 - US - India`, which assumes a global total of 150 million startups. Confirm this figure.
- **Market classification is subjective:** Developed and emerging lists differ between sections (for example, Israel, Singapore, and Hong Kong). Define one standard classification, such as MSCI or IMF, and reuse it.
- **Density averaging:** Averaging per-country density gives each country equal weight regardless of size. Weighted density (total startups / total population) may be more meaningful.
- **Unequal group sizes:** The developed vs emerging comparison uses 15 vs 5 countries, so totals are not directly comparable.

---

## Project Structure

```
.
├── MQ983 (3).ipynb    # Main analysis notebook
└── README.md
```

---

## Contributing

Contributions are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
