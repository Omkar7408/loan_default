# LOAN DEFAULT ANALYSIS

## PROBLEM STATEMENT
Financial institutions extend credit to a large volume of borrowers, but a portion of these loans default, resulting in significant financial losses, reduced profitability, and increased provisioning requirements. Currently, many lenders rely on generic credit scoring criteria that do not fully capture the complex, non-linear relationships between borrower characteristics, loan attributes, and repayment behavior ,leading to either overly conservative lending (rejecting creditworthy applicants) or excessive risk exposure (approving high-risk borrowers).

## 🗂️ CONTENTS

| File | Description |
|------|-------------|
| `data/` | [Loan default](Loan_default_data.xlsx) |
| `images/` |
Applicant demographics
Financial risk analysis
Loan default overview



## 🔑 KEY FEATURES

- Drill-through and filter capabilities (e.g., Employment Type, Income Bracket slicers) for granular analysis
- Trend analysis of default rates and loan volumes over a 6-year period (2013–2018)
- Risk segmentation by credit score, age group, marital status, and employment type

- Average income comparison across employment types (Full-time, Self-employed, Part-time, Unemployed)
- Default rate (%) breakdown by employment type
- Average loan amount trend across age groups (Adults, Middle Age, Senior Citizens, Teen)

## 📁 DATA SOURCES

- Source: Dataset Name: Loan Default Dataset

- Format of the Data : Excel Workbook (.xlsx)
- Description: The dataset contains historical loan records used to analyze borrower risk profiles and predict/track loan default behavior.

- Key Fields:

  - LoanID: Unique identifier for each loan

  - Age: Age of the borrower

  - Income: Annual income of the borrower

  - LoanAmount: Total loan amount disbursed

  - CreditScore: Borrower's credit score

  - MonthsEmployed: Duration of current employment (months)

  - NumCreditLines: Number of active credit lines

  - InterestRate: Interest rate applied on the loan

  - LoanTerm: Loan repayment term (months)

  - DTIRatio: Debt-to-Income ratio

  - Education: Education level (High School, Bachelor's, Master's, etc.)

  - EmploymentType: Full-time, Part-time, Self-employed, Unemployed

  - MaritalStatus: Single, Married, Divorced

  - HasMortgage: Whether borrower has an existing mortgage

  - HasDependents: Whether borrower has dependents

  - LoanPurpose: Home, Auto, Business, Education, Other

  - HasCoSigner: Whether the loan has a co-signer

  - Default	Target variable: (1 = Defaulted, 0 = Repaid)

  - Loan Date: Date the loan was issued

  - Year: Derived year from Loan Date

  - Credit Category: Derived field (High/Low based on Credit Score)

  - Identifier: Derived age-group tag (Adult/NA)


## 🛠️ TOOLS & TECHNOLOGY

- Data Source & Storage
Microsoft Excel (.xlsx) — raw data storage and pivot table summaries

- Data Preparation / Cleaning
Excel Formulas — derived columns (IF, YEAR formulas for Age Category, Credit Category, Year extraction)
Power Query (if used for cleaning/transforming data before visualization)

- Data Visualization / Dashboarding
Power BI Desktop

- Analysis Techniques
. Descriptive statistics — averages, medians, sums across segments
. Trend analysis — Year-over-Year (YoY) comparisons
. Segmentation analysis — by credit score, age group, employment type, marital status
. Risk/default rate calculation

### 🚀 PREREQUISITES
. Microsoft Excel (2016 or later) 

. Power BI Desktop (2.155.756.0 version)

### Steps to Run
1. Data Collection

Sourced the raw loan dataset (Loan_default.xlsx) containing borrower demographics, financial details, and loan attributes

2. Data Preparation & Feature Engineering

Created derived columns using formulas:
Identifier — categorized borrowers into age groups (Adult/NA) using IF(AND(Age>=20, Age<=39), "Adult", "NA")
Credit Category — flagged credit score as High/NA using IF(CreditScore>650, "High", "NA")
Year — extracted year from Loan Date using YEAR() formula
Cleaned and validated data types (dates, numeric fields, categorical fields)

3. Data Aggregation (Pivot Tables)

Built pivot summary sheets to pre-aggregate key metrics:
Sum of Loan Amount by Loan Purpose (Sheet1)
Average Income by Employment Type (Sheet2)
Sum of Loan Amount by Age Category (Sheet3)
These served as the base data for chart visuals

4. Exploratory Data Analysis (EDA)

Analyzed default rate distribution across employment type, age group, and credit score bins
Computed Year-over-Year (YoY) changes in loan amount and default volume
Segmented loan amounts by marital status, education, mortgage, and dependents

5. Dashboard Design & Layout Planning

