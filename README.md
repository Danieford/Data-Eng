# Python ETL Pipeline for Data Standardization

## Project Overview

This project contains a Jupyter Notebook (`etl_code.ipynb`) that implements a complete Extract, Transform, and Load (ETL) pipeline. The script aggregates personal data (names, heights, and weights) from multiple source formats, standardizes the measurement units, and saves the clean data into a unified CSV file. It also includes a logging mechanism to track the pipeline's progress.

## Features

* **Multi-Format Extraction:** Capable of ingesting data from **CSV**, **JSON**, and **XML** files located in the working directory.
* **Data Standardization:**
* Converts **Height** from inches to meters.
* Converts **Weight** from pounds to kilograms.


* **Automated Logging:** Records distinct pipeline stages and timestamps to a text file for auditing.

## Technologies Used

* **Python 3**
* **Pandas:** For DataFrame manipulation and CSV/JSON reading.
* **Glob:** For pattern matching filenames (e.g., `*.csv`).
* **XML.etree.ElementTree:** For parsing XML data structures.
* **Datetime:** For generating timestamps for logs.

## Pipeline Architecture

### 1. Extraction Phase

The `extract()` function iterates through the current directory using the `glob` library to identify source files. It handles three specific formats:

* **CSV:** Reads using `pd.read_csv`.
* **JSON:** Reads line-delimited JSON using `pd.read_json`.
* **XML:** Parses the XML tree to find `name`, `height`, and `weight` tags and appends them to the DataFrame.

### 2. Transformation Phase

The `transform(data)` function standardizes the measurement units:

* **Height Conversion:** `height * 0.0254` (Inches to Meters), rounded to 2 decimal places.
* **Weight Conversion:** `weight * 0.45359237` (Pounds to Kilograms), rounded to 2 decimal places.

### 3. Loading Phase

The `load_data()` function exports the final processed DataFrame to a target CSV file named **`transformed_data.csv`**.

### 4. Logging

The `log_progress(message)` function appends status updates to **`log_file.txt`**.

* **Timestamp Format:** `YYYY-Mon-DD-HH:MM:SS` (e.g., `2025-Oct-25-10:30:00`).
* **Logged Milestones:**
* ETL Job Started
* Extract phase started/ended
* Transformation phase started/ended
* Loading phase started/ended



## How to Run

1. Ensure you have the required input files (`.csv`, `.json`, `.xml`) in the same directory as the notebook.
2. Install pandas if not already installed:
```bash
pip install pandas

```


3. Run the notebook cells sequentially.
4. Check the output:
* **Data:** `transformed_data.csv`
* **Logs:** `log_file.txt`

