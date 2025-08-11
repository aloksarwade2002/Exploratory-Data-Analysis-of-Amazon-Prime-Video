# Amazon Prime Video - Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs Exploratory Data Analysis (EDA) on the Amazon Prime Video dataset to uncover insights about the content available on the platform.  
The analysis includes data cleaning, visualization, and pattern identification to better understand the distribution of movies and TV shows, ratings, genres, release trends, and more.

## 🎯 Objectives
- Understand the dataset structure and key features.  
- Clean and preprocess the data for analysis.  
- Explore trends in content type, genres, ratings, and release years.  
- Identify patterns in content distribution across countries.  
- Visualize insights using Python data visualization libraries.

## 📂 Dataset
**Source:** Amazon Prime Video dataset  
**Format:** CSV file (rows = titles, columns = attributes such as title, type, director, cast, country, release year, rating, duration, genre, description)

### Key Columns:
- `title` – Name of the content  
- `type` – Movie or TV Show  
- `director` – Director of the title  
- `cast` – Main actors  
- `country` – Country of origin  
- `release_year` – Year of release  
- `rating` – Content rating (e.g., PG, R)  
- `duration` – Duration (for movies) or seasons (for TV shows)  
- `listed_in` – Genre/category  
- `description` – Brief summary  

## 🛠 Tools & Libraries Used
- Python – Data analysis and visualization  
- Pandas – Data manipulation  
- NumPy – Numerical operations  
- Matplotlib – Data visualization  
- Seaborn – Statistical data visualization  
- Plotly – Interactive visualizations  

## 📊 Key Insights
- Distribution of Movies vs TV Shows on Amazon Prime  
- Most common genres/categories in the dataset  
- Trend of content release over the years  
- Top countries contributing to Amazon Prime’s library  
- Popular ratings and their frequency  
- Directors and actors with the most titles  
- Duration trends for movies and TV shows  

## 📌 Steps Performed

### Data Loading & Inspection
- Loaded CSV file into Pandas DataFrame  
- Checked for missing values and duplicates  

### Data Cleaning
- Filled or removed missing values  
- Standardized categorical columns  
- Converted date columns to datetime format  

### Exploratory Analysis
- Analyzed data distributions  
- Generated count plots, bar charts, and histograms  
- Created interactive charts with Plotly  

### Visualization
- Movies vs TV Shows distribution  
- Content production trend over years  
- Country-wise content contribution  
- Ratings and genre distribution  

---

Feel free to explore the notebooks and visualizations to gain deeper insights into Amazon Prime Video’s content library!

