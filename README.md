# Zomato Restaurant Data Analysis

**Exploratory Data Analysis (EDA) | Python | Pandas | NumPy | Matplotlib | Seaborn**

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset to identify patterns and insights related to restaurant ratings, customer engagement, online ordering, table booking, restaurant categories, and pricing.

The analysis involves data cleaning, preprocessing, statistical exploration, and data visualization to answer nine business-oriented questions and derive meaningful insights from restaurant data.

## Project Objectives

- Analyze restaurant ratings and customer voting patterns.
- Examine the relationship between customer ratings and restaurant popularity.
- Investigate online ordering and table booking availability.
- Identify the distribution of different restaurant categories.
- Compare restaurant categories based on ratings, votes, and average cost.
- Derive business insights from customer engagement and restaurant characteristics.

## Dataset Description

The dataset consists of **148 restaurant records and 7 attributes**.

| Attribute | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online Order | Availability of online ordering |
| Book Table | Availability of table reservations |
| Rating | Customer rating out of 5 |
| Votes | Total number of customer votes |
| Approx Cost | Approximate cost for two people |
| Type | Restaurant category |

Restaurant categories include Dining, Cafes, Buffet, and Other.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Primary programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

## Data Cleaning and Preprocessing

The following preprocessing operations were performed:

- Extracted numerical values from rating strings (e.g., `4.1/5`).
- Converted rating values into appropriate numerical data types.
- Standardized column names using lowercase formatting.
- Simplified column names for easier analysis.
- Checked for missing values across all attributes.
- Identified and checked duplicate records.
- Examined unique restaurant names and dataset consistency.

**Data Quality Summary:**
- Total records: 148
- Total attributes: 7
- Missing values: None
- Duplicate rows: None
- Distinct restaurant names: 145

## Exploratory Data Analysis

The analysis addresses the following nine business questions:

1. What proportion of restaurants offer table booking?
2. Which restaurants receive the highest number of customer votes?
3. Is there a relationship between restaurant ratings and customer votes?
4. Which restaurant category is most prevalent?
5. How are restaurant ratings distributed?
6. Do restaurants offering online ordering have higher customer ratings?
7. How do restaurant categories compare in terms of customer engagement?
8. How do average ratings vary across restaurant categories?
9. How does average cost for two differ across restaurant categories?

### Visualization Techniques

The following visualizations were used to explore and interpret the dataset:

| Visualization | Analytical Purpose |
|---|---|
| Pie Chart | Table booking availability |
| Bar Chart | Restaurants with the highest votes |
| Scatter Plot | Relationship between ratings and votes |
| Count Plot | Distribution of restaurant categories |
| Histogram | Distribution of restaurant ratings |
| Box Plot | Rating comparison by online ordering availability |

## Key Findings and Insights

**Restaurant Booking Availability**
- Only 5.4% of restaurants (8 out of 148) offer table booking.
- The remaining 94.6% do not provide this facility.

**Customer Engagement and Popularity**
- Empire Restaurant leads with approximately 4,900 votes.
- Meghana Foods follows with approximately 4,400 votes.
- Customer engagement is concentrated among a relatively small number of restaurants.

**Ratings vs. Customer Votes**
- Higher ratings do not necessarily translate into higher customer engagement.
- Restaurants receiving more than approximately 2,000 votes have ratings of 4.4 or above.
- Customer satisfaction and restaurant popularity represent different dimensions of performance.

**Restaurant Category Distribution**
- Dining represents approximately 74% of the dataset, with 110 restaurants.
- Cafes account for 23 restaurants.
- Other categories account for 8 restaurants.
- Buffet restaurants account for 7 restaurants.

**Rating Distribution**
- Restaurant ratings range approximately from 2.6 to 4.6.
- Most restaurants have ratings between 3.5 and 3.9.
- Only a relatively small number of restaurants achieve ratings above 4.25.

**Online Ordering and Customer Ratings**
- Restaurants accepting online orders have a median rating of approximately 3.9.
- Restaurants without online ordering have a median rating of approximately 3.4.
- The observed difference indicates an association, not a causal relationship.

## Restaurant Category Comparison

The following table summarizes restaurant performance across different categories.

| Category | Restaurants | Total Votes | Average Rating | Average Cost (₹) |
|---|---:|---:|---:|---:|
| Dining | 110 | 20,363 | 3.57 | 357 |
| Other | 8 | 9,367 | 3.91 | 669 |
| Cafes | 23 | 6,434 | 3.77 | 546 |
| Buffet | 7 | 3,028 | 3.84 | 671 |

**Observations:**

- Dining restaurants account for the largest share of restaurants and customer votes.
- Dining has the lowest average rating and average cost among the four categories.
- Buffet and Other categories have comparatively higher average ratings and costs.
- The small sample sizes of Buffet and Other categories should be considered when interpreting their averages.

## Business Insights

The analysis highlights several important observations:

1. Table booking is relatively uncommon, potentially creating an opportunity for restaurants to differentiate their services.
2. Online ordering is associated with higher median customer ratings.
3. Restaurant popularity is concentrated among a small number of highly voted establishments.
4. Dining restaurants dominate the dataset in terms of representation and customer engagement.
5. Higher average restaurant costs do not necessarily correspond to lower customer satisfaction.

## Future Scope

Potential extensions of this project include:

- Developing a restaurant popularity score using ratings, votes, and pricing.
- Investigating rating differences while controlling for restaurant category and average cost.
- Developing a machine learning model to predict restaurant ratings.
- Exploring additional relationships between restaurant characteristics and customer engagement.

## Project Structure

```text
zomato-restaurant-analysis/
│
├── dataset/
│   └── zomato_data.csv
│
├── notebooks/
│   └── zomato_eda.ipynb
│
├── visuals/
│
├── Zomato_EDA_Report.pdf
└── README.md
```

## Installation and Usage

**Clone the repository**

```bash
git clone https://github.com/abhiblock-96/zomato-restaurant-analysis.git
```

**Navigate to the project directory**

```bash
cd zomato-restaurant-analysis
```

**Install the required dependencies**

```bash
pip install -r requirements.txt
```

**Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the analysis notebook to explore the data preprocessing, visualizations, and findings.

## 13. Project Report

The complete analysis, visualizations, statistical findings, and business insights are documented in:

`Zomato_EDA_Report.pdf`
