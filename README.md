<div align="center">

# RevisionDeck

### Flashcards for Active Recall & Spaced Repetition

**RevisionDeck** is a lightweight flashcard revision web application built with Python, Flask, and SQLite. Users can group question-and-answer cards into decks, review cards using active recall, rate how well they remembered each answer, and see which cards are due for review.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-black?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## Features

- Create flashcards with a deck name, question, and answer.
- View all cards ordered by their next due date, or filter cards by deck through the API.
- Reveal answers during a review session and rate recall as Again, Hard, Good, or Easy.
- Schedule the next review date using the selected rating and the card's previous interval.
- View summary counts for total cards, cards due today, and distinct decks.
- Delete flashcards that are no longer needed.

## How It Works

1. Create a deck by adding a card with a deck name, question, and answer.
2. Attempt to recall the answer before revealing it.
3. Rate the result as **Again**, **Hard**, **Good**, or **Easy**.
4. RevisionDeck calculates and stores the next due date and review count.
5. Return to cards when they are due.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend application logic |
| Flask | Web framework and HTTP routes |
| SQLite | Local relational database |
| HTML | Page structure |
| CSS | Application styling |
| JavaScript | Browser-side interactions and API requests |
| pytest | Automated tests |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip

### 1. Clone the repository

```bash
git clone https://github.com/aryansrivastava707-cpu/Revision-Deck.git
cd Revision-Deck
```

### 2. Create a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

The application initializes its SQLite database automatically. The database filename can be changed with the `DATABASE` environment variable.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Render the flashcard application. |
| `GET` | `/api/cards` | List cards; optionally filter with the `deck` query parameter. |
| `POST` | `/api/cards` | Create a card. Requires `deck`, `question`, and `answer`. |
| `POST` | `/api/cards/<card_id>/review` | Record a review rating: `again`, `hard`, `good`, or `easy`. |
| `DELETE` | `/api/cards/<card_id>` | Delete a card. |
| `GET` | `/api/stats` | Return total cards, due cards, and deck counts. |

## Run Tests

```bash
pytest -q
```

## Project Structure

```text
RevisionDeck/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── static/
│   └── style.css
├── templates/
│   └── index.html
└── tests/
    └── test_app.py
```

## Current Scope & Limitations

The current implementation includes card creation, review ratings, interval-based due-date scheduling, card deletion, and summary statistics. Deck editing, dedicated progress charts, importing/exporting cards, accounts, and cloud synchronization are not implemented in this version.

## Author

**Aryan Srivastava**

- GitHub: [@aryansrivastava707-cpu](https://github.com/aryansrivastava707-cpu)
- Portfolio: [aryansrivastava-portfolio-dev.netlify.app](https://aryansrivastava-portfolio-dev.netlify.app)
- LinkedIn: [Aryan Srivastava](https://www.linkedin.com/in/aryan-srivastava-4a2467442)

---