Grouped insights into 3 logical dashboard pages:
Page 1: Loan Default & Overview (high-level KPIs and trends)
Page 2: Applicant Demographics & Financial Profile (borrower segmentation)
Page 3: Financial Risk Metrics (YoY trends and flow analysis)

6. Visualization Building

Selected appropriate chart types per insight:
Area/line charts for trends (loan amount by purpose, income by employment)
Donut chart for demographic proportions (age × marital status)
Bar charts for categorical comparisons (credit score bins, education type)
Sankey/flow diagram for multi-dimensional relationships (credit score → marital status; employment → income bracket)

7. Interactivity & Filters

Added slicers/filters (e.g., Employment Type, Income Bracket) to enable drill-through analysis

8. Formatting & Styling

Applied consistent color themes per dashboard page (blue/orange/green/yellow/gray)
Added titled banners and labeled data points for readability

9. Validation & Review

Cross-checked pivot table totals against raw data to ensure accuracy
Verified visual labels and percentages matched underlying calculations

10. Final Packaging

Compiled all 3 dashboard pages into the final report/workbook
Exported/screenshot dashboards for documentation and sharing

## 📸 SCREENSHOTS

### Applicant Demographics & Financial Profile
![Applicant Demographics](images/applicant_demographics.png)

### Financial Risk Metrics
![Financial Risk Metrics](images/financial_risk_metrics.png)

### Loan Default & Overview
![Loan Default Overview](images/loan_default_overview.png)


## 📈 KEY METRICS / DAX MEASURES

### DAX 1
YOY default loans change = 
DIVIDE(
    CALCULATE(
        COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)]))
    ) 
    - 
    CALCULATE(
        COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)])) - 1
    ),
    CALCULATE(
        COUNTROWS(FILTER('Loan_default', 'Loan_default'[Default] = TRUE())),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)])) - 1
    ),
    0
) * 100

. Calculates the percentage change in the number of defaulted loans compared to the previous year, using the current year (derived from the max loan date in context) vs. the prior year — returning 0 if the denominator is blank/zero (avoiding divide-by-zero errors).

### DAX 2
YTD loan amount = 
CALCULATE(
    SUM('Loan_default'[LoanAmount]),
    DATESYTD('Loan_default'[Loan Date (DD-MM-YYYY)].[Date]),
    ALLEXCEPT('Loan_default', Loan_default[Credit score bins], Loan_default[MaritalStatus])
)

 . Calculates the Year-to-Date sum of loan amounts, using DATESYTD on the loan date column, while ALLEXCEPT removes all filters except Credit Score Bins and Marital Status — so the total stays sliced by those two dimensions regardless of other filters/slicers applied on the report page

### DAX 3 
Default Rate by Year = 
VAR totalloans =
    CALCULATE(
        COUNTROWS('Loan_default'),
        ALLEXCEPT('Loan_default', 'Loan_default'[Year])
    )
VAR defaults =
    CALCULATE(
        COUNTROWS('Loan_default'),
        'Loan_default'[Default] = TRUE(),
        ALLEXCEPT('Loan_default', 'Loan_default'[Year])
    )
RETURN
    DIVIDE(defaults, totalloans) * 100

. Uses variables to first calculate total loans and total defaulted loans for each year (via ALLEXCEPT to retain only the Year filter context), then returns the default rate as a percentage using DIVIDE (which safely handles divide-by-zero)

### DAX 4
average loan amount highcredit = 
AVERAGEX(
    FILTER('Loan_default', 'Loan_default'[Credit score bins] = "High"),
    'Loan_default'[LoanAmount]
)

. Filters the table to only rows where Credit score bins = "High", then calculates the average LoanAmount across those filtered rows using AVERAGEX (row-by-row iteration)

### DAX 5 
median by credit score bins = 
MEDIANX('Loan_default', 'Loan_default'[LoanAmount])

. Calculates the median LoanAmount using MEDIANX to iterate row-by-row. When placed in a visual sliced by Credit Score Bins, it returns the median loan amount for each bin (Low, Medium, High, Very Low)

### DAX 6 
YOY loan amount change = 
DIVIDE(
    CALCULATE(
        SUM(Loan_default[LoanAmount]),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)]))
    ) 
    - 
    CALCULATE(
        SUM('Loan_default'[LoanAmount]),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)])) - 1
    ),
    CALCULATE(
        SUM('Loan_default'[LoanAmount]),
        'Loan_default'[Year] = YEAR(MAX('Loan_default'[Loan Date (DD-MM-YYYY)])) - 1
    ),
    0
) * 100

. Calculates the percentage change in total loan amount disbursed for the current year (based on the max loan date in context) versus the previous year, using DIVIDE to safely avoid divide-by-zero errors.


