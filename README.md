# Electric-Vehicle-Analysis
## Table of content
-	[Project Overview](#project-overview)
-	[Dataset Description](#dataset-description)
-	[Data Dictionary](#data-dictionary)
-	[Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
-	[Data cleaning](#data-cleaning)
-	[Data Analysis](#data-analysis)
-	[Data Visualization](#data-visualization)
-	[Key Insights](#key-insights)
-	[Recommendations](#recommendations)
-	[Conclusion](#conclusion)
 ## Project Overview

This project focuses on analyzing Electric Vehicle (EV) adoption trends using an interactive dashboard built with Power BI. The goal of the project is to uncover patterns in electric vehicle growth, manufacturer performance, vehicle type distribution, CAFV eligibility, and geographic adoption trends.

The dashboard provides a clear view of how electric vehicles are growing across different states, manufacturers, and model years. It also helps stakeholders understand market demand, clean energy adoption, and the performance of Battery Electric Vehicles (BEV) and Plug-in Hybrid Electric Vehicles (PHEV).

The analysis was carried out using data cleaning, transformation, exploratory data analysis, and visualization techniques.
## Tools Used
- Microsoft Excel
- Power BI
- Power Query
- DAX (Data Analysis Expressions)

## Dataset Description
The dataset contains records of registered electric vehicles across different locations in the United States.

The data includes:

Vehicle Identification Number (VIN)
- County
- City
- State
- Postal Code
- Model Year
- Manufacturer
- Vehicle Model
- Electric Vehicle Type
- Electric Range
- CAFV Eligibility
- Utility Provider

The dataset was used to analyze:

- Growth of EV adoption over time
- Top-performing EV manufacturers
- Most popular EV models
- Distribution of BEV and PHEV vehicles
- Geographic spread of electric vehicles
- Clean Alternative Fuel Vehicle eligibility status

## Data Dictionary
| Column Name | Data Type | Description |
|---|---|---|
| VIN | Text | Unique Vehicle Identification Number assigned to each vehicle |
| County | Text | County where the vehicle is registered |
| City | Text | City where the vehicle is registered |
| State | Text | State where the vehicle is registered |
| Postal Code | Number | ZIP or postal code of the vehicle registration area |
| Model Year | Number | Year the vehicle model was manufactured |
| Make | Text | Vehicle manufacturer or brand |
| Model | Text | Specific vehicle model name |
| Electric Vehicle Type | Text | Type of electric vehicle such as BEV or PHEV |
| Clean Alternative Fuel Vehicle (CAFV) Eligibility | Text | Indicates whether the vehicle qualifies for clean alternative fuel incentives |
| Electric Range | Number | Maximum driving distance supported by electric power |
| Base MSRP | Number | Manufacturer’s suggested retail price of the vehicle |
| Legislative District | Number | Legislative district where the vehicle is registered |
| DOL Vehicle ID | Number | Department of Licensing unique vehicle identification number |
| Vehicle Location | Text | Geographic coordinates or vehicle registration location |
| Electric Utility | Text | Electric utility provider serving the vehicle location |
| 2020 Census Tract | Number | Census tract classification based on the 2020 census |

## Exploratory Data Analysis (EDA)

Several exploratory analyses were performed to understand the structure and trends within the dataset.

**Key EDA Questions**

**1. How many electric vehicles are in the dataset?**
Total EV vehicles recorded: 150.48K

**2. What is the average electric range?**
Average electric range: 67.88 km

**3. Which EV type dominates the market?**
Battery Electric Vehicles (BEV) account for approximately 78%
Plug-in Hybrid Electric Vehicles (PHEV) account for approximately 22%

**4. Which manufacturer has the highest EV registrations?**
Tesla recorded the highest number of vehicles.

**5. Which vehicle models are most popular?**
- Tesla Model Y
- Tesla Model 3
- Nissan Leaf
  
**6. How has EV adoption changed over time?**
EV adoption increased significantly after 2018.
Peak registrations occurred around 2023.

**7. Which states have the highest EV adoption?**
Strong EV adoption was observed across several U.S. states, especially in Washington.

## Data Cleaning
**The following data cleaning processes were performed before analysis:**
- Handling Missing Values
- Checked for null and blank records.
- Replaced or removed incomplete records where necessary.
- Removing Duplicates
- Duplicate vehicle records were identified and removed.
- Standardizing Data
  
**Standardized text formatting for:**
- State names
- Vehicle manufacturers
- Vehicle models
  
**Data Type Conversion**
- Converted:
- Model Year to numeric format
- Electric Range to numeric values
  
**Filtering Invalid Records**
- Removed records with:
- Invalid model years
- Negative electric range values
  
**Data Transformation**

- Created calculated columns and measures using DAX for:
  
1 Total vehicles

2 Average electric range

3 BEV percentage

4 PHEV percentage

## Data Analysis
**1. Vehicle Type Analysis**

Battery Electric Vehicles dominate the dataset, showing strong market preference for fully electric transportation.

| Vehicle Type | Percentage |
|---|---|
| BEV | 78% |
| PHEV | 22% |

**2. EV Growth Trend**

The number of electric vehicles increased significantly after 2020, indicating rapid market growth and increased adoption.

**3. Manufacturer Analysis**

Tesla recorded the highest number of registered vehicles, followed by Nissan and Chevrolet.

| Manufacturer | Vehicle Count |
|---|---|
| Tesla | 68K+ |
| Nissan | 13K+ |
| Chevrolet | 12K+ |
| Ford | 7K+ |

**4. CAFV Eligibility Analysis**

Vehicles were categorized based on their Clean Alternative Fuel Vehicle eligibility status:
- Eligible
- Not Eligible
- Eligibility Unknown

A large percentage of vehicles qualified for clean fuel incentives.

**5. Geographic Analysis**

The map visualization shows that electric vehicle adoption is concentrated in specific states with stronger infrastructure and environmental policies.

## Data Visualization

The dashboard contains the following visualizations:

| Visualization | Purpose |
|---|---|
| KPI Cards | Display total EVs and average range |
| Line Chart | Show EV growth by model year |
| Donut Charts | Compare BEV and PHEV distribution |
| Bar Chart | Compare manufacturers |
| Treemap | Show top vehicle models |
| Map Visualization | Display EV distribution across states |
| Slicers | Enable interactive filtering |

![Electric Vehicle Dashboard](images/electric-vehicle-dashboard.png)

## Key Insights
**1. Tesla Dominates the EV Market**
Tesla recorded the highest number of electric vehicle registrations.

**2. BEVs Lead the Market**
Battery Electric Vehicles account for most EV registrations.

**3. Rapid EV Growth**
Electric vehicle adoption increased significantly after 2020.

**4. Model Y is the Most Popular EV**
Tesla Model Y recorded the highest registrations.

**5. Strong CAFV Eligibility**
Many vehicles qualified under clean energy programs.

**6. Geographic Concentration**
Certain states show stronger EV adoption due to infrastructure and policy support.



## Recommendations
**1. Improve Charging Infrastructure**
States with lower EV adoption should increase charging station availability.

**2. Increase Government Incentives**
Tax credits and clean energy programs can encourage more EV adoption.

**3. Invest in Battery Technology**
Manufacturers should focus on improving battery range and charging efficiency.

**4. Improve Data Quality**
Future datasets should reduce unknown CAFV eligibility records.

**5.Increase Public Awareness**
Educational campaigns can help increase consumer confidence in electric vehicles.



## Conclusion

This project successfully analyzed electric vehicle adoption trends using Power BI. The dashboard provides valuable insights into market growth, manufacturer performance, vehicle distribution, and clean energy compliance.

The analysis revealed that:
- Tesla currently dominates the EV market
- Battery Electric Vehicles lead adoption trends
- EV registrations have grown rapidly in recent years
- Geographic adoption patterns are influenced by infrastructure and policy support

The dashboard can support decision-making, market research, and clean energy planning.










