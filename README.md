# 🎬 Movie Recommender System

A content-based Movie Recommender System built with Python and Streamlit, deployed live on Render. It recommends the top 5 similar movies based on a selected title and fetches their posters dynamically.

## 🚀 Live Demo
**[Try the live app here](https://movie-recommender-system-g6ua.onrender.com)**

*(Note: Hosted on Render's free tier, so the first load after inactivity may take ~50 seconds to wake up.)*

## ✨ Features
- Select from a dropdown of movies from the TMDB 5000 dataset.
- Instantly get the **top 5 most similar movies** using cosine similarity.
- Displays movie titles alongside their fetched posters in a clean 5-column Streamlit layout.

## 🛠️ Tech Stack
- **Language:** Python
- **Web Framework:** Streamlit
- **Data Processing / ML:** Pandas, Scikit-learn (cosine similarity)
- **Large File Storage:** Git LFS (for `similarity.pkl`)
- **Deployment:** Render

## 📁 Project Structure
- `app.py` – Main Streamlit application.
- `movies.pkl` – Preprocessed movie metadata.
- `similarity.pkl` – Precomputed cosine similarity matrix (~150 MB, tracked via Git LFS).
- `requirement.txt` – Python dependencies.

## ⚙️ Run Locally
1. Clone the repository (make sure Git LFS is installed so `similarity.pkl` downloads properly):
   ```bash
   git lfs install
   git clone [https://github.com/Samitjainn/movie-recommender-system.git](https://github.com/Samitjainn/movie-recommender-system.git)
   cd movie-recommender-system
