<div align="center">

<img src="my-app/src/assets/textlook_logo_red_transparent.png" alt="TextLook" width="90" />

# Text*Look*

**Because knowledge shouldn't be hard to find.**

A textbook marketplace made exclusively for Northeastern University students.

<small>Made in <a href="https://oasisneu.com/">Oasis</a> during the Spring 2026 project series.</small>

[Features](#features) · [Repository](#repository) · [Getting Started](#getting-started) · [Final Words](#final-words)
</div>


## Purpose
Students struggle to sell any kind of books bought for a course. Whether it be physical textbooks, lab notebooks, or others. Text*Look*'s goal was to provide a simple way for students to connect and sell materials.

## Features

### Marketplace
<p align="center">
<img src="my-app/src/assets/marketplace.png" alt="Marketplace" width="600"/> <img src="my-app/src/assets/listing.png" alt="Add Listing" width="200"/>
Browse listings to see what materials are available and the details about them. Upload your own listings easily.
</p>

### Others
- **Wants** - Star listings that you find interesting, storing them in a dedicated section
- **Settings** - Easily edit your profile data, such as your password
- **Editing Listings** - Click on a listing you've posted, and edit it at will
- **Email** - Connect with sellers about their listings

## Repository

```text
.
├── backend/             # Supabase and FastAPI
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   └── routers/
├── my-app/              # React and JavaScript
│   ├── src
│   │   ├── app.css
│   │   ├── app.jsx
│   │   ├── assets/
│   │   ├── components/
│   │   ├── main.jsx
│   │   ├── pages/
│   │   │   ├── login
│   │   │   ├── marketplace
│   │   │   └── settings
│   │   └── supabase.js
```

## Getting Started

### Prerequisites

- **Node.js 20.19+** (22.12+ recommended; developed with 26.14.0). Runs the React front end through Vite. 
- **npm 11+** (comes with Node.js). Installs the front-end packages listed in `my-app/package.json`.
- **Python 3.13** (developed with 3.13.9). Runs the FastAPI back end in `backend/`.
- **pip** (comes with Python). Installs the back-end packages into a virtual environment.
- **A Supabase project**, with its project URL and API keys. The database and user accounts are stored here.

### Environment files

Two `.env` files hold your Supabase settings.

- `backend/.env` needs `SUPABASE_URL`, `SUPABASE_KEY`, and `SUPABASE_SERVICE_KEY`.
- `my-app/.env` needs `VITE_API_URL` (the address of the FastAPI server), `VITE_SUPABASE_URL`, and `VITE_SUPABASE_KEY`.

### Frontend

```bash
cd my-app
npm install
npm run dev     # → http://localhost:5173
```

### Backend

```bash
cd backend
source venv/bin/activate
uvicorn main:app --reload       # → http://127.0.0.1:8000
```

## Final Words
Text*Look* as a project was developed as a learning environment for developers in Oasis. It helped teach us the basics of web development. This project has some noticeable issues, but overall is the culmination of the learning we did over four months. 

**Text*Look* is no longer in development and will not be kept up. Thank you for reading about it.**
