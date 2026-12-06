\# 🎧 Spotify Data Analysis \& Advanced EDA Project



\## 📌 Overview

This project explores and analyzes Spotify's track dataset to uncover insights about \*\*song popularity, energy, and danceability trends\*\*.  

It combines \*\*data cleaning\*\* and \*\*advanced exploratory data analysis (EDA)\*\* to understand what musical characteristics contribute to a song's success.



---



\## 🎯 Objectives

\- Load and clean Spotify dataset  

\- Handle missing values and duplicates  

\- Explore key musical features (popularity, energy, danceability, etc.)  

\- Perform correlation and outlier analysis  

\- Discover patterns by energy level and artist popularity  

\- Visualize trends and relationships between song features  



---



\## 🧩 Dataset

\- \*\*Source:\*\* \[gabminamedez/spotify-data](https://github.com/gabminamedez/spotify-data)  

\- \*\*Format:\*\* CSV file containing track details (artists, duration, energy, popularity, etc.)  

\- \*\*Size:\*\* ~30,000+ songs  



---



\## Run the notebooks

1. Install the notebook dependencies with `python -m pip install jupyter pandas matplotlib seaborn`.
2. Start Jupyter with `jupyter notebook` from the repository root.
3. Open [Spotify Data Cleaning and Analysis](Spotify_Data_Cleaning_and_Analysis.ipynb) first for data checks, then [Spotify Advanced EDA and Insights](Spotify_Advanced_EDA_and_Insights.ipynb) for the visualizations and correlations. Both notebooks read `data.csv` directly from the linked dataset repository, so they can also run independently. A local copy is optional. To run offline, save that file in the repository root and replace the URL with `data.csv` in each notebook.

## Key insights

In the [advanced notebook’s saved output](Spotify_Advanced_EDA_and_Insights.ipynb), popularity had Pearson correlations of **0.50 with energy**, **0.47 with loudness**, and **0.22 with danceability**. Track year had a stronger correlation (0.88), so these pairwise associations should be interpreted alongside the dataset’s time coverage. The saved correlation heatmap in the notebook shows the relationships across the numeric features.

---



\## 💻 Technologies Used

\- \*\*Python\*\*

\- \*\*pandas\*\*

\- \*\*matplotlib\*\*

\- \*\*seaborn\*\*

\- \*\*Jupyter Notebook\*\*



---



\## 🧠 Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Outlier Detection
- Data Visualization
- Insight Generation



---



\## 📁 Files in This Repository

| File Name | Description |

|------------|-------------|

| `Spotify\_Data\_Cleaning\_and\_Analysis.ipynb` | Data loading, cleaning, and descriptive statistics |

| `Spotify\_Advanced\_EDA\_and\_Insights.ipynb` | Correlation analysis, outlier detection, and insights |



---



\## 📈 Visualizations Include

\- Distribution of song popularity  

\- Scatter plots: Energy vs Danceability, Energy vs Popularity  

\- Correlation heatmap of musical features  

\- Bar charts for top artists and genres  



---



\## 🏁 How to Run

1\. Clone this repository:

&nbsp;  ```bash

&nbsp;  git clone https://github.com/premjaiswal0117/spotify-data-analysis.git




