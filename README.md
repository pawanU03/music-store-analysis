# 🎵 Music Store Data Analysis

## 📊 Project Overview

This project analyzes a digital music store database to extract business insights using SQL. The analysis covers customer behavior, sales performance, artist popularity, and geographic trends through a series of progressively complex SQL queries.

## 🗃️ Database Schema

The analysis uses a relational database with 11 interconnected tables:

![Music Store Database Schema](music_schema.png)

**Key Tables:**
- **Customer**: Customer information and demographics
- **Invoice & Invoice_Line**: Sales transactions and line items
- **Track, Album, Artist**: Music catalog structure
- **Genre, MediaType**: Content categorization
- **Employee**: Staff hierarchy and information

## � Analysis Questions

The project addresses 10 key business questions organized by complexity:

### Basic Analysis (Questions 1-4)
1. **Senior Employee Identification**: Find the most senior employee by hire date
2. **Geographic Revenue**: Identify countries with the highest number of invoices  
3. **Top Transactions**: Find the highest value individual transactions
4. **Best Customer City**: Determine which city generates the most revenue

### Intermediate Analysis (Questions 5-7)
5. **Rock Music Customers**: Identify all customers who listen to Rock music
6. **Top Rock Artists**: Find the top 10 artists with most rock tracks
7. **Above Average Tracks**: Find tracks longer than the average song length

### Advanced Analysis (Questions 8-10)
8. **Best-Selling Artist Analysis**: Find top artist and customer spending patterns
9. **Popular Genres by Country**: Identify the most popular genre in each country
10. **Top Customers by Country**: Find the highest spending customer in each country

## �️ Technical Skills Demonstrated

- **Complex Joins**: Multi-table relationships and data integration
- **Subqueries**: Nested queries for filtering and calculations
- **Common Table Expressions (CTEs)**: Structured complex queries
- **Window Functions**: Ranking and partitioning data
- **Aggregate Functions**: Statistical analysis and summaries

## 📁 Files

- `music_store_analysis.sql` - Complete SQL analysis with all questions and solutions
- `music_schema.png` - Database schema diagram
- `Music_Store_database.sql` - Database setup and sample data

## 🚀 Key Insights

The analysis reveals important patterns in:
- Customer preferences and geographic distribution
- Artist and genre popularity trends
- Revenue optimization opportunities
- Market segmentation possibilities

## � How to Use

1. Set up the database using `Music_Store_database.sql`
2. Run queries from `music_store_analysis.sql` in sequence
3. Each query is clearly labeled with its business purpose
4. Results provide actionable business insights

---

**Technologies**: SQL, Database Analysis, Business Intelligence

**Skills**: Data Analysis, Query Optimization, Business Problem Solving
