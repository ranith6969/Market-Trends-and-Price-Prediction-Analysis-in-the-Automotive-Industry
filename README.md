**Market Trends & Price Prediction Analysis in the Automotive Industry**

This repository contains an end‑to‑end analysis of automotive market trends and car price prediction using machine learning techniques. The project explores key pricing drivers, market patterns, and predictive modeling approaches using the Ultimate Cars Dataset 2024.

**Project Overview**
Accurate automobile pricing is essential for manufacturers, dealers, and consumers. Traditional pricing models often fail to capture the complexity of modern automotive markets.
This project aims to:

Identify the most influential features affecting car prices

Analyze market trends across brands, fuel types, and performance metrics

Build predictive models to estimate automobile prices

Provide actionable insights for industry stakeholders

“Car pricing analysis is crucial for market understanding in the automotive industry.”
— Extracted from the project presentation

**Dataset**
Source: Kaggle – Ultimate Cars Dataset 2024  
Size: 1200+ entries, 11 features

**Key Features**
Performance: Engine CC, Horsepower, Top Speed, Acceleration

Specifications: Brand, Fuel Type, Seats, Torque

Target Variable: Price

**Data Cleaning & Preprocessing**

The dataset underwent extensive preprocessing to ensure accuracy:

Removed duplicates and rows with major missing values

Converted string-based metrics (e.g., "340 km/h") into numeric values

Standardized units for Engine CC, Horsepower, Torque, and Price

Cleaned categorical fields (e.g., merged “Hybrid” and “Plug‑in Hybrid”)

**Exploratory Data Analysis (EDA)**
Summary Statistics
Average Engine CC: 2725

Average Horsepower: 308

Average Top Speed: 218 km/h

Average Price: $141,792

Market Insights
Fuel Type Distribution:

Petrol: 73%

Electric: 7.5%

Hybrid: 6.5%

Seating Capacity:

5‑seaters dominate at 56%

Key Correlations
Horsepower ↔ Price: 0.53

Horsepower ↔ Engine CC: 0.55

Performance Insights
Electric vehicles have superior acceleration due to instant torque

Petrol vehicles achieve the highest top speeds

**Brand-Level Comparisons**
Bugatti

Highest average price: $5.87M

Class‑leading horsepower

Tesla

Second-highest horsepower

Exceptional torque

Ferrari

Third in horsepower

Premium performance‑oriented pricing

**Luxury vs Mass-Market Segmentation**
Luxury Segment (40%)

Price > $72,200

High horsepower, premium materials, low production volume

Mass-Market Segment (60%)

Price < $72,200

Practical, fuel‑efficient, standardized features

**Predictive Modeling**
Algorithms Used
Linear Regression

Decision Trees

XGBoost

Feature Set
Horsepower

Engine CC

Fuel Type

Brand

Torque

Evaluation Metrics
RMSE

MAE

R²

The project compares multiple models to identify the most accurate price predictor.

**Key Findings**
Fuel type, seating capacity, horsepower, and brand significantly influence pricing.

Electric vehicles excel in acceleration but lag in top speed.

Luxury brands command higher prices due to performance and brand prestige.

**Recommendations**
For Manufacturers
Invest in fuel‑efficient and innovative powertrain technologies

Balance performance with practical features

For Buyers
Consider horsepower, acceleration, and brand reputation

Evaluate long‑term ownership costs across fuel types

Future Work
Integrate real‑time market data

Analyze regional pricing variations

Study depreciation patterns across vehicle categories
