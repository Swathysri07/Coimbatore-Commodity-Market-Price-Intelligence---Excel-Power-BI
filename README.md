# Coimbatore Commodity Market Price Intelligence Dashboard (2023–2026)

An interactive Power BI project analysing agricultural commodity market prices across Coimbatore district, Tamil Nadu. The project uses Excel Power Query for data preparation and Microsoft Power BI for data modelling, DAX calculations, visual analysis and dashboard development.

---

## 1. Project Overview

Agricultural commodity prices can vary across markets, commodities, grades and time periods. Understanding these variations helps users compare market price levels and identify commodities with relatively higher or lower prices.

This project analyses daily agricultural commodity market price records from Coimbatore district between January 2023 and December 2026 (data available up to 5 December 2026).

The dashboard provides insights into:

- Monthly and quarterly price movements.
- Market-wise commodity price differences.
- Average modal price comparisons across market types.
- Grade-wise price variations.
- Commodity price ranges and price gaps.

## 2. Project Objectives

- Analyse agricultural commodity prices across Coimbatore markets.
- Compare average modal prices across different markets and commodities.
- Identify commodities with relatively higher and lower price levels.
- Examine monthly and quarterly price movements.
- Compare prices across Local and FAQ grades.
- Understand the difference between average maximum and minimum prices.
- Present findings through interactive Power BI dashboards.

## 3. Dataset Information

**Dataset:** Variety-wise Daily Market Prices Data of Commodity

