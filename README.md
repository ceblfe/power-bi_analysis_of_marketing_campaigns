

# **Analysis of DH Marketing Campaigns**

This repository contains the final project for the **Power BI Course**, focused on analyzing the marketing performance of **DH Marketing Consultants**.  
The goal of the project is to extract, clean, model, and visualize data from a marketing dataset, generating insights about customers, products, campaigns, and purchasing behavior.

---

## **📁 Repository Structure**

| File | Description |
|------|-------------|
| **AnalysisMarketingCampaigns.pdf** | PDF export of the Power BI report, containing all dashboards and visualizations. |
| **AnalysisMarketingCampaigns.pbix** | Power BI Desktop file with the full data model, ETL transformations, DAX measures, and visual dashboards. |
| **AnalysisMarketingCampaigns.dax** | DAX Studio export containing all calculated measures used in the project. |
| **marketing_campaign.xlsx** | Source dataset used for the ETL and analysis in format xlsx. |
| **marketing_campaign.csv** | Source dataset used for the ETL and analysis in format csv. |

---

## **📌 Project Overview**

DH Marketing Consultants requested a complete analytical study of their marketing data.  
The objective was to generate business value by exploring customer behavior, campaign performance, product sales, and temporal patterns.

The analysis is structured around three main dimensions:

- **Dates**
- **Campaigns**
- **Products**

---

## **🛠️ ETL Process (Extract, Transform, Load)**

The dataset was downloaded from Kaggle:

