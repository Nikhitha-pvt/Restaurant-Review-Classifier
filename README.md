**Restaurant Review Classifier** 🚀

Hi! I made this small project to classify restaurant reviews as "Liked" or "Not Liked" using a simple NLP pipeline and a Naive Bayes model. This README explains the tech stack, how to set up a virtual environment on Windows (`cmd.exe`), train the model, and run the web app. 😊

**What this project does** 🔍:

- **Summary:** Takes a restaurant review as input and predicts whether the reviewer "Liked" or "Not Liked" the experience.
- **Model:** Naive Bayes (trained with TF-IDF features).
- **Web app:** FastAPI + Jinja2 frontend for a simple UI.

**Project structure** 📁:

- `Restaurant_Reviews.tsv`: Dataset used for training.
- `train_model.py`: Script that preprocesses data and saves `model.pkl` and `vectorizer.pkl`.
- `model.pkl`, `vectorizer.pkl`: Trained model and vectorizer (may be created by training).
- `app/`:
  - `main.py`: FastAPI app entrypoint.
  - `text_utils.py`: Text preprocessing helpers used by both training and the app.
  - `templates/index.html`: Simple UI for entering reviews.
  - `static/style.css`: App styles.
- `requirements.txt`: Python dependencies.

**Tech Stack** 🛠️:

- **Language:** Python 3.8+ (works with modern Python)
- **Web:** FastAPI, Uvicorn
- **ML:** scikit-learn, joblib
- **Data:** pandas
- **NLP helpers:** nltk

**Prerequisites** ✅:

- Python installed and on `PATH`.


**Quick setup & run (Windows `cmd.exe`)** 💻
Open `cmd.exe` and run these commands (copy-paste line by line):

```bat
cd /d "your_folder_path"

:: 1) Create a virtual environment named 'venv'
python -m venv venv

:: 2) Activate the venv (cmd.exe)
venv\Scripts\activate

:: 3) Upgrade pip and install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

:: 4) Optional: download NLTK stopwords (needed by training / preprocessing)
python -c "import nltk; nltk.download('stopwords')"

:: 5) Train the model (creates `model.pkl` and `vectorizer.pkl` in project root)
python train_model.py

:: 6) Run the FastAPI app using uvicorn
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

After step 6, open your browser at `http://127.0.0.1:8000` to see the UI.

**Notes / Troubleshooting** ⚠️:

- If `train_model.py` errors out because it expects the dataset to have 1000 rows, make sure `Restaurant_Reviews.tsv` is present and not truncated.
- If `model.pkl` or `vectorizer.pkl` are already present you can skip training — the app expects them in the project root.
- If you see OneDrive permission or path issues, try moving the project to a plain folder like `C:\projects\restaurant-review-classifier`.
- If `uvicorn` isn't found after installing `requirements.txt`, ensure the venv is activated and that `pip` installed packages successfully.

**How the app expects files** 📂:

- `app/main.py` loads `model.pkl` and `vectorizer.pkl` from the project root. If these files are missing the app will raise an exception at start.

**Optional: Remove Git metadata** 🧹
If you want to remove the `.git` history from this folder (this will remove all git metadata):

```bat
rmdir /s /q ".git"
```

Or to only remove the remote but keep local git history:

```bat
git -C "c:\Users\Nikhi\OneDrive\Desktop\sem5\GEN AI\GEN AI PROJECT\restaurant-review-classifier" remote remove origin
```

**How to contribute / experiment** 🔬:

- Try other models (Logistic Regression, SVM) in `train_model.py`.
- Add more preprocessing steps in `app/text_utils.py` and re-train.

**Acknowledgements / Notes** ✨:

- Dataset: original dataset used is included as `Restaurant_Reviews.tsv` (public dataset used in many NLP tutorials).
- I made this as a student project — simple, educational, and a starting point for bigger experiments.

If you want, I can also:

- Add pinned versions to `requirements.txt`.
- Run the setup commands here and start the server (if you want me to try).

Happy coding! 😄
