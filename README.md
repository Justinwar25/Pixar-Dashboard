# Pixar-Dashboard
Power BI dashboard analyzing Pixar films across finances and reception. Includes budget vs worldwide gross trends, top profit/ROI films, and a detailed film table. Second page compares IMDb/Rotten Tomatoes/Metacritic over time and awards wins vs nominations, with slicers for year, film, and rating.


## Overview
This Power BI report analyzes Pixar films from two angles:
1) **Financial Performance** (budget, worldwide gross, profit, ROI)  
2) **Ratings & Reception** (IMDb/Rotten Tomatoes/Metacritic trends + awards + roles)

The goal is to show how Pixar’s financial outcomes change over time and how film reception/awards relate to the catalog.

---

## Pages in the Report

### 1) Pixar Financial Performance Dashboard
**What it shows**
- **Budget vs Worldwide Gross over time** (Release Year line chart)
- **Top films by Profit** (bar chart)
- **Budget vs Gross** (scatter) to show how similar budgets can lead to very different outcomes
- **Detail table** with Budget, Gross, Profit, ROI

**Key metrics used**
- Total Budget
- Worldwide Gross
- Profit
- ROI
- Profit Margin

---

### 2) Pixar Ratings & Reception Dashboard
**What it shows**
- **Wins vs Nominations by award category**
- **Average ratings over time** (IMDb, Rotten Tomatoes, Metacritic)
- **Average IMDb by rating category** (donut)
- **Role Types distribution** (donut)

---

### 3) Key Insights
This page summarizes takeaways with KPI-style highlights (ex: highest ROI, highest profit, total profit, award wins) and short written insights.

---

## Data Sources (Provided Course Files)
This project uses the provided Pixar dataset files (CSV), including:
- `pixar_films` (film metadata such as release year / rating)
- `box_office` (budget and worldwide gross)
- `public_response` (IMDb/Rotten Tomatoes/Metacritic scores)
- `academy` (awards and status: won / nominated)
- `pixar_people` + `genres` (roles and categories)

---

## Core DAX Measures
The report uses measures like:
- `Total Budget = SUM(box_office[budget])`
- `Worldwide Gross = SUM(box_office[box_office_worldwide])`
- `Profit = [Worldwide Gross] - [Total Budget]`
- `ROI = DIVIDE([Profit], [Total Budget])`
- `Profit Margin = DIVIDE([Profit], [Worldwide Gross])`
- `Wins` / `Nominations` using `CALCULATE()` + filters on academy status
- `Avg IMDb`, `Avg RottenTomatoes`, `Avg Metacritic` using `AVERAGE()`

---

## How to Use
- Use **Release Year** and **Film** slicers to filter the entire report.
- Hover over charts for tooltips (film-level detail).
- Use the table on the Financial page to compare ROI/Profit across titles.

---

## Key Interpretation Notes
- **ROI** helps compare films of different budget sizes (efficiency vs pure profit).
- **Profit** is driven heavily by a smaller set of top-performing titles.
- Ratings trends by release year help show reception shifts across different Pixar eras.

---

## Suggested Improvements (Optional)
- Add a “Top 10 ROI” visual to complement “Top Profit”
- Add a scatter of **ratings vs profit** to test whether higher-rated films are also higher earning
- Add a KPI for “Highest Rated Film” (IMDb/RT/Metacritic)

---

## Screenshots

<img width="2048" height="1127" alt="image" src="https://github.com/user-attachments/assets/e1140c77-68f0-4a1d-8794-38ac1d8e6300" /> 

<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef12d459-0b82-45f5-9d64-97d95dae1ae5" />

<img width="1917" height="1083" alt="image" src="https://github.com/user-attachments/assets/e7b10994-2b8e-44a1-b803-5e46963176cc" />


