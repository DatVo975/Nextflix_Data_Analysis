# Netflix Data Analysis

A comprehensive data analysis project exploring Netflix's content library, including insights about movies, TV shows, genres, production countries, and growth trends.

## 📊 Project Overview

This project analyzes Netflix's content dataset to uncover patterns and trends in:
- **Content Type Distribution**: Movies vs TV Shows ratio
- **Production Countries**: Which countries produce the most Netflix content
- **Popular Genres**: Most common content categories
- **Growth Trends**: How Netflix's library has evolved over time
- **Geographic Diversity**: Distribution of content across regions

## 📁 Project Structure

```
Nextflix_Data_Analysis/
├── README.md                      # Project documentation
├── data/
│   └── netflix_titles.csv         # Netflix dataset
└── notebooks/
    └── netflix_analysis.ipynb     # Main analysis notebook
```

## 📈 Key Insights

1. **Content Distribution**: Netflix has significantly more movies than TV shows in its catalog
2. **Production Leaders**: United States is the dominant content producer, followed by India and other countries
3. **Popular Genres**: Drama and International Movies are the most common genres on Netflix
4. **Growth Trend**: Netflix's content library has grown rapidly since 2015, showing consistent expansion
5. **Geographic Diversity**: Content comes from multiple countries, with a focus on US and Asian markets

## 🛠️ Technologies Used

- **Python** 3.13+
- **Pandas**: Data manipulation and analysis
- **Seaborn**: Statistical data visualization
- **Matplotlib**: Visualization library
- **Jupyter Notebook**: Interactive analysis environment

## 📋 Data Cleaning & Preparation

The analysis includes the following data preparation steps:
- Converting `date_added` to datetime format
- Handling missing values in country and other fields
- Splitting multi-country and multi-genre entries into individual rows
- Removing extra whitespace from text fields
- Extracting year information from dates

## 📊 Analysis Results

### Top 10 Countries with Most Netflix Content
- United States leads with the highest number of titles
- India follows as a major content producer
- Other significant producers include countries from Europe and Asia

### Top 10 Genres on Netflix
- Drama is the most common genre
- International Movies and TV shows are also very popular
- Documentaries and comedy content are well represented

### Content Growth Over Time
- Significant growth starting from 2015
- Acceleration in content additions in recent years
- Indicates Netflix's strategy of expanding its library

## 🚀 Getting Started

### Prerequisites
- Python 3.13+
- pip or conda package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/DatVo975/Nextflix_Data_Analysis.git
cd Nextflix_Data_Analysis
```

2. Create a virtual environment:
```bash
python -m venv .venv
.venv\Scripts\activate  # On Windows
source .venv/bin/activate  # On macOS/Linux
```

3. Install required packages:
```bash
pip install pandas seaborn matplotlib jupyter ipykernel
```

4. Start Jupyter Notebook:
```bash
jupyter notebook
```

5. Open `notebooks/netflix_analysis.ipynb` to view the analysis

## 📝 Usage

Simply run the cells in the Jupyter notebook sequentially to:
1. Load the Netflix dataset
2. Explore basic statistics
3. Clean and preprocess the data
4. Generate visualizations
5. Extract key insights

## 📊 Dataset Information

- **Source**: Netflix titles dataset
- **Records**: Thousands of Netflix content entries
- **Columns**: title, type, director, cast, country, date_added, release_year, rating, duration, listed_in, description

## 💡 Future Enhancements

- Rating analysis (TV-MA, PG-13, etc.)
- Duration analysis for movies and TV shows
- Release year trends
- Director and cast analysis
- Sentiment analysis on descriptions

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Vo Thanh Dat**
- GitHub: [@DatVo975](https://github.com/DatVo975)

## 🙏 Acknowledgments

- Netflix dataset from [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Data analysis and visualization libraries: Pandas, Seaborn, Matplotlib

---

**Last Updated**: March 13, 2026
