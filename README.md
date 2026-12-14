# Flask & MongoDB — DevOps Assignment

**Name:** Abhinav Yadav

**GitHub:** https://github.com/abhinavyadav-netizen/Flask_and_MongoDB_Abhinav_Yadav

A Flask application with a JSON API route and a frontend form that stores submitted data in **MongoDB Atlas**, with success and error handling.

## Features

| Route | What it does |
|-------|--------------|
| `GET /api` | Reads `data.json` (backend file) and returns it as a JSON list |
| `GET /` | Shows the form (name, email) |
| `POST /` | Inserts the data into MongoDB Atlas. Success → redirect to `/success`. Error → shown on the same page, no redirect |
| `GET /success` | Shows "Data submitted successfully" |

## Project structure

```
app.py              Flask application
data.json           backend data for /api
requirements.txt    flask, pymongo, python-dotenv
.env.example        template for MONGO_URI (MongoDB Atlas connection string)
templates/          form.html, success.html
static/style.css    styling
screenshots/        output screenshots
Flask_and_MongoDB_Abhinav_Yadav.docx   documentation
```

## How to run

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # put your MongoDB Atlas connection string in MONGO_URI
python3 app.py            # http://localhost:5000
```

Tested on Ubuntu 24.04 (WSL2) with Python 3.12.3 and a free MongoDB Atlas M0 cluster.

> `.env` contains the database password, so it is not committed. Use `.env.example` as the template.
