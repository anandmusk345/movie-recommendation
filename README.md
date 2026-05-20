# 🎬 Movie Recommendation System

A sophisticated machine learning-based movie recommendation engine that suggests personalized movie picks based on content similarity, cast, crew, genres, and keywords.

## ✨ Features

- **Content-Based Filtering**: Analyzes movie attributes to find similar films
- **Multi-Dimensional Analysis**: Considers genres, keywords, cast, crew, and overviews
- **5000+ Movies Dataset**: Works with The Movie Database (TMDB) data covering diverse genres and eras
- **Scalable Architecture**: Built with industry-standard libraries (pandas, scikit-learn)
- **Production-Ready**: Includes data cleaning, preprocessing, and model serialization

## 📊 Dataset

The project utilizes The Movie Database (TMDB) with two comprehensive CSV files:

- **tmdb_5000_movies.csv** (~5.7 MB)
  - Movie metadata including budget, revenue, release date, ratings
  - Genres, keywords, overview, and more
  - 5,000 movies with 20 feature columns

- **tmdb_5000_credits.csv** (~40 MB)
  - Cast information with character names
  - Crew details including directors and producers
  - Production insights

### Data Specifications
- **Total Movies**: 4,809 (after cleaning)
- **Features Used**: Title, Overview, Genres, Keywords, Cast, Crew
- **Data Quality**: Null values handled, duplicates removed

## 🔧 Technology Stack

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **Scikit-learn** - Machine learning algorithms
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Jupyter Notebook** - Interactive development environment

## 📁 Project Structure

```
movie-recommendation/
├── README.md                              # This file
├── MOVIE RECOMENDATION.ipynb             # Main analysis and model
├── project.ipynb                          # Additional notebook
├── tmdb_5000_movies.csv                  # Movie data (5000 records)
├── tmdb_5000_credits.csv                 # Cast/Crew data
├── tmdb_5000_movies.csv.zip              # Compressed movie data
├── tmdb_5000_credits.csv.zip             # Compressed credits data
└── movies_dict.pkl                        # Serialized model (31 MB)
```

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/anandmusk345/movie-recommendation.git
   cd movie-recommendation
   ```

2. **Extract datasets** (if using compressed files)
   ```bash
   unzip tmdb_5000_movies.csv.zip
   unzip tmdb_5000_credits.csv.zip
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Open and run** `MOVIE RECOMENDATION.ipynb`

## 💡 How It Works

### Data Processing Pipeline

1. **Data Loading**
   - Load movies and credits datasets
   - Merge on movie title for unified dataset

2. **Feature Selection**
   - Extract relevant features: movie_id, title, overview, genres, keywords, cast, crew
   - Focus on content attributes for similarity analysis

3. **Data Cleaning**
   - Remove null values (3 missing overviews handled)
   - Verify no duplicates exist
   - Validate data integrity

4. **Feature Engineering**
   - Parse JSON-formatted genres and keywords
   - Extract actor and director names from cast/crew
   - Create feature vectors for similarity computation

5. **Recommendation Engine**
   - Calculate similarity metrics between movies
   - Use content-based filtering approach
   - Return top-N similar movies

### Recommendation Algorithm

The system uses **Cosine Similarity** with TF-IDF vectorization to:
- Convert movie features into numerical vectors
- Measure similarity between movie pairs
- Rank and return recommendations sorted by similarity score

## 📈 Model Performance

- **Dataset Coverage**: 4,809 movies after cleaning
- **Feature Completeness**: 100% for core recommendation features
- **Recommendation Quality**: High relevance through multi-factor analysis

## 🎯 Use Cases

✅ **For Movie Enthusiasts**: Discover new films similar to your favorites  
✅ **For Streaming Platforms**: Power personalized recommendation feeds  
✅ **For Content Curation**: Build thematic movie collections  
✅ **For Analysis**: Understand movie similarities and genre patterns  

## 📊 Data Preprocessing Example

```python
import pandas as pd
import ast

# Load datasets
movies = pd.read_csv('tmdb_5000_movies.csv')
credits = pd.read_csv('tmdb_5000_credits.csv')

# Merge on title
movies = movies.merge(credits, on='title')

# Select relevant features
movies = movies[['movie_id', 'title', 'overview', 'genres', 'keywords', 'cast', 'crew']]

# Clean data
movies.dropna(inplace=True)

# Parse JSON strings to lists
def convert(obj):
    L = []
    for i in ast.literal_eval(obj):
        L.append(i['name'])
    return L

movies['genres'] = movies['genres'].apply(convert)
movies['keywords'] = movies['keywords'].apply(convert)
```

## 🔍 Example Output

**Input Movie**: Avatar  
**Recommended Similar Movies**:
1. Prometheus (Sci-Fi, Adventure)
2. Elysium (Sci-Fi, Action)
3. Inception (Sci-Fi, Thriller)
4. Avatar 2 (Sci-Fi, Adventure)
5. Interstellar (Sci-Fi, Drama)

## 📝 Notebooks Included

- **MOVIE RECOMENDATION.ipynb** - Main project with complete analysis and model development
- **project.ipynb** - Supplementary exploration and testing

## 📦 Model Artifacts

The `movies_dict.pkl` file (31 MB) contains the pre-trained recommendation model and can be loaded for quick predictions without retraining.

```python
import pickle

with open('movies_dict.pkl', 'rb') as f:
    model_data = pickle.load(f)
```

## 🛠️ Future Enhancements

- [ ] Implement collaborative filtering
- [ ] Add user rating-based recommendations
- [ ] Build web interface with Flask/FastAPI
- [ ] Deploy as REST API
- [ ] Add real-time user feedback loop
- [ ] Integrate advanced NLP for better text analysis
- [ ] Multi-language support

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 📚 Data Sources

- **TMDB (The Movie Database)**: [www.themoviedb.org](https://www.themoviedb.org)
  - Credits: TMDB Community & Contributors
  - License: Creative Commons Attribution (CC-BY)

## 👨‍💼 Author

**Anand Musk**  
GitHub: [@anandmusk345](https://github.com/anandmusk345)

## 📞 Support & Contact

Found an issue or have suggestions? Feel free to:
- Open an GitHub Issue
- Submit a Pull Request
- Reach out on GitHub

---

<div align="center">

**⭐ If you find this project helpful, please consider giving it a star! ⭐**

Made with ❤️ for movie lovers and ML enthusiasts

</div>