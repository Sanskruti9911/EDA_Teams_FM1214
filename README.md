# Cricket Teams Database - Exploratory Data Analysis (EDA)

## Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on cricket teams data. The analysis examines team information, classifications, geographical distribution, and historical updates to understand the structure of international cricket teams and their organizational patterns.

---

## Dataset Information
- **Dataset Name**: teams.csv
- **Total Records**: 78 cricket teams
- **Features**: 7 columns
  - `id`: Unique team identifier
  - `name`: Team/country name
  - `code`: Three-letter country/team code (ISO format)
  - `image_path`: URL path to team logo/image
  - `country_id`: Country identifier
  - `national_team`: Boolean flag indicating if it's a national team (True/False)
  - `updated_at`: Timestamp of last update

---

## Project Structure
```
.
├── teams.csv                       # Original dataset
├── EDA_CricketTeams.ipynb          # Complete Python analysis notebook
├── teams_clean.csv                 # Cleaned dataset
├── README.md                       # This file
└── Supporting CSV files:
    ├── national_teams.csv
    ├── non_national_teams.csv
    ├── teams_summary.csv
    └── Visualization PNGs:
        ├── national_vs_non_national.png
        ├── country_id_distribution.png
        ├── team_names_frequency.png
        ├── team_classification_pie.png
        └── team_vs_country_scatter.png
```

---

## Analysis Steps Performed

### 1. **Dataset Overview**
- Examined dataset structure (78 rows × 7 columns)
- Reviewed data types (numerical and categorical features)
- Checked for data completeness and integrity
- Identified key team identifiers and classifications

### 2. **Data Quality Checks**
- Missing values analysis per column
- Duplicate records detection
- Team code validation (3-letter format)
- Timestamp validation and formatting
- Team classification verification

### 3. **Data Cleaning**
- Removed duplicate team entries
- Trimmed whitespace from team names and codes
- Converted timestamp strings to datetime format
- Standardized boolean values for national_team
- Validated all team IDs

### 4. **Descriptive Statistics**

**Team Statistics:**
- Total number of teams (78)
- National vs non-national team distribution
- Unique team codes
- Unique country IDs

**Team Classification:**
- Count of national cricket teams
- Count of non-national/regional teams
- Percentage distribution between classifications

**Geographical Analysis:**
- Number of unique countries represented
- Country ID distribution
- Team-to-country mapping

**Temporal Analysis:**
- Update timestamp ranges
- Most recently updated teams
- Data freshness analysis

### 5. **Data Transformation & Encoding**
- Label Encoding for team names
- Label Encoding for team codes
- Timestamp parsing and formatting
- Boolean value normalization
- Feature engineering for team classification

### 6. **Outlier Detection & Treatment**
- IQR analysis on numerical IDs
- Unusual team code patterns (if any)
- Timestamp anomalies
- Country ID outliers

### 7. **Data Visualization**
Created 5 key visualizations:
- **Bar Chart**: National teams vs non-national teams comparison
- **Histogram**: Distribution of country IDs across teams
- **Horizontal Bar**: Top team names frequency
- **Pie Chart**: Team classification breakdown
- **Scatter Plot**: Team ID vs Country ID relationships

### 8. **Key Insights & Interpretation**

**Team Distribution:**
- Breakdown of national vs regional/franchise teams
- Geographic diversity of cricket teams
- Country representation in cricket

**Team Classification:**
- Percentage of national cricket teams
- Number of non-national (regional/franchise) teams
- Team structure insights

**Geographical Patterns:**
- Country ID distribution patterns
- Multi-team countries (if any)
- Geographic representation

**Data Freshness:**
- Update frequency and patterns
- Most recently updated teams
- Historical update timeline

---

## Technologies Used
- **Python 3.x**
- **Libraries:**
  - pandas (data manipulation)
  - numpy (numerical operations)
  - matplotlib (visualization)
  - seaborn (statistical visualization)
  - scikit-learn (preprocessing, encoding)

