# Earthquake Pattern and Anomaly Detection Using Data Mining

**Muhib Ur Rahman Mohammed** · CSC 6740 Data Mining, Fall 2026 · Georgia State University

This project uses unsupervised data mining to find patterns and unusual events in 26 years of worldwide
earthquakes (magnitude 5.0 and above, 2000–2025) from the USGS ANSS Comprehensive Earthquake Catalog (ComCat).

**Questions**
1. Do earthquakes form natural groups based on magnitude, depth and location?
2. Which earthquakes are unusual, and what makes them unusual?

## Repository contents

| File / folder | Description |
|---|---|
| `Earthquake_Project.ipynb` | All the code, step by step, with outputs and charts |
| `Data/` | The three USGS CSV files used in the analysis (46,512 events) |
| `requirements.txt` | Python packages needed |

## How to run

1. Install the packages: `pip install -r requirements.txt`
2. Open `Earthquake_Project.ipynb` in Jupyter, in the same folder as `Data/`.
3. Choose **Run → Run All Cells**. It takes about a minute, and all outputs are saved to a new `results/` folder.

## Method

1. **Cleaning:** removed 60 non-earthquake events (55 volcanic eruptions, 4 nuclear explosions, 1 landslide), leaving 46,452 earthquakes. No missing core values or duplicate IDs.
2. **Feature engineering:** log-transformed depth (it is right-skewed), and latitude/longitude converted to 3-D unit-sphere coordinates so that points on either side of the 180° meridian are neighbours.
3. **Exploratory analysis:** magnitude distribution (Gutenberg–Richter law), depth classes, world map, yearly counts, correlations.
4. **PCA:** variance structure of the five standardised features.
5. **K-means:** k chosen using the elbow method, silhouette score and Davies–Bouldin index.
6. **Anomaly detection:** Isolation Forest, checked with Local Outlier Factor (LOF).
7. **Temporal extension:** nearby activity in the previous 30 days and days since the previous nearby event, used to test seasonality and to re-run clustering and anomaly detection with time included.

## Main results

- **Gutenberg–Richter b-value = 1.04**, close to the expected value of 1.
- **Six clusters (k = 6):** four regional groups of shallow events, an intermediate/deep group on subduction zones (median depth 125 km), and a major-earthquake group (mean magnitude 6.40, including both M9.1 events).
- **Isolation Forest anomalies (top 1%, 465 events)** are mostly large, deep earthquakes: mean magnitude 6.98 against 5.33 for normal events, and 30.1% deeper than 300 km against 3.4%.
- **LOF** flags small events in sparsely active regions instead; only 2 events are flagged by both methods.
- **With time added**, an active-sequence cluster appears in which 91.5% of events follow a larger nearby earthquake. Apparent seasonality disappears once such events are excluded (month test p = 0.09).

## Data source

U.S. Geological Survey, ANSS Comprehensive Earthquake Catalog (ComCat): https://earthquake.usgs.gov/data/comcat/
