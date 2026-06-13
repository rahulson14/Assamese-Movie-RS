# 🎬 Assamese Movie Recommendation System

An intelligent, content-based Movie Recommendation System exclusively tailored for **Assamese Cinema**. This project uses Machine Learning (TF-IDF Vectorization & Cosine Similarity) to suggest similar Assamese movies based on user preferences.

## 🌟 Features
- **Extensive Regional Dataset:** Powered by a custom-built dataset of **500+ Assamese movies** featuring rich metadata including genres, cast, director, keywords, and taglines spanning from the 1930s to the 2020s.
- **Content-Based Filtering:** Recommends movies by analyzing the similarity of text features rather than user ratings.
- **Typo Tolerance:** Integrates `difflib` to accurately identify the closest movie title even if the user makes a spelling mistake during input.
- **Fast & Accurate:** Built with Scikit-Learn's efficient `TfidfVectorizer` and `cosine_similarity` metrics.

## 🛠️ Technologies Used
- **Python 3**
- **Pandas** (Data Manipulation)
- **NumPy** (Numerical Computing)
- **Scikit-Learn** (Machine Learning algorithms)
- **Difflib** (String matching)
- **Jupyter Notebook**

## 📂 Project Structure
```text
├── movies.csv                     # Custom dataset of 544 Assamese movies with filled features
├── recommendation_system.ipynb    # Main Jupyter Notebook containing the ML model and logic
└── README.md                      # Project documentation
```

## 🚀 How It Works
1. **Data Pre-processing:** The system reads `movies.csv` and handles any missing values by converting them to empty strings.
2. **Feature Extraction:** It combines relevant features (`title`, `genres`, `keywords`, `tagline`, `cast`, `director`) into a single text string for each movie.
3. **Vectorization:** Transforms the combined text data into numerical vectors using `TfidfVectorizer`.
4. **Similarity Calculation:** Computes the `cosine_similarity` between all movie vectors.
5. **Recommendation:** When a user inputs a movie, the system finds the closest match, looks up its similarity scores, and outputs the Top 30 most similar movies.

## 💻 Getting Started

### Prerequisites
Make sure you have Python and Jupyter installed. You will also need the following libraries:
```bash
pip install pandas numpy scikit-learn jupyter
```

### Running the Project
1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/your-username/assamese-movie-recommendation.git
   cd assamese-movie-recommendation
   ```
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook recommendation_system.ipynb
   ```
3. Run all the cells in the notebook.
4. When prompted, enter your favorite Assamese movie (e.g., `Village Rockstars` or `Dr Bezbaruah`), and the system will output the top 30 recommendations!

*(Note: Ensure the dataset path in `pd.read_csv()` points correctly to your `movies.csv` file!)*

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📜 License
This project is open-source and available under the [MIT License](LICENSE).
