# Abdalla Saad

**Junior Data Analyst · Python Backend Developer**  
Cairo, Egypt · [LinkedIn](https://www.linkedin.com/in/abdallasaad/) · [Email](mailto:abdallasaad164@gmail.com)

I build REST APIs and analyze the records behind business decisions. My telecom support experience led me to two questions I explore in my projects. How do we record what happened to a customer, and how do we know whether service improved?

[Data analysis](#data-analysis) · [Backend development](#backend-development)

## Data analysis

I use SQL Server to prepare data, pandas to cross-check results and Power BI to explore patterns. Each project includes a visual walkthrough you can read without installing Power BI.

| Case study | Finding | Report |
| --- | --- | --- |
| [Banking & credit risk](https://github.com/abdallasaad35/banking-credit-risk-analytics) | Among 30,000 cardholders, the group at least two months overdue accounted for **32.81%** of defaults despite a **69.55%** default rate. | [3 pages](https://github.com/abdallasaad35/banking-credit-risk-analytics#power-bi-gallery) |
| [E-commerce retention](https://github.com/abdallasaad35/ecommerce-customer-analytics) | **932 of 3,970** eligible customers bought again the next month. I checked 78 cohort results in pandas. | [4 pages](https://github.com/abdallasaad35/ecommerce-customer-analytics#power-bi-gallery) |
| [Call center performance](https://github.com/abdallasaad35/call-center-performance-analysis) | In **30,000 simulated calls**, two evening hours accounted for **40.47%** of abandoned calls. | [2 pages](https://github.com/abdallasaad35/call-center-performance-analysis#power-bi-gallery) |

## Backend development

I use Python, Django REST Framework and PostgreSQL to model business rules and test how APIs handle changes to shared records.

### [Inventory and Orders API](https://github.com/abdallasaad35/inventory-orders-api)

How should an order preserve its original price when the catalog changes? The API stores price snapshots, checks stock inside a transaction and records inventory movements when orders are placed or cancelled.

[Live API documentation](https://abdallasaad.pythonanywhere.com/api/docs/) · [Automated tests](https://github.com/abdallasaad35/inventory-orders-api/actions/workflows/ci.yml)

### [Support Desk API](https://github.com/abdallasaad35/support-desk-api)

Who can assign a ticket or read an internal note? This versioned API uses token authentication, staff permissions and a ticket history to track changes from the first customer request through resolution.

[Source and setup](https://github.com/abdallasaad35/support-desk-api#readme) · [Automated tests](https://github.com/abdallasaad35/support-desk-api/actions/workflows/ci.yml)
