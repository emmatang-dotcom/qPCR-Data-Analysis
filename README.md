# qPCR-Data-Analysis
A Python-based Jupyter notebook for processing and visualizing quantitative PCR (qPCR) data exported from Bio-Rad CFX Maestro.

## Features
- Import and process qPCR data from BioRad CFX Maestro CSV exports
- Technical replicate processing
    - Calculate mean Cq values and standard deviations
    - Allow users to selectively exclude measurements
- Normalize gene expression to reference genes and calculate relative expression and expression ratios
- Implement quality-control checks for missing replicates, high replicate variability, and reference gene consistency
- Generate customizable visualizations with user-defined colors and condition and gene ordering
- Validate user inputs to help prevent errors during analysis

## Requirements
- Python 3
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib & Seaborn

## Usage
1. Download or clone this repository.
2. Open qPCR_analyzer.ipynb in Jupyter Notebook or JupyterLab.
3. Follow the notebook instructions to import data and select genes, conditions, and visualization preferences.
4. Run the cells to process your data and generate relative expression and relative expression ratio plots.

## Limitations & Future Improvements
Biological replicate variability and statistical hypothesis testing are not currently implemented but are planned for future development.

## Example Output
A example dataset (sample_Cqs.csv) is included. It is entirely synthetic and not derived from experimental research data. In the following graphs, one Cq replicate (Stress condition, S gene, Replicate 2) was intentionally deleted before visualization to demonstrate the data-exclusion functionality and its effect on analysis.

### Relative Expression Graph
<img width="579" height="446" alt="Screenshot 2026-12-27 at 2 17 35 AM" src="https://github.com/user-attachments/assets/c3371635-db3a-4d42-b8e7-6d838d669f7a" />

### Relative Expression Ratio Graph (Gene A to Gene B)
<img width="568" height="457" alt="Screenshot 2026-12-27 at 2 27 11 AM" src="https://github.com/user-attachments/assets/49a473b1-e7af-46f3-aa9e-6c83b580c8a8" />


