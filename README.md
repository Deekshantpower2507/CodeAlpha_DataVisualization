# CodeAlpha_DataVisualization

Data visualization project completed as part of the **CodeAlpha Data Analytics Internship** (Task 3).

## Overview
This project analyzes and visualizes a dataset of 1,000 books across 50 categories, scraped from [Books to Scrape](https://books.toscrape.com) in the companion project `CodeAlpha_WebScraping`. The goal is to turn raw data into clear visuals and draw insights about pricing, ratings and category distribution.

## Dataset
| Column | Description |
|---|---|
| title | Book title |
| price | Price in GBP |
| rating | Star rating (1 to 5) |
| availability | Stock status |
| category | Book category |
| product_url | Link to the book's page |

## Visualizations
1. Top 15 categories by number of books
2. Distribution of ratings
3. Price distribution (histogram and boxplot)
4. Average price by category (categories with 10+ books)
5. Price distribution by rating
6. Average rating in the 10 largest categories

## Key Findings
- The five largest categories hold about 47% of all books; "Default" and "Add a comment" are generic site labels, not genres.
- Ratings are spread almost evenly (179 to 226 books per star level), with 1-star the most common.
- Prices range from £10.00 to £59.99 (median £35.98).
- Price and rating are essentially uncorrelated (correlation = 0.028).
- Average price by category varies only between £31.41 and £39.79 once categories with fewer than 10 books are excluded. Small categories produced misleading extremes, so they were filtered out.

## Limitations
The data comes from a practice website, so findings describe this dataset only and should not be generalized to real book markets.

## Tech Stack
Python, Pandas, Matplotlib, Seaborn, Google Colab

## Files
- `CodeAlpha_DataVisualization.ipynb`: analysis and visualization notebook
- `books.csv`: dataset

## Author
<Deekshant Sharma> | B.Tech CSE, MITS Gwalior
[LinkedIn](https://www.linkedin.com/in/deekshant-sharma-2b5b633a4?utm_source=share_via&utm_content=profile&utm_medium=member_android)