> `https://www.kaggle.com/datasets/rodsaldanha/marketing-campaign` [(kaggle.com)](https://www.kaggle.com%2Fdatasets%2Frodsaldanha%2Fmarketing-campaign)

The ETL process was performed in **Power Query (M Language)** and included:

### **Extraction**
- Import of the Excel dataset into Power BI.

### **Transformation**
- Cleaning and formatting of columns.
- Renaming fields for clarity.
- Removing empty rows/columns.
- Creating dimension tables (e.g., *Education*, *Marital Status*).
- Combining and restructuring columns where needed.
- Building a **Date table** for time intelligence.
- Preparing a star‑schema‑like data model.

### **Load**
- Loading the cleaned tables into the Power BI data model.

---

## **📊 Data Model**

A star‑schema approach was implemented, including:

- **Fact table**: marketing campaign data  
- **Dimension tables**:  
  - Customers  
  - Products  
  - Campaigns  
  - Dates  
  - Education  
  - Marital Status  
  - Children categories  

This structure enables efficient filtering, slicing, and DAX calculations.

---

## **📐 DAX Measures**

The project includes the required DAX metrics:

- **Total Customers**
- **Average Customer Income**
- **Total Purchases by Product**
- **Total Campaign Acceptance**
- **Calendar table with time intelligence**
- Additional KPIs for:
  - Campaign response
  - Product category performance
  - Web visits vs. web purchases
  - Customer segmentation

All measures are included in the file **CesarBlancoFernandez.dax**.

---

## **📈 Visualizations**

The Power BI report contains **three different pages** of dashboards, including:

### **1. General Overview**
- Customer demographics  
- Income and age segmentation  
- Web visits and purchases  
- Monthly customer registrations  
- Product sales distribution  

### **2. Campaign Analysis**
- Acceptance rate per campaign  
- Campaign performance by:
  - Age range  
  - Income level  
  - Education  
  - Marital status  
- Comparison between campaign acceptance and campaign response  

### **3. Product Analysis**
- Total products sold by:
  - Age range  
  - Income level  
- Product category distribution  
- Monthly product totals  
- Cross‑filtering panels  

### **Filters & Navigation**
- At least **two synchronized slicers**  
- Buttons and bookmarks for navigation  
- Interactive charts (line, bar, stacked bar, donut, tables, matrices)

---

## **📦 Deliverables**

As required by the course, the project includes:

1. **Power BI file (.pbix)**  
2. **PDF export of the dashboards**  
3. **DAX Studio export (.dax)**  
4. **Source dataset (.xlsx)**
5. **Source dataset (.csv)** 

All files are included in this repository.

---

# 📈 Dashboard - Marketing Campaign Analysis

The dashboard is included in the PDF file: **AnalysisMarketingCampaigns.pdf**.

The dashboard consists of **9 slides**. Each slide is described below.

## Slide 1
**Dashboard Cover**

## Slide 2: INDEX – Marketing Campaigns
Contains navigation buttons linking to the different sections:

- General Data  
- Customers  
- Dates  
- Campaigns 1  
- Campaigns 2  
- Products  
- By Products

## Slide 3: General Data
This slide presents an overview with key metrics and visuals.

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear Year filter button
- **Navigation**: Forward and backward arrows
- **KPIs / Cards** (7):
  - Average web visits
  - Total web visits
  - Complaints
  - Total customers
  - Products per customer
  - Average discount
  - Average days since last purchase
- **Charts** (4):
  - Campaign acceptance (bar chart)
  - Sales by product (bar chart)
  - Average purchases: Store / Catalog / Web (donut chart)
  - Customer registration by month (line chart)
- **Slicer**: Year filter

## Slide 4: Customers
Customer profile analysis to help define the target audience (age, income, children, education, marital status).

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear Year filter button
- **Navigation**: Forward and backward arrows
- **Charts** (5):
  - Customers by income range (bar chart)
  - Customers by age range (bar chart)
  - Customers by education (treemap)
  - Number of children per customer (donut chart)
  - Customers by marital status (treemap)
- **Slicer**: Year filter

## Slide 5: Dates
Time-based analysis showing the influence of parameters over time on purchases, products, campaigns, web activity, etc.

**Filters available**:
- Year
- Income range
- Age range
- Marital status
- Education
- Number of children

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear filters button
- **Navigation**: Forward and backward arrows
- **Charts** (3):
  - Purchase type (Store / Web / Catalog) by quarter (stacked bar chart)
  - Total products + Campaign acceptance by month (line + bar combination)
  - Web purchases + Web visits by day of the week (line + bar combination)

**Note**: Filters are synchronized across all slides.

## Slide 6: Campaigns 1
Campaign performance deep-dive.

**Filters**:
- Year
- Quarter
- Month

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear filters button
- **Navigation**: Forward and backward arrows
- **Charts** (2):
  - Acceptance by campaign (donut chart)
  - Total campaign acceptance vs responses (pie chart)
- **Tables** (2):
  - Campaign acceptance by age range
  - Campaign acceptance by income range

**Note**: Filters are synchronized across all slides.

## Slide 7: Campaigns 2
Continuation of campaign analysis — segmented by demographics.

**Filters**:
- Year
- Quarter
- Month

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear filters button
- **Navigation**: Forward and backward arrows
- **Charts** (2):
  - Campaign acceptance by marital status (stacked bar chart)
  - Campaign acceptance by education (stacked bar chart)

**Note**: Filters are synchronized across all slides.

## Slide 8: Products
Product performance and customer behavior analysis.

**Filters** (6):
- Year
- Quarter
- Month
- Marital status
- Education
- Number of children

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear filters button
- **Navigation**: Forward and backward arrows
- **Cards** (2):
  - Average products per customer
  - Maximum products sold in a single day
- **Charts** (2):
  - Total products by age range (donut chart)
  - Total products by income range (bar chart)

**Note**: Filters are synchronized across all slides.

## Slide 9: By Products
Detailed breakdown by individual product categories.

**Filters** (6):
- Year
- Quarter
- Month
- Marital status
- Education
- Number of children

**Contains:**
- **Buttons**:
  - INDEX button
  - Clear filters button
- **Navigation**: Backward arrow only
- **Charts** (2):
  - Percentage by product (donut chart)
  - Products by age range (stacked bar chart)

**Note**: Filters are synchronized across all slides.

---

## **🚀 Purpose of the Project**

This project demonstrates:

- Proficiency in **Power Query**, **data modeling**, and **ETL**  
- Ability to design a **star schema**  
- Creation of **DAX measures** for business intelligence  
- Development of **interactive dashboards**  
- Analytical interpretation of marketing data  

It serves as a complete end‑to‑end BI solution for marketing analytics.

