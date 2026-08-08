# Book Data Web Scraping & Dataset Creation

A Python-based web scraping project that collects and structures book information from [Books to Scrape](https://books.toscrape.com/). The project uses a two-phase scraping approach to build a consolidated dataset of **1,000 books with 10 attributes**.

## Project Overview

The objective of this project was to collect book-related information from an e-commerce-style website and transform the scraped information into a structured dataset suitable for further data analysis and visualization.

The scraping process was divided into two phases.

### Phase 1 — Basic Book Information

The first phase focused on collecting basic information from the book listing pages:

* Book Title
* Book Link
* Book Image Link
* Stock Availability
* Rating
* Price

The scraped data was stored as a CSV file.

### Phase 2 — Detailed Book Information

The second phase accessed individual book pages to collect additional product-level information such as:

* Category
* UPC
* Price Excluding Tax
* Price Including Tax
* Tax
* Quantity
* Number of Reviews

The detailed information was stored separately as a CSV file.

### Final Dataset

The data collected during both phases was consolidated into a final dataset containing:

* **1,000 book records**
* **10 attributes**

The final dataset provides structured information covering book identification, pricing, ratings, stock, reviews, and other relevant book details.

## Technologies & Libraries

* **Python**
* **Requests** — Sending HTTP requests to retrieve web pages
* **Beautiful Soup** — Parsing HTML and extracting information
* **Pandas** — Data manipulation and CSV handling
* **NumPy** — Data processing and supporting operations
* **TQDM** — Monitoring scraping progress

## Workflow

```text
Books to Scrape
       │
       ▼
   HTTP Requests
       │
       ▼
   HTML Pages
       │
       ▼
  Beautiful Soup
       │
       ├───────────────┐
       ▼               ▼
   Phase 1          Phase 2
 Basic Details    Detailed Details
       │               │
       ▼               ▼
  CSV File 1        CSV File 2
       │               │
       └───────┬───────┘
               ▼
       Data Consolidation
               │
               ▼
        Final Dataset
        (1,000 Books)
        (10 Attributes)
```

## Final Dataset Attributes

The consolidated dataset contains **10 attributes** covering key book information such as:

| Attribute         | Description         |
| ----------------- | ------------------- |
| `book_title`      | Title of the book   |
| `upc`             | Unique product code |
| `category`        | Book category       |
| `price`           | Book price          |
| `rating`          | Book rating         |
| `reviews`         | Number of reviews   |
| `quantity`        | Available quantity  |
| `stock`           | Stock availability  |
| `book_link`       | Product page URL    |
| `book_image_link` | Book image URL      |


## Future Scope

The final dataset can be used for:

* Exploratory Data Analysis (EDA)
* Price and rating analysis
* Category-wise analysis
* Data visualization using Power BI, Tableau, or Python
* Analyzing relationships between book prices, ratings, reviews, and availability

## Source

Data collected from **Books to Scrape**, a website designed for practicing web scraping.

**Website:** https://books.toscrape.com/
