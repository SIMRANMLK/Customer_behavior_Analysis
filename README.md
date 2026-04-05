Customer Shopping Behavior Analysis | Python + PostgreSQL + Power BI

Most shopping datasets get a bar chart and a heatmap. This one got a full analytical pipeline.
This project starts with a raw 3,900-row retail dataset and moves through every stage of a real data workflow. Python handles the messy work first: category-wise median imputation for missing review ratings, redundancy detection that caught promo_code_used and discount_applied being identical across all rows, and feature engineering that converts freetext purchase frequency into numeric days and bins customers into age quartiles using quantile-based segmentation.

The cleaned data is pushed into PostgreSQL via SQLAlchemy, where ten structured queries answer actual business questions. Not just "what is the average spend" but things like which customers used discounts and still spent above average, whether repeat buyers are converting to subscribers, and which products dominate within each category using window functions.
The final layer is a Power BI dashboard that ties the SQL findings into one view.

The interesting part of this project is not the tools used. It is the reasoning behind each decision: why median over mean, why drop a column instead of keeping it, why partition by category instead of ranking globally.
Built with Python, pandas, SQLAlchemy, PostgreSQL, pgAdmin, and Power BI.
