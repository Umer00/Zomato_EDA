<div align="center">

# 🍽️ Zomato Restaurants EDA

### Exploring Restaurant Trends, Ratings, Cuisines & Market Opportunities 📊

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge\&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge\&logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Data%20Visualization-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📌 About the Project

This project performs **Exploratory Data Analysis (EDA)** on the Zomato Restaurants dataset using Python.

The goal of this analysis is to explore restaurant data and uncover useful insights about **popular cuisines, restaurant distribution, ratings, prices, market opportunities, and potential cities for opening a new restaurant**.

The project focuses on answering real-world business questions by analyzing factors such as restaurant ratings, votes, average cost, cuisines, and competition across different cities.

---

## 🎯 Questions Explored

This project answers the following questions:

### 1️⃣ Which cuisines are most popular?

Analyzed the most common cuisines by splitting restaurants with multiple cuisines and identifying the top 10.

### 2️⃣ How do ratings vary by country?

Compared the average restaurant ratings across different country codes.

### 3️⃣ Which cities have the most restaurants?

Identified the top cities with the highest number of restaurants.

### 4️⃣ Is there a relationship between price and ratings?

Calculated the correlation between **Price Range** and **Aggregate Rating** and visualized the relationship.

### 5️⃣ What are the top 10 restaurants based on ratings and votes?

Ranked restaurants using both their aggregate ratings and number of votes.

### 6️⃣ Which cuisines provide the best combination of high ratings and low average cost?

Created a value-based analysis using average ratings, average cost, and restaurant count.

### 7️⃣ Which cities have many restaurants but relatively low average ratings?

Identified potential market opportunities by comparing restaurant competition with average ratings.

### 8️⃣ Which city could be the best opportunity for opening a new restaurant?

Analyzed cities based on:

* Number of restaurants
* Average ratings
* Average cost for two
* Average votes
* Market competition

---

## 🔍 Data Inspection & Cleaning

The dataset was inspected before performing the analysis.

### Steps Performed

* Checked dataset structure and data types
* Identified missing values
* Removed the `Switch to order menu` column
* Checked for duplicate records
* Explored country distribution
* Checked unique restaurant names
* Checked unique cuisines
* Checked unique cities

---

## 📊 Analysis & Visualizations

The project includes visualizations and analysis for:

📌 Top 10 Most Popular Cuisines

📌 Average Ratings by Country

📌 Cities with the Most Restaurants

📌 Price Range vs Aggregate Rating

📌 Top Restaurants by Ratings and Votes

📌 Best Value Cuisines Based on Rating and Cost

📌 Potential Market Opportunity Cities

📌 Best Cities for Opening a New Restaurant

---

## 💡 Key Insights

### 🍛 Popular Cuisines

**North Indian cuisine** has the strongest presence in the dataset, followed by **Chinese** and **Fast Food**.

### 🏙️ Restaurant Competition

**New Delhi** has the highest number of restaurants, followed by **Gurgaon** and **Noida**, indicating highly competitive restaurant markets.

### 💰 Price vs Ratings

The analysis found a **moderate positive relationship** between price range and aggregate ratings, suggesting that higher-priced restaurants tend to have somewhat higher ratings.

### 🎯 Cuisine Value Analysis

The project compares cuisines based on both **average ratings and average cost**, helping identify cuisines that may offer a better value combination.

### 📍 Market Opportunities

Cities with a relatively high number of restaurants but lower average ratings were analyzed as potential opportunities where customer expectations may not be fully met.

### 🚀 New Restaurant Opportunities

A city opportunity analysis was performed using restaurant count, ratings, average cost, and votes to identify potentially attractive locations for a new restaurant.

---

## 🛠️ Technologies Used

| Technology          | Purpose                   |
| ------------------- | ------------------------- |
| 🐍 Python           | Programming Language      |
| 🐼 Pandas           | Data Cleaning & Analysis  |
| 🔢 NumPy            | Numerical Operations      |
| 📊 Matplotlib       | Data Visualization        |
| 🌊 Seaborn          | Statistical Visualization |
| 📓 Jupyter Notebook | Project Development       |

---

## 📂 Project Structure

```text
Zomato_Restaurants_EDA/
│
├── EDA_On_Zomato.ipynb
├── zomato.csv
└── README.md
```

---

## 📈 Skills Demonstrated

This project demonstrates practical skills in:

* Data Inspection
* Data Cleaning
* Handling Missing Values
* Duplicate Detection
* GroupBy & Aggregation
* Sorting & Ranking
* Correlation Analysis
* Feature Analysis
* Data Visualization
* Business Insights
* Market Opportunity Analysis

---

## 🔄 Analysis Workflow

```text
Zomato Restaurants Dataset
            │
            ▼
      🔍 Data Inspection
            │
            ▼
       🧹 Data Cleaning
            │
            ▼
      📊 Exploratory Analysis
            │
     ┌──────┼───────┐
     ▼      ▼       ▼
  Cuisines Ratings  Cities
     │      │       │
     └──────┼───────┘
            ▼
     💰 Cost Analysis
            │
            ▼
   🎯 Market Opportunities
            │
            ▼
    💡 Business Insights
```

---

## 🎯 Project Purpose

The purpose of this project is not just to visualize data, but to use restaurant data to answer practical questions such as:

> **What cuisines are popular?**

> **Where is restaurant competition highest?**

> **Do prices have a relationship with ratings?**

> **Which cuisines offer a good combination of ratings and affordability?**

> **Which cities could present better opportunities for a new restaurant?**

---

## 🚀 Conclusion

This EDA project provides useful insights into the restaurant market by analyzing cuisine popularity, city-level competition, ratings, prices, and customer engagement through votes.

The analysis demonstrates how **Exploratory Data Analysis can transform raw restaurant data into meaningful business insights** and support decisions related to pricing, competition, cuisine selection, and potential restaurant locations.

---

<div align="center">

### ⭐ If you found this project interesting, don't forget to Star the repository!

**Made with ❤️ by Umer Farooq**

</div>
