# week 11 Automobile Data Cleaning and Analysis

## Objective
To clean and analyze automobile data using Python and understand vehicle features such as horsepower, engine size, price, mileage and body style.

## Dataset
- **File:** `Automobile_data.csv`
- Contains automobile details such as make, fuel type, body style, horsepower, engine size, curb weight, mileage and price.
- Missing values are represented by `?`.

## Tech Stack
- Python
- Pandas – Data cleaning and manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Google Colab – Notebook environment

## Project Structure
```text
.
├── Automobile.ipynb
├── Automobile_data.csv
├── automobile_cleaned.csv
└── README.md
```

## Setup and Usage

### Google Colab
1. Upload the notebook to Google Colab.
2. Upload `Automobile_data.csv`.
3. Update the dataset path if required.
4. Run all cells in order.

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

## Project Workflow

1. Load and inspect the automobile dataset.
2. Display the first and last five records.
3. Check dataset shape, columns and statistical summary.
4. Identify and handle missing values.
5. Convert columns into appropriate data types.
6. Calculate power-to-weight ratio.
7. Calculate combined mileage (MPG).
8. Analyze automobile features by body style.
9. Compare engine locations.
10. Check duplicate records and remaining missing values.
11. Export the cleaned dataset as `automobile_cleaned.csv`.

## Key Features
- Handles missing values using median imputation.
- Calculates power-to-weight ratio.
- Calculates combined fuel efficiency.
- Analyzes average horsepower, engine size, weight and price.
- Compares different body styles and engine locations.
- Saves the cleaned dataset as a CSV file.

## Output
- Cleaned automobile dataset.
- Missing-value summary.
- Updated data types.
- Power-to-weight ratio.
- Combined MPG values.
- Body-style and engine-location analysis.
- Exported CSV file.

## Conclusion
This project demonstrates how Python can be used to clean, process and analyze automobile data. It helps understand vehicle specifications, performance, fuel efficiency and pricing through data analysis.
