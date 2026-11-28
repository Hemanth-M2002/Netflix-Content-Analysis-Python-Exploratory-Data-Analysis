# 🎬 Netflix Content Analysis | Python EDA

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1IT1H_hhtmMfX9qOLwMu9b7TpcGTTMHpQ?usp=sharing)

## 📌 Overview 
This project explores Netflix's content catalogue using Python and Exploratory Data Analysis (EDA). It investigates content trends, genres, production countries, runtime, audience certifications, cast and crew characteristics, and ratings to uncover patterns and derive data-driven insights.

The objective is to understand how Netflix's catalogue has evolved and identify insights that could support content strategy and catalogue planning.

## 🎯 Objectives
* Analyse Movies vs TV Shows distribution and release trends.
* Identify popular genres and their evolution.
* Explore movie runtimes and TV Show seasons.
* Examine production countries and international content trends.
* Analyse audience certifications.
* Explore cast, directors and ratings.
* Translate findings into business-oriented recommendations.

## 🛠️ Tools & Technologies
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Collab (Notebook Environment)

## 📂 Dataset
The project uses two datasets:

| Dataset | Description |
|---|---|
| `titles.csv` | Netflix title metadata, including release year, genres, runtime, production countries and ratings. |
| `credits.csv` | Cast and crew information associated with titles. |

The datasets are linked using the title identifier (id).

## 🔍 Analysis & Visualizations

### 1. Content Distribution & Release Trends

Explore the distribution of Movies and TV Shows and how content releases have evolved over time.

    Content Distribution
<img width="1184" height="583" alt="content_type_distribution" src="https://github.com/user-attachments/assets/aab2ec60-304a-436d-aa1e-d4597bf6b2aa" />

    Release Trends
<img width="1184" height="584" alt="movie_vs_tv_release_trend" src="https://github.com/user-attachments/assets/0ba05d96-2b53-45e2-bdc9-fb4af8852167" />


### 2. Genre Analysis

Identify the most represented genres and examine how genre trends have evolved.

    Top Genres
<img width="1184" height="583" alt="top_15_genres" src="https://github.com/user-attachments/assets/88f87f04-e101-4f95-afc3-509fd4225072" />

### 3. Runtime & TV Show Seasons

Explore movie runtime distributions and TV Show season patterns.

    Movie Runtime Distribution
<img width="1584" height="484" alt="movie_runtime_distribution" src="https://github.com/user-attachments/assets/0e72b452-6a85-42e5-af57-17235e1c3560" />

### 4. Global Production

Analyse production countries and explore the representation of international content.

    Top Production Countries
<img width="1184" height="583" alt="top_production_countries" src="https://github.com/user-attachments/assets/11e2ee5a-d5c9-4caf-868e-1844990ce648" />

### 5. Audience Certifications

Examine audience certification distribution across the catalogue.

    Audience Certification Distribution

<img width="1183" height="583" alt="age_certification_distribution" src="https://github.com/user-attachments/assets/4cc45a5e-8702-4305-9733-3a8f31999f7e" />

### 6. Ratings Analysis

Compare IMDb and TMDB ratings and explore relationships between numerical features.

    IMDb vs TMDB Ratings
<img width="990" height="790" alt="imdb_vs_tmdb_score_agreement" src="https://github.com/user-attachments/assets/8b7cc99b-ae8c-4f1d-8aaf-7f0fb779547e" />

## 📈 Key Findings

* The analysed catalogue contains 5,850 titles, comprising 3,744 Movies and 2,106 TV Shows.
* Movies account for approximately 64% of the analysed catalogue.
* TV Shows have increased their representation in more recent release periods.
* Drama and Comedy are among the most represented genres.
* The United States is the largest production-country contributor in the dataset.
* TV-MA is a prominent audience certification.
* IMDb and TMDB scores show a positive correlation of approximately 0.57.

## 💡 Business Insights

* Maintaining a balanced Movies and TV Shows portfolio can help address different content consumption preferences.
* Established genres such as Drama and Comedy can be evaluated alongside emerging genre trends when planning content investments.
* International production markets represent opportunities for catalogue diversification.
* Ratings can support content evaluation, but should be combined with engagement, retention and viewing data when making content decisions.

## ⚠️ Limitations

* Release year does not represent the date a title was added to Netflix.
* Catalogue data does not directly measure viewership, engagement or subscriber performance.
* IMDb and TMDB ratings may contain audience selection bias.
* A TV Show with one season does not necessarily indicate cancellation.
* Titles may be associated with multiple production countries.
* The dataset represents a snapshot and may not reflect the current Netflix catalogue.


## 🚀 How to Run

This project was developed using Google Colab.

**1. Clone the repository**

```bash
git clone https://github.com/Hemanth-M2002/Netflix-Content-Analysis-Python-Exploratory-Data-Analysis.git
```

**2. Open the notebook**

Open Netflix_Content_Analysis.ipynb in Google Colab.

**3. Add the datasets**

Upload titles.csv and credits.csv into your Colab environment or connect Google Drive.

**4. Install dependencies if required**
!pip install pandas numpy matplotlib seaborn

**4. Launch Google Colab Notebook**

```bash
Google Collab notebook Netflix_Content_Analysis.ipynb
```

**5. Run the notebook**

Execute the notebook cells sequentially to reproduce the analysis and visualizations.

---

## 📁 Repository Structure

```text
Netflix-Content-Analysis/
│
├── README.md
├── Netflix_Content_Analysis.ipynb
├── data/
│   ├── titles.csv
│   └── credits.csv
└── Images
```

---

## 📚 Dataset Source

- **Dataset:** [Netflix TV Shows and Movies – Kaggle](https://www.kaggle.com/datasets/victorsoeiro/netflix-tv-shows-and-movies)
- **Dataset Author:** Victor Soeiro

---

## 👤 Author

**Hemanth M**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

---

*This project represents my learning and practical application of Python-based data analytics, exploratory data analysis and data-driven storytelling.*