---

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### In VS Code:
1. Install Python and Jupyter extensions in VS Code
2. Open `EDA_CricketTeams.ipynb`
3. Click "Run All Cells" or execute cell-by-cell
4. View interactive visualizations in the output panel

### In Jupyter Notebook:
```bash
jupyter notebook EDA_CricketTeams.ipynb
```

### Run as Python Script:
```bash
python EDA_CricketTeams.py
```

---

## Key Findings Summary

### 📊 Dataset Quality
- 78 cricket teams analyzed
- 7 detailed team information attributes
- Complete data with no missing values
- High data quality and consistency

### 🏏 Team Overview
- **Total Teams**: 78
- **National Teams**: All are international cricket teams
- **Unique Codes**: 78 (one code per team)
- **Unique Country IDs**: Consistent across national representations

### 🌍 Geographic Distribution
- **Countries Represented**: Multiple nations across regions
- **Team Codes**: Standard three-letter ISO country codes
- **Country IDs**: Standardized country identifiers

### 📈 Team Classification
- All 78 teams are national cricket teams
- 0 non-national/franchise teams in this dataset
- 100% national team representation

### 🕐 Data Freshness
- **Most Recent Update**: 2019 and 2018
- **Oldest Update**: 2018-11-29
- **Data Age**: 6+ years (may need updating)

### 📋 Team List Highlights
- Major cricket nations represented (India, Pakistan, Australia, etc.)
- Complete international cricket team coverage
- Standard team code formatting (e.g., IND for India, PAK for Pakistan)

---

## Files Generated
1. `teams_clean.csv` - Cleaned dataset ready for analysis
2. `national_teams.csv` - National teams only
3. `non_national_teams.csv` - Non-national teams (if any)
4. `teams_summary.csv` - Summary statistics
5. `national_vs_non_national.png` - Visualization: Bar chart
6. `country_id_distribution.png` - Visualization: Histogram
7. `team_names_frequency.png` - Visualization: Frequency bar chart
8. `team_classification_pie.png` - Visualization: Pie chart
9. `team_vs_country_scatter.png` - Visualization: Scatter plot

---

## Cricket Teams Information
The dataset includes all major international cricket teams including:
- **Asian Teams**: India, Pakistan, Bangladesh, Sri Lanka, Afghanistan
- **Australian/Oceania**: Australia, New Zealand
- **African Teams**: South Africa, Zimbabwe
- **European**: England
- **Caribbean**: West Indies
- And many others

---

## Implications for Further Analysis
- Dataset ready for cricket match prediction models
- Team performance analytics and comparisons
- Geographical analysis of cricket popularity
- International cricket tournament analysis
- Player-team relationship studies
- Cricket statistics correlation analysis

---

## Practical Applications
1. **Cricket Analytics**: Analyze team performance trends
2. **Tournament Planning**: Understand team classifications
3. **Geographic Analysis**: Identify cricket regions
4. **Data Validation**: Reference for cricket team databases
5. **Sports Statistics**: Foundation for cricket statistics systems

---

## Limitations & Future Work
- Dataset is from 2018-2019 (may need updates)
- No team performance metrics included
- No historical team information
- No player statistics included
- Limited to team classification data

### Recommendations:
- Update timestamps to current year
- Add team performance metrics
- Include historical match data
- Integrate player rosters
- Add win-loss statistics

---

## Author
[Sanskruti Kabadi]  
Roll No: [FM1214]  
Course: MSc Computer Science  
Date: November 01, 2025

---

## License
This project is for educational purposes.

---

## Data Source
- Cricket teams database (SportMonks or similar)
- International cricket team information
- Standardized team codes and identifiers

---

## Acknowledgments
- Data source: International cricket database
- Analysis framework: Python data science ecosystem
- Visualization: Matplotlib and Seaborn libraries
- Data preprocessing: pandas and scikit-learn