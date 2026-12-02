# 🌐 Python Web Scraping

A hands-on Python Web Scraping practical demonstrating how to extract information from websites using Requests and BeautifulSoup. The notebook focuses on HTML parsing, data extraction, and storing scraped information in CSV format.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Requests** – Sending HTTP requests
- **BeautifulSoup** – HTML parsing and data extraction
- **Pandas** – Data manipulation and DataFrame creation
- **Jupyter Notebook** – Interactive coding environment

## 📚 Topics Covered

### 1. Sending HTTP Requests
- Importing Requests library
- Fetching website HTML content
- Sending GET requests using `requests.get()`
- Checking HTTP responses using `raise_for_status()`

### 2. HTML Parsing
- Parsing HTML using `BeautifulSoup`
- Extracting website titles
- Finding HTML heading elements (H1, H2, H3)
- Using `find()` and `find_all()`
- Extracting text using `get_text()`

### 3. Data Extraction
- Scraping quotes from Quotes to Scrape
- Extracting quote text
- Extracting author names
- Collecting associated tags
- Storing extracted information in a Python list of dictionaries

### 4. DataFrame & CSV Operations
- Creating DataFrames using Pandas
- Displaying scraped data
- Exporting data using `to_csv()`
- Reading CSV files using `read_csv()`
- Checking DataFrame shape and size

## 📁 Repository Structure

```text
python-web-scraping-practicals/
│
├── webscraping.ipynb
├── quotes.csv
└── README.md
```

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/python-web-scraping-practicals.git
   ```

2. Install the required libraries:

   ```bash
   pip install requests beautifulsoup4 pandas jupyter
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `webscraping.ipynb` and run the cells.

## 🎯 Objective

To understand the fundamentals of web scraping, learn how to extract structured information from HTML pages, and store the collected data for further analysis using Python.

---

⭐ If you find this repository useful, feel free to star it!
