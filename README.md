## Chicago Food Safety and Business Licensing: Data Integration and Analytics Using Apache Spark

## Project Overview

This project uses Apache Spark and Databricks to combine two public datasets from the City of Chicago: Food Inspections and Business Licenses.

The aim is to build a data integration pipeline that cleans, transforms, and joins the datasets, then uses Spark SQL to analyze inspection outcomes, risk levels, yearly trends, and business licensing information.

## Datasets

The project uses two publicly available datasets from the City of Chicago Data Portal:

1. Food Inspections

https://data.cityofchicago.org/d/4ijn-s7e5

2. Business Licenses

https://data.cityofchicago.org/d/r5kz-chrr

The original CSV files are not included in this repository because of their large sizes. They can be downloaded directly from the links above.

## Technologies Used

- Apache Spark
- PySpark
- Spark SQL
- Databricks
- Parquet

## Project Workflow

1. Load both CSV datasets into Spark DataFrames.
2. Inspect schemas and identify data quality issues.
3. Convert licensing dates into the appropriate format.
4. Select the latest licensing record for each license number.
5. Handle missing risk classifications.
6. Join the inspection and licensing datasets using license numbers.
7. Perform eight analytical queries using Spark SQL.
8. Create three visualizations in Databricks.
9. Save the integrated dataset in Parquet format and validate the results.

## Results

The final integrated dataset contains 303,131 inspection records.
Key findings include:

- 156,419 passing inspections.
- 57,812 failed inspections.
- 45,801 inspections passing with conditions.
- Restaurants recorded the largest number of failed inspections among facility types.
- Retail Food Establishment was the most frequently represented business license category.

These figures describe inspection records, not unique businesses.

## How to Run the Project

1. Create or open a Databricks workspace with Apache Spark available.
2. Download both datasets from the official links provided above.
3. Create a Unity Catalog Volume using the following location:
  
   "/Volumes/chicago_food_safety/food_safety_project/raw_data/"

4. Upload the downloaded CSV files to this Volume and name them:
   
   - "food_inspections.csv"
   - "business_licenses.csv"

5. Import the "Main.ipynb" notebook into Databricks.
6. Ensure that the notebook has access to the required Volume.
7. Run all notebook cells in sequence.
If using a different Volume location, update the "raw_path" variable in the notebook.

The integrated Parquet dataset is saved to:

"/Volumes/chicago_food_safety/food_safety_project/raw_data/integrated_food_safety.parquet"

The processed dataset is not included in this repository.

## Limitations

- The integrated dataset includes only inspection records with matching business license information.
- Historical inspections are linked to the latest selected licensing record, which may not represent the license status at the time of inspection.
- Invalid or missing licensing issuance dates may affect which records are retained.
- Inspection counts should not be interpreted as failure rates without considering the number of inspections in each category.

## Author

Nandini Rampal
BSc Data Science, AI and Digital Business
GISMA University of Applied Sciences (GH1036538)
