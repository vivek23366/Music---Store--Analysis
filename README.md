# 🎵 Music Store Analysis — SQL Project

## 📌 Project Overview

**Music Store Analysis** is a SQL-based data analysis project that explores customer purchases, music genres, artists, tracks, invoices, and sales performance for an online music store.

The objective of this project is to use SQL to answer important business questions and extract actionable insights from the store's transactional data.

The analysis focuses on understanding **customer behavior, sales trends, popular music, and geographic performance** to help the business make data-driven decisions.

---

## 🛠️ Tech Stack

* **PostgreSQL**
* **pgAdmin 4**
* **SQL**

### SQL Concepts Used

* SELECT statements
* Filtering with `WHERE`
* Sorting with `ORDER BY`
* Aggregations
* `GROUP BY`
* `HAVING`
* Multiple table `JOIN`s
* Subqueries
* Common Table Expressions (CTEs)
* Aggregate functions
* Window functions
* Date and time analysis

---

## 📂 Project Structure

```text
Music---Store--Analysis/
│
├── analysis.sql
├── music_store_db_query.txt
├── dataset/
└── README.md
```

---

## ⚙️ How to Run the Project

### 1. Install PostgreSQL

Install PostgreSQL and pgAdmin 4 on your system.

### 2. Create the Database

Create a new PostgreSQL database for the music store dataset.

### 3. Create the Tables

Create the required tables using the database schema.

### 4. Import the Dataset

Import the CSV files into the corresponding PostgreSQL tables.

### 5. Run the SQL Analysis

Open `analysis.sql` in pgAdmin 4 and execute the queries to reproduce the analysis and results.

---

## 🗂️ Database Schema

The project contains tables representing different aspects of the music store, including:

* Customers
* Invoices
* Invoice Lines
* Tracks
* Albums
* Artists
* Genres
* Media Types
* Employees
* Playlists

These tables are connected through primary and foreign-key relationships and are analyzed using SQL joins and aggregations.

---

## 🔎 Business Questions Answered

The analysis answers questions such as:

* What are the most popular music genres?
* Which artists generate the most sales?
* Which songs are purchased most frequently?
* What are the average prices of different types of music?
* Which countries generate the most purchases?
* Which customers contribute the most revenue?
* What are the top-performing artists and tracks?
* How does customer purchasing behavior vary across countries?

---

## 📊 Key Findings

Some of the major findings from the analysis include:

* 🎸 **Rock** is the most popular music genre.
* 🎤 **Queen** is among the highest-performing artists in the dataset.
* 🎵 **War Pigs** is one of the most purchased tracks.
* 💰 The average album price is approximately **$1**.
* 🇺🇸 The **United States** generates the highest number of music purchases.

These insights can help identify popular content, high-value markets, and customer purchasing patterns.

---

## 💡 Business Insights

The analysis demonstrates how SQL can be used to transform raw transactional data into useful business insights.

The results can help a music store:

* Identify high-demand genres and artists.
* Understand customer purchasing behavior.
* Focus marketing efforts on high-performing markets.
* Identify valuable customers.
* Optimize music recommendations.
* Make better data-driven business decisions.

---

## 📈 What I Learned

Through this project, I strengthened my understanding of:

* Relational database structures.
* Writing complex SQL queries.
* Joining multiple tables.
* Aggregating and summarizing large datasets.
* Using SQL for business analysis.
* Translating business questions into analytical queries.
* Extracting actionable insights from transactional data.

---

## 🙏 Credits

This project was developed as a SQL learning and portfolio project. The analysis was inspired by publicly available Music Store SQL tutorials and datasets.

The SQL queries and analysis were used as an opportunity to practice PostgreSQL and develop practical data-analysis skills.

---

## 📄 License

This project is intended for educational and SQL practice purposes.

---

## ⭐ Project

If you found this project useful, consider giving the repository a ⭐ on GitHub.
