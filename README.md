# Spendly — Expense Tracker

A Flask-based personal expense tracking web application. Log transactions, understand spending patterns, and take control of your finances.

## Features

- User registration and login
- Add, edit, and delete expenses
- Category breakdowns (Bills, Food, Health, Transport, etc.)
- Monthly summaries and date-range filtering
- Clean, responsive UI

## Tech Stack

- **Backend:** Python / Flask
- **Database:** SQLite
- **Frontend:** Jinja2 templates, vanilla CSS & JS
- **Testing:** pytest, pytest-flask

## Project Structure

```
expense-tracker/
├── app.py              # Flask app and route definitions
├── database/
│   └── db.py           # SQLite connection, init_db, seed_db helpers
├── templates/
│   ├── base.html       # Shared layout (navbar, footer)
│   ├── landing.html    # Marketing landing page
│   ├── login.html      # Sign-in form
│   └── register.html   # Registration form
├── static/
│   ├── css/style.css
│   └── js/main.js
└── requirements.txt
```

## Getting Started

**Prerequisites:** Python 3.9+

```bash
# 1. Clone the repo
git clone https://github.com/ipsita-gayatri/expense-tracker.git
cd expense-tracker

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the development server
python app.py
```

Open <http://localhost:5001> in your browser.

## Running Tests

```bash
pytest
```

## UI Status

> **Note:** The current UI is actively being redesigned. Layouts, styles, and component structure are subject to change.

## Roadmap

- [ ] Step 1 — Database setup (`get_db`, `init_db`, `seed_db`)
- [ ] Step 3 — User authentication (login / logout sessions)
- [ ] Step 4 — User profile page
- [ ] Step 7 — Add expense form
- [ ] Step 8 — Edit expense
- [ ] Step 9 — Delete expense
- [ ] Charts and spending analytics
