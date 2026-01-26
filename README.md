
# Demography in Motion: A Global Analysis

## Table of Contents

1. [Project Overview & Aim](#1-project-overview--aim)
2. [Dataset & Source](#2-dataset--source)
3. [Target Audience](#3-target-audience)
4. [Methodology](#4-methodology)
5. [Key Findings](#5-key-findings)
6. [How to Run the Project Locally](#6-how-to-run-the-project-locally)


<br>

## 1. Project Overview & Aim
This project explores global demographic trends using country-level birth rate, death rate, and population data from Our World in Data (OWID). The analysis focuses on understanding how demographic patterns have evolved over time and how natural population growth has changed across countries, with particular attention to the COVID-19 period.

### **Project Aim**

The primary aim of this project is to analyse global demographic trends by examining the relationship between birth rates, death rates, and population change across countries over time.


#### Key Research Questions
My aim for the project was explored using the following research questions. I created hypotheses alongside the questions based on what I expected to find and that was the guide for our analysis. 

1. **How have birth and death rates changed globally over the selected period?**

    Hypothesis: Global birth rates and death rates will have both experienced a steady decline between 2004 and 2023

   
2. **How do differences in birth and death rates relate to population growth or decline across countries?**


3. **How did natural population growth rates change during the COVID-19 period across countries?**

    Hypothesis: During the 2020–2022 period, the 'Natural Increase' rate will show a significant drop from the 2004–2019 average.

<br>


## 2. Dataset & Source
This project uses a global demographic dataset, [*Birth rate vs. death rate, 2023*](https://ourworldindata.org/grapher/crude-birth-rate), sourced from Our World in Data (OWID), containing 18,979 entries across multiple countries and years. The dataset provides annual demographic indicators at both country and regional levels.  sourced from Our World in Data, contained 18679 records and 7 variables.
The key variables used in this analysis include:

* **Entity** (country name)

* **Code** (country code)

* **Year** (the year of observation)

* **Birth rate - Sex: all - Age: all - Variant: estimates** (birth rates per 1,000 population)

* **Death rate - Sex: all - Age: all - Variant: estimates** (death rates per 1,000 population)

* **Population - Sex: all - Age: all - Variant: estimates** (the population in absolute values)

* **World region according to OWID** (the region of each country according to Our World in Data)

The dataset spans multiple decades and includes both country-level data and regional or historical aggregates. For analytical clarity, the project focuses exclusively on country-level observations and restricts the time period to 2004–2023.



## 3. Target Audience 

The primary audience for this project includes policy analysts, researchers with an interest in demographic and population trends. The analysis and visualisations are designed to support understanding of changes in birth rates, death rates, and natural population growth across countries. The use of interactive dashboards also makes the findings accessible to a broader audience with an interest in global demographic change.

<br>

## 4. Methodology

The project follows a structured analytical workflow:

1.  **Data Loading & Exploration**
    
    *   Dataset loaded from CSV
        
    *   Initial exploration using YData Profiling
        
    *   Identification of missing values, distributions, and correlations
        
2.  **Data Cleaning & Transformation**
    
    *   Column renaming for readability
        
    *   Removal of regional and historical aggregates
        
    *   Restriction of time range
        
    *   Validation using info() and describe()
        
3.  This rate-based feature enables meaningful comparison across countries with different population sizes.
    
    *   ```Natural Increase = Birth Rate − Death Rate```
        
4.  **Exploratory Data Analysis**
    
    *   Global trend analysis
        
    *   Cross-country comparisons
        
    *   Distribution and outlier analysis
        
    *   Pre-COVID vs COVID period comparison
        
5.  **Visualisation**
    
    *   Static plots using Matplotlib and Seaborn
        
    *   Interactive dashboard developed in Tableau Public

<br>

## 5. Key Findings

### Global Trends in Birth and Death Rates (RQ1)

The analysis confirms **Hypothesis 1**, showing a clear long-term decline in global birth rates between 2004 and 2023. This downward trend became more pronounced after approximately 2015. In contrast, global death rates remained relatively stable over the same period, averaging around 8 deaths per 1,000 people, with notable temporary increases during major global shocks, particularly between 2020 and 2022.

The declining birth rates and somewhat stable death rates contributed to a sustained reduction in natural population growth over time.

### Relationship Between Birth, Death Rates, and Population Change (RQ2)

Analysis of natural population change highlights a **strong positive association between birth rates and natural population growth.** Countries with higher birth rates consistently exhibited higher natural population increases, while countries with lower birth rates were more likely to experience stagnation or population decline.

The distribution of natural population change reveals several important patterns:

*   **Growth concentration:** The majority of observations fall between **0 and 20 natural increase per 1,000 people**, indicating that most countries maintained positive population growth (more births than deaths) across the study period.
    
*   **Population decline:** The presence of a left tail extending into negative values reflects cases where **death rates exceeded birth rates**, indicating natural population decline. These observations are primarily concentrated in ageing or low-fertility countries.
    
*   **Skewness:** The distribution is **left-skewed**, with a smaller number of countries exhibiting very low natural population growth, typically associated with more developed nations.
    

### Impact of the COVID-19 Period on Natural Population Growth (RQ3)

Consistent with **Hypothesis 3**, natural population growth rates declined noticeably during the COVID-19 period (2020–2022) when compared to pre-pandemic years. Boxplot and time-series analyses indicate:

*   A **lower median natural increase** during the COVID period
    
*   A rise in negative natural population change cases during this period
    

Although it looks like a recovery has started the dataset is ends in 2023, making it hard analyse whether it was truly a recovery, or get a good understanding of post COVID-19.

### Overall Summary

Taken together, the findings demonstrate that global demographic change over the last two decades has been driven primarily by **declining birth rates rather than rising death rates**, with the COVID-19 period acting as a temporary but significant disruption. Rate-based measures of natural population change provided a robust way for comparing demographic dynamics across countries of different population sizes.

<br>

## 6. How to Run the Project Locally

### Clone the Repository

```bash
git clone [https://github.com/Kanyin-Sola/Capstone_Project]

cd Capstone_Project
```

### Install Dependencies

You will need a ```requirements.txt``` file listing pandas, numpy, streamlit, etc.
Open your terminal or a Jupyter cell and run:

```bash
pip install -r requirements.txt
```

### Tableau Dashboard

The Tableau dashboard can be accessed here [https://public.tableau.com/app/profile/kanyinsola.fakehinde/viz/Capstone_Project_DemographyinMotion/Dashboard1?publish=yes]


### Run the Notebook

Open `bd_analysis.ipynb` and run all cells sequentially. The notebook will automatically download the data, run the ETL pipeline, and generate all visualizations.
