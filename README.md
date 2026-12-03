# Electric Vehicle Clustering and Driving Range Analysis

This project examines 478 electric vehicle records to answer two questions. How well does battery capacity predict driving range? Do vehicles grouped by battery capacity, top speed and acceleration also differ in driving range?

The analysis was carried out in Python in Google Colab using pandas, Matplotlib and scikit-learn.

## Dataset

The data comes from Urvish Ahir’s [Electric Vehicle Specs Dataset (2025)](https://www.kaggle.com/datasets/urvishahir/electric-vehicle-specifications-dataset-2025) on Kaggle. The four columns used in the analysis had no missing values, and there were no exact duplicate rows. All 478 records were retained.

## Methods and results

- **Driving range distribution.** The median recorded range was **397.5 km**, and the middle half of the records fell between **320 and 470 km**.
- **Linear regression.** Battery capacity was used to predict driving range with an 80/20 train–test split. An additional 10 kWh was associated with **44.43 km** more predicted range. The test mean absolute error was **37.45 km**, and the test **R² was 0.773**.
- **K-means clustering.** Battery capacity, top speed and 0–100 km/h acceleration time were standardised before clustering. Among the solutions tested, two clusters gave the highest mean silhouette score (**0.454**).
- **Cluster comparison.** Driving range was left out of the clustering inputs and used afterwards to compare the groups. The two clusters had median ranges of **310 km** and **460 km**.

The notebook generates four figures: a driving-range histogram, a scatter plot with the fitted regression line, a silhouette score plot and a box plot comparing driving range across the two clusters.

## Run the notebook

1. Download the `.ipynb` notebook from this repository and open it in [Google Colab](https://colab.research.google.com/).
2. Download and extract the CSV from the Kaggle dataset page.
3. Upload the CSV using Colab’s **Files** panel. The notebook expects it at `/content/electric_vehicles_spec_2025.csv.csv`. If your file has a different name, update the path in the `pd.read_csv()` cell.
4. Select **Runtime → Run all** to reproduce the results and generate the four figures.

## Assessment

University of Hertfordshire · 7PAM2000