**Source:** [Open Government Data Platform India – data.gov.in](https://data.gov.in/)

**Publishing Department:** Directorate of Marketing and Inspection (DMI), Ministry of Agriculture and Farmers Welfare, Government of India.

| Attribute | Details |
|---|---|
| Domain | Agriculture and Agricultural Markets |
| Geographical Scope | Coimbatore district, Tamil Nadu, India |
| Data Period | 1 January 2023 – 5 December 2026 |
| Original Records | 365,313 |
| Final Cleaned Records | 361,723 |
| Columns | 11 |
| Commodities | 90 |
| Markets | 53 |
| Varieties | 113 |
| Grades Retained | Local and FAQ |

### Dataset Fields

| Column | Description |
|---|---|
| Arrival_Date | Date of commodity arrival |
| Commodity | Commodity name |
| Commodity_Code | Commodity identifier |
| District | District name |
| Grade | Commodity grade |
| Market | Market name |
| Max_Price | Reported maximum price |
| Min_Price | Reported minimum price |
| Modal_Price | Reported modal price |
| State | State name |
| Variety | Commodity variety |

## 4. Data Preparation and Cleaning

The original CSV file was imported into Excel Power Query for data profiling, cleaning and transformation before loading it into Power BI.

### Data Cleaning Activities

- Corrected data types, including date, decimal and text fields.
- Interpreted arrival dates using the DD/MM/YYYY format.
- Checked missing values and duplicate records.
- Removed records containing invalid price relationships.
- Investigated and removed a confirmed abnormal price entry.
- Standardised commodity, variety and market names.
- Removed exact duplicate records after text standardisation.
- Excluded records belonging to the Small grade; retained Local and FAQ.
- Investigated an unusual price period across selected markets and excluded the affected records due to suspected unit inconsistency.
- Standardised the market name Kinathukadavu.
- Retained unusual price observations when there was insufficient evidence to classify them as errors.

### Data Transformation

Two custom columns were created in Power Query:

| Custom Column | Purpose |
|---|---|
| Market_Type | Categorises markets into APMC, Uzhavar Sandhai and Other. |
| Price_Gap_% | Calculates the percentage difference between maximum and minimum prices relative to modal price. |

### Data Cleaning Summary

| Description | Record Count |
|---|---:|
| Original Records | 365,313 |
| Final Cleaned Records | 361,723 |
| Records Removed | 3,590 |
| Records Retained | 99.02% |

## 5. Data Modelling

A star-schema data model was developed in Power BI to organise the fact data and supporting dimensions.

### Model Structure

**Fact Table**
- `cmdt_data`

**Dimension Tables**
- `Calendar`
- `Dim_Market`
- `Dim_Commodity`
- `Dim_Grade`

### Relationships

| Dimension Table | Fact Table Column | Relationship |
|---|---|---|
| Calendar[Date] | cmdt_data[Arrival_Date] | One-to-Many |
| Dim_Market[Market] | cmdt_data[Market] | One-to-Many |
| Dim_Commodity[Commodity] | cmdt_data[Commodity] | One-to-Many |
| Dim_Grade[Grade] | cmdt_data[Grade] | One-to-Many |

The Calendar table was marked as a Date Table, and Month was sorted using Month Number to maintain the correct chronological order.

## 6. DAX Measures

The following DAX measures were created to support the dashboard calculations.

### Average Modal Price

```dax
Average Modal Price =
AVERAGE(cmdt_data[Modal_Price])
```

### Average Max Price

```dax
Average Max Price =
AVERAGE(cmdt_data[Max_Price])
```

### Average Min Price

```dax
Average Min Price =
AVERAGE(cmdt_data[Min_Price])
```

### Average Price Gap

```dax
Average Price Gap =
AVERAGE(cmdt_data[Max_Price]) -
AVERAGE(cmdt_data[Min_Price])
```

### Highest Modal Price

```dax
Highest Modal Price =
MAX(cmdt_data[Modal_Price])
```

A Top Market calculation was also developed to identify the market with the highest Average Modal Price.

## 7. Dashboard Development

The Power BI report contains three interactive dashboard pages. Each page focuses on a different area of commodity price analysis.

### Page 1 – Overview

**Dashboard Screenshot**

![Overview Dashboard](images/page1-overview.png)

This page provides a high-level summary of the dataset and overall price patterns.

| Visualization | Chart Type | Purpose |
|---|---|---|
| KPI Overview | Card Visuals | Displays total records, commodities, markets, Average Modal Price and Average Price Gap %. |
| Monthly Price Trend | Line Chart | Examines monthly changes in Average Modal Price. |
| High Average Price Markets | Clustered Bar Chart | Compares Average Modal Price across selected markets. |
| Top 10 Commodities by Average Modal Price | Treemap | Highlights commodities with higher average modal prices. |

**Key Findings**

- The cleaned dataset contains 361,723 records covering 90 commodities and 53 markets.
- The overall Average Modal Price is ₹5,560.
- The Average Price Gap percentage is 15%.
- March recorded the lowest displayed monthly average at ₹4,824, while October recorded the highest at ₹6,092.
- Anaimalai APMC recorded the highest displayed market average, at approximately ₹18,000.
- Apple, Garlic and Pomegranate appeared among the top commodities by Average Modal Price.

### Page 2 – Market & Commodity Analysis

**Dashboard Screenshot**

![Market and Commodity Analysis Dashboard](images/page2-market-commodity.png)

This page explores market-level price differences, quarterly movements and commodity price comparisons across individual markets.

| Visualization | Chart Type | Purpose |
|---|---|---|
| KPI Overview | Card Visuals | Summarises market coverage, commodity coverage, highest modal price and top market. |
| Quarter-wise Market Type Price Movement | Ribbon Chart | Compares Average Modal Price rankings across market types and quarters. |
| Market-wise Commodity Price Comparison | Matrix Heatmap | Displays Average Modal Price for different commodity and market combinations. |
| Average Modal Price by Market Type | Waterfall Chart | Compares average price levels across APMC, Other and Uzhavar Sandhai. |

**Key Findings**

- Anaimalai APMC was identified as the Top Market.
- Uzhavar Sandhai recorded the highest Average Modal Price among the three market types in the displayed comparison.
- In the quarterly comparison, Uzhavar Sandhai remained the highest-priced market type across all four quarters.
- Q3 recorded approximately ₹5,956 for Uzhavar Sandhai, while Q1 recorded approximately ₹5,049.
- The matrix highlighted differences in commodity prices across individual markets. For example, Garlic recorded approximately ₹29,012 at Kurichi Uzhavar Sandhai and ₹25,667 at Sulur.
- Dry Chillies at Karamadai recorded an average of approximately ₹26,000.

### Page 3 – Grade & Price Analysis

**Dashboard Screenshot**

![Grade and Price Analysis Dashboard](images/page3-grade-price.png)

This page focuses on commodity price ranges, grade-level comparisons and the relationship between Average Modal Price and Average Price Gap.

| Visualization | Chart Type | Purpose |
|---|---|---|
| KPI Overview | Card Visuals | Displays total records, Average Max Price, Average Min Price, Average Price Gap and Average Price Gap %. |
| Commodity Price Range Comparison | Clustered Bar Chart | Compares average maximum and minimum prices across commodities. |
| Grade-wise Price Comparison | Clustered Column Chart | Compares Average Modal Price between Local and FAQ grades. |
| Commodity Price vs Price Gap Analysis | Scatter Chart | Examines the relationship between average modal prices and price gaps across commodities. |
| Grade-wise Price by Market Type | Clustered Column Chart | Compares grade-level prices across market types. |

**Key Findings**

- Average Max Price was ₹5,757, while Average Min Price was ₹4,919.
- The Average Price Gap was ₹838, and the Average Price Gap percentage was 15%.
- Apple, Garlic and Pomegranate appeared among the commodities with higher average price ranges.
- Local grade recorded a higher Average Modal Price than FAQ grade in the displayed comparison.
- The scatter chart showed that most commodities were concentrated in the lower modal-price range, while a smaller group had wider price gaps.
- Uzhavar Sandhai recorded the highest displayed Average Modal Price for Local grade among the compared market types.

## 8. Interactive Dashboard Features

The report includes slicers to support interactive exploration of the commodity price data.

| Dashboard Page | Available Filters |
|---|---|
| Overview | Year, Market Type, Market, Commodity |
| Market & Commodity Analysis | Year, Market Type, Commodity |
| Grade & Price Analysis | Year, Market Type, Grade, Commodity |

Users can select different filter combinations to examine the corresponding changes in KPIs and visualisations.

## 9. Tools and Technologies Used

| Tool | Usage |
|---|---|
| Microsoft Excel | Initial data inspection and preparation |
| Power Query | Data cleaning, transformation and custom columns |
| Microsoft Power BI | Data modelling, DAX calculations and dashboard development |
| DAX | Measures and calculated dimension tables |
| GitHub | Project version control and documentation |

## 10. Skills Demonstrated

- Data cleaning and preprocessing
- Power Query transformations
- Data profiling and validation
- Star-schema data modelling
- DAX measures and calculated tables
- KPI development
- Time-based analysis
- Market and commodity price comparison
- Data visualisation and dashboard design
- Business insight development
- Technical documentation

## 11. Project Limitations

- The dataset covers Coimbatore district only and does not represent all markets across Tamil Nadu.
- The available data contains reported prices but does not provide sales quantity, arrival volume, revenue or profit.
- The dataset does not specify the unit associated with the price values; therefore, the analysis does not interpret prices as per kilogram or per quintal.
- The 2026 data covers only the period up to 5 December 2026.
- The number of records available for 2023 is lower than the later years, so year-wise comparisons should be interpreted carefully.
- Price differences across markets do not establish the reasons behind those differences.
- The Waterfall chart's combined total represents the sum of category averages and should not be interpreted as an overall average price.

## 12. Conclusion

The Coimbatore Agricultural Commodity Price Analysis Dashboard demonstrates how raw government market-price data can be transformed into an interactive analytical report using Excel Power Query and Power BI.

The project combines data cleaning, transformation, data modelling, DAX calculations and visual analysis to explore commodity prices across markets, grades and time periods.

The three dashboard pages provide different perspectives: an overall market overview, detailed market and commodity comparisons, and grade-level price analysis.

The final report helps users explore price patterns, compare market-level differences and identify commodities with relatively higher or lower average price levels.

## 13. Project Files

The GitHub repository is organised as follows:

```text
Coimbatore-Commodity-Price-Analysis/
│
├── README.md
│
├── PowerBI/
│   └── Coimbatore_Commodity_Price_Analysis.pbix
│
├── Dataset/
│   └── README.md
│
└── images/
    ├── page1-overview.png
    ├── page2-market-commodity.png
    ├── page3-grade-price.png
    ├── data-model.png
    └── data-cleaning.png
```

*The dataset folder can contain source information or a download note if the original CSV is not included in the repository.*

---

**Tools Used:** Microsoft Excel | Power Query | Microsoft Power BI | DAX | GitHub

**Project Domain:** Agriculture & Market Price Analytics
