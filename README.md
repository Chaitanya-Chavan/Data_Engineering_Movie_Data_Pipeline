#  Movie ETL Pipeline (Python + MySQL)

## Overview
This project is a simple **ETL (Extract, Transform, Load)** pipeline built using **Python** and **MySQL**.  
It extracts data from local CSV files (`movies.csv` and `ratings.csv`), enriches the movie details using the **OMDb API**, and loads the cleaned and structured data into a MySQL database.  

It was developed as part of the **TSWORKS**.

---

##  Setup Instructions

 1️. Clone or Open the Project
Make sure you have this folder structure:
movie-pipeline/
├── etl.py
├── schema.sql
├── queries.sql
├── requirements.txt
└── README.md


 2️. Install Required Libraries
Run this command in your terminal (inside your project folder):
```bash
pip install -r requirements.txt

3️. Create the Database and Tables
Open MySQL and run:mysql -u root -p < schema.sql

4️. Run the ETL Script
python etl.py

Expected output:
✅ Connected to database: movie_data
🎬 Loaded 10 movies and 100836 ratings.
⚠️ Some movies not found in OMDb. Saved to 'missing_movies.csv'.
✅ Data loaded successfully into MySQL.

5️. Run the SQL Queries
mysql -u root -p movie_data < queries.sql
=======================================================================================================================

Database Design:
----------------
 Database: movie_data

 -|-|-Tables-|-|-

 movies → Stores movie details (id, title, year, director, etc.)

 ratings → Stores user ratings for each movie

 movie_genres → Stores genres for each movie

"Each table is linked using movieId."
=============================================================================================================================

Design Choices & Assumptions
----------------------------

->Used OMDb API to enrich movies with metadata like director and plot.

->Added fallback values (e.g., “Unknown”) for missing API results.

->Foreign key checks are temporarily disabled during data reload for smooth testing.

->Genres are split and stored in a separate table for flexibility.
=================================================================================================================================

Challenges Faced:
------------------
Problem                     	Solution
--------                        ----------
Some movies not found in OMDb ->Logged them in missing_movies.csv and added fallback data
API or network errors->	Used try-except for safe handling
Data type mismatches->	Explicitly converted IDs and years to integers
Foreign key errors->	Disabled FK checks during table truncation
==================================================================================================================================

Future Improvements
--------------------
->Add caching for OMDb API calls

->Use logging module instead of print statements

->Add retry logic for failed API calls

->Create a Streamlit dashboard for visualization
============================================================================================================================