# Project #4: FEMA National Risk Index Sensitivity Analysis

**CIVE 202 – Civil Engineering Analysis II**  
**University of Nebraska–Omaha**  
**April 21, 2026**

## Team
- Mina Awad
- Ava Johnson
- Elizabeth Wiggins

## Project Overview

Risk Averse, LLC retained our team to perform a sensitivity analysis of the FEMA National Risk Index (NRI) scoring methodology. We developed an independent alternative risk definition and compared it against the NRI to identify categorical bias in how communities are classified for disaster mitigation funding.

**States Analyzed:** California (9,106 Census Tracts) and Colorado (1,447 Census Tracts)

**Alternative Risk Formula:**  
`Alternative Risk Score = 0.6 × EAL_SPCTL + 0.4 × (RPL_THEMES × 100)`

## Key Findings

- California: 48.0% agreement between NRI and alternative ratings
- Colorado: 31.1% agreement — the alternative method upgraded 68.2% of tracts to higher risk
- The NRI systematically underrates risk for inland states with lower property values but high social vulnerability
- County-level NRI data further compresses risk distributions, obscuring vulnerable communities

## Repository Contents

### Code
| File | Description |
|------|-------------|
| `GH_Project4_Analysis.ipynb` | Main Python analysis notebook (data loading, merging, alternative risk calculation, figures, maps) |

### Data Files
| File | Description |
|------|-------------|
| `NRI_Table_CensusTracts_California.csv` | NRI Census Tract data for California (9,106 tracts, 467 columns) |
| `NRI_Table_CensusTracts_Colorado.csv` | NRI Census Tract data for Colorado (1,447 tracts, 467 columns) |
| `NRI_Table_Counties_California.csv` | NRI County-level data for California (58 counties) |
| `NRI_Table_Counties_Colorado.csv` | NRI County-level data for Colorado (64 counties) |
| `California.csv` | CDC/ATSDR SVI data for California (9,109 tracts, 158 columns) |
| `Colorado.csv` | CDC/ATSDR SVI data for Colorado (1,447 tracts, 158 columns) |
| `California_NRI_SVI_Merged_Clean.csv` | Cleaned merged dataset for California with alternative risk scores |
| `Colorado_NRI_SVI_Merged_Clean.csv` | Cleaned merged dataset for Colorado with alternative risk scores |

### Documents
| File | Description |
|------|-------------|
| `GH_Project4_TechnicalReport.docx` | Written technical report with methodology, results, ethical analysis, and FEMA funding implications |
| `GH_Project4_AnnotatedCode.docx` | Line-by-line code annotations in two-column table format |
| `GH_Project4_SOW.docx` | Scope of Work defining tasks, data sources, and timeline |
| `GH_Project4_GanttChart.xlsx` | Gantt chart of project activities (April 2–21, 2026) |
| `GH_Project4_Timesheet.docx` | Engineering timesheet detailing hours by team member |
| `GH_Project4_RiskDefinition.docx` | Alternative risk definition methodology document |

### Figures
| File | Description |
|------|-------------|
| `fig1_rating_distribution.png` | NRI vs. Alternative risk rating distribution (CA and CO) |
| `fig2_crosstab_heatmap.png` | Cross-tabulation heatmap comparing both methods |
| `fig3_eal_vs_svi.png` | EAL vs. SVI scatter plot colored by NRI rating |
| `fig4_agreement.png` | Categorical agreement stacked bar chart |
| `fig5_county_vs_tract.png` | County vs. Census Tract NRI rating comparison |
| `fig6_svi_themes.png` | SVI theme breakdown for agreement vs. disagreement tracts |
| `fig7_eal_vs_resl.png` | EAL vs. Community Resilience colored by alternative risk score |

## Data Sources

- **FEMA National Risk Index:** https://hazards.fema.gov/nri/data-resources
- **CDC/ATSDR Social Vulnerability Index:** https://www.atsdr.cdc.gov/place-health/php/svi/svi-data-documentation-download.html
- **FEMA NRI Methodology:** https://hazards.fema.gov/nri/understanding-scores-ratings

## How to Run

1. Clone this repository
2. Ensure all CSV data files are in the working directory
3. Open `GH_Project4_Analysis.ipynb` in Jupyter Notebook
4. Run Sections 1–8 for the full analysis (no shapefile needed)
5. For GeoPandas maps (Section 9), download the NRI Census Tract shapefile from FEMA and place it in a `Student Shape Files` folder in the working directory

## Tools and Libraries

- Python 3
- pandas, NumPy
- matplotlib, seaborn
- GeoPandas (for mapping)
