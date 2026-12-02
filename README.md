# Smoking, Demographics, and Health Indicators Dashboard

**Student:** Suksham Gupta | **Tool used:** Power BI

## 1. Project overview
This dashboard analyzes smoking patterns, demographic distributions, and key health indicators across 10,000 individual records to identify high-risk groups and regional health trends. It is designed for healthcare analysts, public health teams, and policy planners to quickly compare smoking prevalence and health outcomes across regions and genders.

## 2. Dataset
* **Size & Structure:** 10,000 rows covering individual demographic attributes (such as Region, Gender, and Age), smoking behavior/status, and clinical/health indicator metrics.
* **Scope:** Evaluates overall population counts, smoking distribution across demographic segments, regional variations, and health metric comparisons across every section of the report.

## 3. Data preparation
* **Checks done:** Verified that the dataset contained 10,000 complete records, checked column data types (numeric, text, and categorical fields) in Power Query, and checked for duplicate records and blank/null entries. The original raw dataset in `data/` was kept completely untouched.
* **Fields I created:** Built DAX measures and grouped demographic/smoking categories inside Power BI to drive the KPI cards and comparison charts without altering the raw source file.
* **How I handled records & filters:** Included all 10,000 valid records in the data model and synced the `Region` and `Gender` slicers across report pages so every visual updates consistently when filtered.

## 4. KPI definitions
*(Replace the 4 card names and formulas below with the exact titles and calculations shown on your KPI cards)*
* **Total Individuals / Records** = `COUNTROWS('Dataset')` (counts the total number of individuals in the selected filter context, totaling 10,000 overall).
* **Smoker Count / Smoking Prevalence (%)** = `DIVIDE(COUNTROWS(FILTER('Dataset', 'Dataset'[Smoking_Status] = "Smoker")), COUNTROWS('Dataset'))` (measures the share of smokers out of total individuals).
* **Average Health Indicator 1 (e.g., Average Age / BMI / Blood Pressure)** = `AVERAGE('Dataset'[Age Group])` (calculates the mean health metric across the filtered population).
* **Average Health Indicator 2 (e.g., Cholesterol / Heart Rate / Risk Score)** = `AVERAGE('Dataset'[BP Category])` (tracks the secondary clinical indicator across smoking and demographic segments).

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
*(Replace the placeholder numbers below with the exact figures visible on your charts and KPI cards)*
1. **Overall Population & Smoking Split:** Out of **10,000** total records, **([3015] individuals)** are smokers compared to **[4263]** non-smokers, establishing the baseline risk exposure across the sample.
2. **Regional Concentration:** The **[Top Region]** region records the highest share of smokers at **[32.19%]**, whereas **[Lowest Region]** shows the lowest rate at **[29.07%]**, pointing to clear geographic disparities.
3. **Gender & Demographic Differences:** **[Male,Female]** accounts for **[30.26%]** of total smokers compared to **[24.34%]** for **[Other Gender Group]**, showing a notable demographic gap in smoking habits.
4. **Health Indicator Impact:** Smokers exhibit higher average **[Health Indicator, e.g., blood pressure]** (**[209.30]**) than non-smokers (**[197.05]**), reinforcing the link between smoking status and elevated health risk markers.

## 7. Recommendations
1. **Target High-Prevalence Regions:** Focus preventive awareness campaigns and screening resources on **[Top Region]**, which leads all regions in smoking prevalence, to maximize public health impact.
2. **Design Demographic-Specific Cessation Programs:** Tailor cessation outreach and counseling toward **[Highest-Risk Gender / Age Group]**, where smoking concentration is highest.
3. **Prioritize Preventive Health Monitoring for Smokers:** Introduce routine screening for **[Elevated Health Indicator]** among active smokers, as their average readings (**[17.11]**) consistently exceed non-smoker benchmarks (**[4263]**).

## 8. How to use the dashboard
* **Interactive Slicers:** Use the **Region** and **Gender** slicers to filter all KPI cards and charts simultaneously across pages. Select multiple options using `Ctrl + Click`, or click the eraser icon on a slicer header to reset filters.
* **Cross-Filtering:** Click any bar, column, or segment in a chart to dynamically highlight and filter related visuals across the page.
* **Opening Locally:** Download `dashboard/your-file.pbix` and open it in **Power BI Desktop** (Windows) for full interactive filtering; view `screenshots/dashboard.png` or `screenshots/dashboard.pdf` for quick static reference.

## 9. Limitations
* **Observational Scope:** The dataset captures a cross-sectional snapshot of 10,000 records and shows statistical associations rather than longitudinal medical causation over time.
* **External Lifestyle Factors:** Additional variables such as diet, physical activity frequency, genetics, and household income are not included in the dataset and may also influence health indicators.