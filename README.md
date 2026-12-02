# 🎬 Recoflix – Movie Recommendation System

A movie recommendation web application built using Python, Flask and Machine Learning.

Recoflix helps users discover movies based on their favourite movie titles and selected genres.

## ✨ Features

- Movie-based recommendations
- Genre-based recommendations
- Content-based filtering
- Movie similarity using Cosine Similarity
- Movie posters using TMDB API
- Movie ratings and details
- Simple and user-friendly interface

## 🛠️ Technologies Used

- Python
- Flask
- Pandas
- Scikit-learn
- HTML
- CSS
- TMDB API

## 🧠 Recommendation Algorithm

Recoflix uses Content-Based Filtering.

The recommendation process includes:

1. Movie metadata processing.
2. Feature extraction using CountVectorizer.
3. Similarity calculation using Cosine Similarity.
4. Finding and displaying similar movies.

Features include genres, keywords, cast and director.

## 📂 Project Structure

```text
Recoflix/
│
├── app.py
├── reco_model.py
├── requirements.txt
├── movies.pkl
├── recommendations.pkl
├── tmdb_5000_movies.csv
├── tmdb_5000_credits.csv
│
├── static/
│   └── style.css
│
└── templates/
    └── index.html
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/arkitkumar/Recoflix-Movie-Recommendation-System.git
```

### 2. Open project folder

```bash
cd Recoflix-Movie-Recommendation-System
```

### 3. Create virtual environment

```bash
python -m venv venv
```

### 4. Activate environment (Windows)

```powershell
.\venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure TMDB API

Create a `.env` file in the project directory:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Keep your API key private. Do not upload `.env` to GitHub.

### 7. Run the application

```bash
python app.py
```

Open in browser:

http://127.0.0.1:5000

## 📊 Dataset

This project uses the TMDB 5000 Movies and Credits datasets.

The application currently loads 4,803 movies.

## 🚀 Future Improvements

- Deploy the application online.
- Improve recommendation accuracy.
- Add user login and watchlists.
- Add more movie information.

## 👨‍💻 Developer

**Arkit Kumar**

GitHub: https://github.com/arkitkumar

---

If you like this project, consider giving the repository a ⭐ star!