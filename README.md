Sales Data Analysis | Python, SQL \& Power BI



An end-to-end Data Analyst portfolio project demonstrating data cleaning, exploratory data analysis, SQL querying, and interactive dashboard development.



Project Duration: November–December 2026  

Tools: Python | Pandas | NumPy | SQLite | SQL | Power BI | Google Colab



\---



Project Overview



This project focuses on analyzing sales transaction data to identify useful patterns and insights related to revenue, products, cities, customers, categories, and payment methods.



The project follows a data analysis workflow, starting from data inspection and cleaning, followed by SQL analysis and interactive data visualization using Power BI.



Note: The dataset used in this project is synthetic and created for educational and portfolio purposes.



Project Objectives



\- Analyze overall sales performance.

\- Calculate total revenue and Average Order Value (AOV).

\- Identify top-performing products and categories.

\- Compare revenue across different cities.

\- Analyze customer purchasing activity.

\- Examine payment method distribution.

\- Build an interactive Power BI dashboard.



Dataset Information



The original dataset contains:



\- \*\*30\*\* sales transactions

\- \*\*10\*\* original columns

\- \*\*4\*\* cities: Mumbai, Pune, Nashik, Thane

\- \*\*3\*\* product categories: Electronics, Clothing, Home

\- \*\*9\*\* unique products



Dataset Columns



| Column | Description |

|---|---|

| order\_id | Unique order identifier |

| order\_date | Date of transaction |

| customer\_name | Customer name |

| city | Customer city |

| category | Product category |

| product | Product name |

| quantity | Units purchased |

| unit\_price | Price per unit |

| discount | Discount applied |

| payment\_method | Payment method used |



Additional calculated columns included revenue and discount\_status.



Tools \& Technologies



| Tool | Purpose |

|---|---|

| Python | Data analysis |

| Pandas | Data manipulation and cleaning |

| NumPy | Numerical operations |

| Matplotlib \& Seaborn | Data visualization |

| Google Colab | Python development environment |

| SQLite | Database management |

| SQL | Data querying and aggregation |

| Power BI | Interactive dashboard development |



Python Analysis



Performed data inspection and preprocessing using Python.



Key activities:

\- Inspected dataset structure and data types.

\- Checked missing values and duplicate records.

\- Converted order\_date into datetime format.

\- Calculated revenue using quantity, unit price and discount.

\- Performed product-wise, city-wise and category-wise analysis.

\- Analyzed customer purchases and payment methods.

\- Created charts to explore sales patterns.



Revenue Formula:



Revenue = Quantity × Unit Price × (1 − Discount)



SQL Analysis



Used SQLite to store the sales dataset and perform SQL queries.



SQL concepts practiced:

\- SELECT and LIMIT

\- WHERE

\- ORDER BY

\- DISTINCT

\- GROUP BY

\- Aggregate functions such as SUM, COUNT and AVG



The analysis included filtering orders, identifying unique products and cities, sorting sales records, and calculating city-wise and product-wise revenue.



Power BI Dashboard



Developed an interactive Sales Data Analysis dashboard featuring:



\### KPI Cards

\- Total Revenue

\- Average Order Value

\- Unique Customers

\- Total Orders

\- Total Quantity Sold



\### Visualizations

\- Revenue by Category

\- Revenue by City

\- Monthly Revenue Trend

\- Revenue by Product

\- Revenue by Payment Method

\- Units Sold by Product



\### Interactive Filters

\- City

\- Category

\- Payment Method

\- Order Date



The dashboard allows users to filter sales information and explore different aspects of the dataset.



Key Results \& Insights



| Metric | Result |

|---|---:|

| Total Revenue | ₹43,652.50 |

| Total Orders | 30 |

| Total Quantity Sold | 57 |

| Average Order Value | ₹1,455.08 |

| Average Discount | 5% |

| Unique Customers | 30 |

| Unique Products | 9 |



\### Key Findings



\- Electronics generated the highest category revenue of ₹17,925.

\- Nashik recorded the highest city revenue of ₹13,735.

\- Headphones generated the highest product revenue of ₹8,175.

\- Water Bottle had the highest quantity sold, with 11 units.

\- The dataset covers transactions from 3 January to 1 February 2026.



\*\*Data limitation:\*\* February contains only one day of transactions, so the monthly figures should not be interpreted as a full month-on-month performance comparison.



Project Structure



```text

Sales-Data-Analysis/

│

├── Sales\_Data\_Analysis.ipynb

├── cleaned\_sales\_data.csv

├── monthly\_revenue.csv

├── Sales\_Data\_Analysis\_Dashboard.pbix

├── Dashboard.png

├── ICON.jpg

├── README.md

│

└── SQL Results/

&#x20;   ├── category\_wise\_revenue.csv

&#x20;   ├── city\_wise\_revenue.csv

&#x20;   ├── product\_wise\_revenue.csv

&#x20;   └── sales\_analysis.db

```



Learning Outcomes



Through this project, I gained practical experience in:



\- Data cleaning and preprocessing.

\- Exploratory Data Analysis (EDA).

\- Python-based data manipulation.

\- SQL querying and aggregation.

\- KPI calculation.

\- Dashboard development.

\- Data visualization and interpretation.

\- Communicating analytical findings.



Project Information



Project Type: Data Analytics Portfolio Project  

Domain: Sales Data Analysis  

Technologies: Python, SQL, Power BI



Dataset: Synthetic educational dataset.

