# AI Healthcare Chatbot

A Django-based web application that lets users describe their symptoms in a chat interface and receive a probable disease prediction, a description of the condition, and recommended precautions. Predictions are made using a Decision Tree / SVM model trained on a symptom–disease dataset. A standalone Tkinter desktop version of the chatbot is also included for local/offline use.

> ⚠️ **Disclaimer:** This project is for educational purposes only. It is **not** a medical device and does not provide medical diagnoses. Always consult a qualified healthcare professional for medical advice.

## Features

- 🩺 **Symptom-based prediction** — enter symptoms and get a likely disease prediction using a trained Decision Tree classifier (cross-checked against a secondary Random Forest/Decision Tree pass)
- 📋 **Condition descriptions** — returns a short description of the predicted disease
- ⚠️ **Precaution suggestions** — lists recommended precautions for the predicted condition
- 🎚️ **Severity check** — estimates whether symptoms warrant seeing a doctor, based on symptom severity and duration
- 👤 **User accounts** — registration and login system
- 🖥️ **Two interfaces**:
  - A Django web app (chat UI backed by a database-stored conversation)
  - A Tkinter desktop chatbot (`chat_bot.py`) for interactive command-line-style use

## Tech Stack

- **Backend:** Python, Django
- **Machine Learning:** scikit-learn (Decision Tree, SVM), pandas, NumPy
- **Desktop UI:** Tkinter, pyttsx3 (text-to-speech)
- **Database:** MySQL/SQL (raw SQL queries via Django's `connection.cursor()`)

## Project Structure

```
ChatBot/
├── __init__.py
├── admin.py            # Django admin registration
├── apps.py             # Django app config
├── models.py           # Message, Prompt, and registration models
├── views.py             # Web views: registration, login, chat index, prediction logic
├── urls.py              # URL routing
├── chat_bot.py          # Standalone Tkinter desktop chatbot
├── chat_bot_test.py     # Variant/testing version of the Tkinter chatbot
├── tests.py             # Django test scaffold
└── models/               # (expected) CSV datasets:
    ├── Training.csv
    ├── Testing.csv
    ├── symptom_Description.csv
    ├── symptom_severity.csv
    └── symptom_precaution.csv
```

> Note: the `models/` folder containing the CSV datasets is required at runtime but is not part of the Python module list above — make sure it sits at your project root (or adjust paths in `chat_bot.py`/`views.py` to match your layout).

## Prerequisites

- Python 3.8+
- pip
- A MySQL (or compatible) database configured in your Django `settings.py`

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Muskan164/AI-Healthcare-Chatbot-2024.git
   cd AI-Healthcare-Chatbot-2024
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django pandas numpy scikit-learn pyttsx3
   ```

4. **Add the dataset files**
   Place `Training.csv`, `Testing.csv`, `symptom_Description.csv`, `symptom_severity.csv`, and `symptom_precaution.csv` inside a `models/` directory at the project root.

5. **Configure the database**
   Update the `DATABASES` setting in your Django project's `settings.py` with your MySQL credentials, then run:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

## Usage

### Run the web app
```bash
python manage.py runserver
```
Then open `http://127.0.0.1:8000/` in your browser to register/log in and start chatting.

### Run the standalone desktop chatbot
```bash
python chat_bot.py
```
This launches a Tkinter window where you can type your symptoms and get a prediction, description, and precautions directly.

## How It Works

1. The user enters symptoms through the chat interface.
2. A `DecisionTreeClassifier` trained on `Training.csv` walks through the symptom tree to identify likely matching symptoms.
3. The user confirms or denies each suggested symptom.
4. A second model verifies the prediction against the confirmed symptom set.
5. The app looks up the predicted disease's description and precautions from the corresponding CSV files and returns them to the user, along with a severity-based recommendation on whether to see a doctor.

## Roadmap / Possible Improvements

- Replace raw SQL string interpolation in `views.py` with Django's ORM to prevent SQL injection
- Hash and salt user passwords instead of storing them in plain text
- Move hardcoded file paths and secrets into environment variables/settings
- Add proper unit tests (`tests.py` is currently a stub)
- Package the `models/` directory and dependencies with a `requirements.txt`

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

## License

Add your chosen license here (e.g., MIT).
