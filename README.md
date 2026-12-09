# country-development-powerbi-dashboard
Multi-page Power BI dashboard analyzing country-level economic, health, and population indicators, built with Power Query (M), DAX measures, drill-through, bookmarks, and interactive filtering.


# 🌐 Country Development Dashboard (Power BI)

An interactive, multi-page Power BI report built on the **Country Data Comparison** dataset.
It monitors economic, health, and demographic indicators across countries and lets users compare them dynamically.

> Mini-Project 4 – Advanced Power BI Dashboard & Data Modeling
> My first Power BI project 🎉

## 📌 Business Scenario
An international economic organization needs an enterprise-level dashboard to monitor
country development, economic and health indicators, and population trends.

## 📄 Report Pages

### 1. Country Dashboard – All Countries
- KPI cards: Total Population, Total GDP, Avg GDP per Capita, Avg Life Expectancy
- Map: GDP per Capita by Country
- Bar chart: Top 10 Countries by GDP

### 2. Country Comparison
- Country slicer + GDP Category slicer (High / Middle / Low / Unknown)
- Bubble scatter: GDP per Capita vs Life Expectancy
- Column chart: GDP / Exports / Imports by country
- Table: Avg GDP per Capita, Inflation Rate, Unemployment Rate, GDP Rank
- Bookmark buttons to switch between views (All Countries / High & Upper-Middle income)

### 3. Health & Population
- Map: Life Expectancy by Country
- Top 10 Infant Mortality (bar)
- Top 10 Fertility Rate (bar)
- KPI cards: Total Population, Avg Fertility Rate

### 4. Country Details (Drill-through)
- 10 KPI cards for a selected country: Total GDP, Population, GDP Rank, GDP per Capita,
  Life Expectancy, Inflation, Unemployment, Internet Users %, Electricity per Capita, Oil Production

## ⚙️ What I Built
- **Power Query (M):** data cleaning, type fixing, handling nulls/unknown values, (add your steps)
- **Calculated Columns:** e.g. `GDP Category` (High / Middle / Low / Unknown)
- **DAX Measures (10+):** Total GDP, Total Population, Avg GDP per Capita, Avg Life Expectancy,
  Avg Inflation Rate, Avg Unemployment Rate, GDP Rank (RANKX), Avg Fertility Rate,
  Internet Users %, Electricity per Capita, Total Oil Production
- **Drill-through** from any country to the Country Details page
- **Bookmarks + buttons** for dynamic navigation between filtered views
- **Slicers & cross-filtering** across visuals
- **Conditional formatting** (add where you used it)
- **Performance optimization:** removed unused columns, correct data types, (add yours)

## 🔍 Key Insights
- The US and China lead global GDP by a wide margin, followed by Japan and India.
- Life expectancy rises steeply with GDP per Capita, then plateaus at higher income levels.
- Infant mortality and fertility rates are highest in a small group of low-income countries
  (Angola, Afghanistan, Niger, Somalia, Mali appear in both rankings).
- Wealth, health, and demographic indicators are strongly linked across countries.

## 🛠️ Tools
- Microsoft Power BI Desktop
- Power Query (M) & DAX
- Dataset: `Country Data Comparison.csv`



## 👤 Author
**Amr** – Computer Engineering Student | Cairo, Egypt
