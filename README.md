CFX – Mini SaaS Platform

A modern multi-tool SaaS platform built with Flask, providing a clean UI, secure API-Key system, and premium-ready architecture.
Includes Link Shortener, QR Code Generator, Password Generator, analytics tracking, and user authentication.

Features
Core Features

URL Shortener with click analytics

QR Code Generator (PNG export)

Secure Password Generator

Full User Authentication (Register/Login/Logout)

User Dashboard & Recent Activity

Dark Mode + Responsive UI

Glass-morphism design style

Google Fonts + Bootstrap 5

Smooth animations and transitions

Advanced Features

User-specific API Key generation

API Key authentication middleware

Request rate-limiting

Premium vs Free user system

Usage tracking

Database-driven analytics

Automatic short ID generator

Secure hashed passwords

SQLite local DB (can be upgraded to PostgreSQL)

 Tech Stack
Layer	Technologies
Backend	Flask, Python, SQLAlchemy
Frontend	HTML, Jinja2, Bootstrap 5, CSS
Database	SQLite (prod-ready migration possible)
Security	API Keys, Hashlib, Werkzeug Security
UX/UI	Glassmorphism, Dark Theme, Custom Themes

mini-saas-platform/
│
├── app.py
├── instance/
│   └── mini_saas.db
│
├── templates/
│   ├── layout.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── shorten.html
│   ├── qrcode.html
│   ├── password.html
│   └── analytics.html
│
├── static/
│   ├── qr/
│   └── css/js (if needed)
│
└── venv/ (ignored by .gitignore)
installation & Setup

Follow these steps to run the project locally.
git clone https://github.com/SBerkeSahinn/mini-saas-platform.git
cd mini-saas-platform
Create Virtual Environment
python -m venv venv
Mac / Linux
source venv/bin/activate
Windows
venv\Scripts\activate
Install Dependencies
pip install -r requirements.txt

Run the Application
python app.py
Your application will be available at:
http://127.0.0.1:5000
