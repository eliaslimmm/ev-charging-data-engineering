# ⚡ EV Charging Points Data Engineering Project

## 📌 Project Overview

A collaborative data engineering project completed as part of the Junior Data Engineer bootcamp. The project explores Singapore's EV charging infrastructure using data from the Land Transport Authority (LTA).

The project covers the extraction, transformation, cleaning and validation of raw data, followed by loading into a PostgreSQL database for analysis and visualisation.

## 🎯 Problem Statement

With the growing adoption of electric vehicles in Singapore, understanding the distribution and characteristics of EV charging infrastructure becomes increasingly important.

This project aims to transform raw EV charging point data into a structured relational database, enabling analysis of charging point distribution across operators, geographical regions and power ratings.

## 📂 Data Sources

**1. LTA DataMall**

EV charging point data obtained from the Land Transport Authority's DataMall API.

**2. Singapore Postal Code Mapping**

A supplementary dataset used to map postal codes to geographical regions.

Reference: [Map Singapore Postal Codes to Regions](https://github.com/mhiyer/map_singapore_postal_codes_to_regions)

## ⚙️ Data Pipeline & Methodology

The project follows a six-stage workflow:

1. **Extract Data** – Retrieve raw EV charging point data from the source.
2. **Flatten & Transform** – Process nested JSON structures into a tabular format.
3. **Clean & Validate** – Clean and validate the transformed data.
4. **Design & Load** – Design the relational database schema and load processed data into PostgreSQL.
5. **Analyse Data** – Perform SQL queries to explore the dataset.
6. **Visualise Findings** – Present analysis results through visualisations.

![EV Charging Points Data Pipeline](images/data-pipeline.png)

## 🗄️ Database Design

PostgreSQL was used to store and manage the processed EV charging point data.

The database follows a star-schema approach, with a central fact table connected to five dimension tables:

- `fact_ev_charging_points`
- `dim_charger`
- `dim_evcp_status`
- `dim_location`
- `dim_region`
- `dim_plug_operator`

This structure separates charging point records from their descriptive attributes, supporting organised data storage and SQL querying.

![EV Charging Points Database Schema](images/database-schema.png)

## 👨‍💻 My Contributions

- Extracted and processed EV charging point data using Python.
- Cleaned and transformed raw JSON data using Pandas.
- Contributed to the design and setup of fact and dimension tables.
- Populated database tables using PostgreSQL.
- Collaborated with team members using Git and GitHub for version control.

## 📊 Analysis & Key Findings

### 1. Number of EV Charging Points by Operator

![Number of EV Charging Points by Operator](images/analysis-operators.png)

**Key Finding:**

SP Mobility and Charge+ operate the largest number of charging points, followed by ComfortDelGro Engie and Shell Singapore. The data shows that a relatively small number of operators account for a significant proportion of the charging network.

**Business Relevance:**
- Provides an overview of the competitive landscape among EV charging operators.
- Allows existing operators to benchmark their network presence against other providers.
- Offers new market entrants an initial understanding of the existing charging infrastructure landscape.
- Provides property developers with a reference when exploring potential partnerships with charging operators.

**Further Considerations:**

Charging point counts alone do not indicate market share, profitability or utilisation. Additional data on charging sessions, revenue and operating costs would be needed to assess actual market performance.

### 2. Distribution of EV Charging Points by Region

![Distribution of EV Charging Points by Region](images/analysis-regions.png)

**Key Finding:**

The Central and West regions account for approximately 55% of all charging points combined, while the North has the smallest share at 12.18%.

**Business Relevance:**
- Provides an overview of how EV charging infrastructure is distributed geographically across Singapore.
- Helps charging operators and property developers understand the existing concentration of charging facilities.
- Offers an initial reference for evaluating potential locations for future infrastructure expansion.

**Further Considerations:**

A lower number of charging points does not necessarily indicate insufficient infrastructure. Additional data on EV ownership, population density, traffic patterns and charging utilisation would be needed to identify potential gaps between infrastructure availability and demand.

### 3. Distribution of EV Charging Points by Power Rating

![Distribution of EV Charging Points by Power Rating](images/analysis-power-rating.png)

**Key Finding:**

The majority of charging points have lower rated power outputs, particularly:

- 7.4 kW – approximately 4,700 charging points
- 7.0 kW – approximately 2,800 charging points
- 22.0 kW – approximately 1,500 charging points

Higher-powered chargers (50 kW and above) are considerably less common in the dataset.

**Business Relevance:**
- Provides an overview of the rated power distribution across Singapore's EV charging network.
- Allows charging operators and potential market entrants to benchmark their infrastructure offerings against the existing network.
- Helps fleet operators and EV charging businesses understand the availability of different charger power ratings.
- Provides property developers with an initial reference when considering charging infrastructure specifications for their developments.

**Further Considerations:**

Power rating counts alone do not indicate whether the existing charging infrastructure meets user demand. Additional data on charging locations, vehicle dwell times, charging session durations and utilisation rates would be needed to assess whether the current mix of charger power ratings meets actual requirements.

**Note:** Findings are based on the dataset analysed and should not be interpreted as current market statistics.

## 🛠️ Technologies Used

- Python
- Pandas
- PostgreSQL
- SQL
- Jupyter Notebook
- Git & GitHub

## 👥 Team Repository

This was a collaborative team project completed as part of the Junior Data Engineer bootcamp. The contributions described above reflect my individual work within the team.
