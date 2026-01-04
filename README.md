# 🛒 Amazon Product Data Scraper

A Python-based web scraping application that extracts structured product data from Amazon search result pages and presents it through an interactive Streamlit interface. The tool allows users to scrape multiple product listings, preview results in real time, and download the data as a CSV file.

---

## 🚀 Features

* Scrapes **multiple Amazon search pages** dynamically
* Extracts key product attributes:

  * Product Name
  * Price
  * Rating
  * Availability status
* **Streamlit-based UI** for user interaction
* CSV export functionality for downstream analysis
* Implements **rate limiting and product caps** for ethical scraping

---

## 🧠 Tech Stack

* **Python**
* **Requests** – HTTP requests
* **BeautifulSoup (bs4)** – HTML parsing
* **Streamlit** – Frontend UI
* **CSV / Pandas-ready output**

---

## 📂 Project Structure

```
├── scrapped data/
│   └── amazon_products.csv    # Output file (generated)
├── assests/
│   └── input.png
│   └── results.png
│   └── download.png
├── amazon_scraper.py          # Core scraping logic
├── app.py                     # Streamlit frontend
├── README.md
```

---

## ⚙️ Installation

Install dependencies:

```bash
pip install requests beautifulsoup4 lxml pandas streamlit
```

---

## ▶️ How to Run the App

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal (usually `http://localhost:8501`).

---

## 🧪 Usage Instructions

1. Paste a valid **Amazon search results URL**
   Example:

   ```
   https://www.amazon.in/s?k=mobile+phones
   ```
2. Select number of pages to scrape (1–2)
3. Click **Scrape Products**
4. View extracted products directly in the UI
5. Download results as a CSV file

---

## ⚠️ Ethical Scraping Notes

* Product scraping is **intentionally limited** (first 10 products)
* Includes **request delays** to avoid server overload
* For educational and portfolio purposes only
* Always comply with Amazon’s `robots.txt` and Terms of Service when extending this project

---

## 📸 Streamlit Application Preview

### 🔹 Search URL Input & Page Selection
![Input Section](assests/input.png)

### 🔹 Scraped Product Results
![Results](assests/results.png)

### 🔹 CSV Download Option
![Download](assests/download.png)

---
## 📊 Sample Output Columns

| Product Name | Price | Rating | Availability |
| ------------ | ----- | ------ | ------------ |

---

## 🔧 Future Improvements

* CAPTCHA & proxy handling
* Async scraping for performance
* Product image and review count extraction
* Database integration (PostgreSQL / SQLite)
* Deployment on Streamlit Cloud

---

# 🤝 Contact

For questions, collaborations, or suggestions:

**Rishwanth Patthipati**
🔗 LinkedIn: [https://www.linkedin.com/in/rishwanth-patthipati/](https://www.linkedin.com/in/rishwanth-patthipati/)