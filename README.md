# Real Estate Analytics Dashboard | Power BI

## 1. Project Overview

The **Real Estate Analytics Dashboard** is an interactive data visualization project developed using Microsoft Power BI. The project focuses on analysing residential property sales data to understand property prices, property characteristics, and geographical distribution.

The dashboard presents important real estate information through interactive charts, a geographical map, and a square-footage range slicer. It helps users explore how property prices vary according to the number of bedrooms, bathrooms, waterfront availability, and property location.

## 2. Project Objectives

- Analyse residential property sales data.
- Understand the relationship between property features and selling prices.
- Compare average property prices based on bedrooms and bathrooms.
- Analyse the price difference between waterfront and non-waterfront properties.
- Visualize property locations using geographical coordinates.
- Provide an interactive filter to explore properties based on living area.
- Present the analysis through a clear and user-friendly dashboard.

## 3. Dataset Description

**Dataset Name:** `kc_house_data.csv`

**Dataset Source:** King County House Sales Dataset

**Original Dataset Details:**
- Total Records: 21,613
- Total Columns: 21
- Data Type: Structured tabular data
- File Format: CSV

### Important Dataset Columns

| Column | Description |
|---|---|
| id | Unique property identification number |
| date | Date of property sale |
| price | Selling price of the property |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| sqft_living | Interior living area in square feet |
| sqft_lot | Total land area in square feet |
| floors | Number of floors |
| waterfront | Indicates whether the property has a waterfront view |
| view | Property view rating |
| condition | Overall condition of the property |
| grade | Construction and design grade |
| sqft_above | Square footage above ground |
| sqft_basement | Basement area in square feet |
| yr_built | Year the property was constructed |
| yr_renovated | Year of renovation |
| zipcode | Property postal code |
| lat | Geographical latitude |
| long | Geographical longitude |
| sqft_living15 | Average living area of the nearest 15 properties |
| sqft_lot15 | Average lot area of the nearest 15 properties |

## 4. Tools and Technologies Used

**Microsoft Power BI**
- Report and dashboard creation
- Data visualization
- Interactive filtering
- Conditional formatting

**Power Query**
- Data cleaning
- Data transformation
- Data type modification
- Query preparation

**CSV Dataset**
- Source data for property sales analysis

## 5. Data Preparation and Transformation

The dataset was imported into Power BI using the CSV file.

The following preparation activities were performed:

1. Imported the `kc_house_data.csv` dataset.
2. Reviewed the available columns and data types.
3. Prepared the main property sales query named `FactPropertySales`.
4. Created supporting queries named `DimProperty` and `DimDate`.
5. Corrected data types for numerical columns such as `price` and `sqft_living`.
6. Prepared calculated fields including:
   - `PropertyAge`
   - `PricePerSqFt`
7. Filtered out records with zero bedrooms or zero bathrooms during data preparation.

**Note:** The original dataset contains 21,613 records. The expected record count after the bedroom and bathroom filters is 21,597.

## 6. Dashboard Visualizations

The dashboard contains five main visualizations.

### 6.1 Property Location Map

**Visualization:** Map

**Fields Used:**
- Latitude: `lat`
- Longitude: `long`
- Bubble Size: `price`
- Bubble Colour: Price-based conditional formatting

**Purpose:**

Displays the geographical distribution of properties using latitude and longitude coordinates. Bubble sizes represent property prices, while gradient colour formatting helps distinguish properties according to their price values.

### 6.2 Average Price by Bedrooms

**Visualization:** Clustered Column Chart

**Fields Used:**
- X-axis: `bedrooms`
- Y-axis: `price`
- Aggregation: Average

**Purpose:**

Compares the average selling price of properties according to the number of bedrooms. It helps identify how bedroom count relates to property prices.

A visual-level filter was applied to exclude unusually high bedroom-count values above 11 from this chart.

### 6.3 Average Price by Bathrooms

**Visualization:** Clustered Bar Chart

**Fields Used:**
- Y-axis: `bathrooms`
- X-axis: `price`
- Aggregation: Average

**Purpose:**

Displays the average property price for different bathroom counts. This visualization helps compare property prices based on bathroom availability.

### 6.4 Average Price by Waterfront

**Visualization:** Clustered Column Chart

**Fields Used:**
- X-axis: `waterfront`
- Y-axis: `price`
- Aggregation: Average

**Category Interpretation:**
- 0 – No waterfront
- 1 – Waterfront available

**Purpose:**

Compares the average selling prices of properties with and without waterfront views. It helps understand the relationship between waterfront availability and property value.

### 6.5 Square Footage Range Slider

**Visualization:** Between Slicer

**Field Used:** `sqft_living`

**Purpose:**

Allows users to select a minimum and maximum living-area range. The other dashboard visualizations can respond to the selected square-footage range, making the analysis interactive.

## 7. Dashboard Design and Colour Theme

The dashboard uses a luxury-inspired black, dark brown, and gold colour combination.

| Design Element | Colour Code |
|---|---|
| Main Background | `#30231F` |
| Visual Background | `#25211F` |
| Antique Gold | `#A87932` |
| Highlight Gold | `#D4AF62` |
| Light Gold | `#F1D18A` |
| Muted Gold | `#80613A` |
| Text Colour | `#FFFFFF` |
| Gridlines | `#51443A` |

The colour theme provides a consistent appearance across all visualizations and improves readability.

## 8. Key Analytical Insights

The dashboard supports the following types of analysis:

- Compare average property prices across different bedroom counts.
- Examine the relationship between bathroom count and average property prices.
- Compare waterfront and non-waterfront property values.
- Explore the geographical distribution of properties and their prices.
- Filter properties according to their living-area range.
- Identify differences in property prices across different property characteristics.

## 9. Dashboard Preview

<img width="888" height="498" alt="Screenshot 2026-12-04 133106" src="https://github.com/user-attachments/assets/f9153398-7f06-4cd9-8cae-d9e6555073d0" />

## 10. Project Files

The project repository can contain the following files:

- `README.md` – Project documentation.
- `dashboard.png` – Dashboard screenshot.
- `kc_house_data.csv` – Source dataset.
- `Real_Estate_Analytics.pbix` – Power BI project file.

## 11. Conclusion

The Real Estate Analytics Dashboard provides an interactive way to explore residential property sales data using Microsoft Power BI.

By combining geographical mapping, average price comparisons, and dynamic filtering, the dashboard makes it easier to understand how property characteristics influence selling prices.

This project demonstrates practical skills in data preparation, data transformation, data visualization, conditional formatting, and interactive dashboard development using Power BI.

## Technologies

`Microsoft Power BI` `Power Query` `Data Analysis` `Data Visualization` `Dashboard Design`
