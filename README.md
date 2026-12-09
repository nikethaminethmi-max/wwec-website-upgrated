# WWEC – Official Corporate Website

### World Wide Engineering & Constructions (Pvt) Ltd

**Building Smarter. Building Stronger. Building the Future.**

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit%20Now-0B1F3A?style=for-the-badge)](https://wwec-website-upgrated.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Backend-black?style=flat-square&logo=flask)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/Status-Private%20Business%20Project-gold?style=flat-square)]()

## 📌 About the Project

The WWEC Corporate Website is a modern web application developed for **World Wide Engineering & Constructions (Pvt) Ltd**, a construction company providing professional construction and engineering services.

The platform presents the company's services, projects, company information and contact details through a professional online presence.

The application also includes backend functionality that allows the company to manage customer enquiries and update its project gallery through a secure administration dashboard.

## 🌐 Live Website

Visit the website:

**https://wwec-website-upgrated.vercel.app/**

## ✨ Key Features

### 1. Corporate Website
- Professional and responsive user interface.
- Company profile and business information.
- Construction services and project presentations.
- Project gallery.
- Contact and enquiry section.
- Light and dark mode support.
- Modern animations and visual elements.

### 2. Customer Enquiry Management
- Online customer contact form.
- Input validation.
- Spam and duplicate submission protection.
- Automatic enquiry submission to Google Sheets.
- Centralized enquiry management.

### 3. Project Gallery Management
- Admin dashboard for uploading project images.
- Supports JPG, JPEG, PNG and WEBP formats.
- Project images stored in Google Drive.
- Gallery information managed through Google Sheets.
- Newly uploaded projects can appear automatically on the website.

### 4. Secure Admin Dashboard
- Protected administrator login.
- Password hashing using PBKDF2.
- Session-based authentication.
- Rate limiting.
- CSRF protection.
- Administrative project gallery management.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Interactive functionality |
| Tailwind CSS | UI styling |
| Python | Backend development |
| Flask | Web application framework |
| Google Sheets | Enquiry and gallery data management |
| Google Drive | Project image storage |
| Vercel | Website deployment |

## 📂 Project Structure

```text
wwec-website-upgrated/
│
├── public/                 # Website pages and static assets
│
├── templates/              # Flask HTML templates
│
├── app.py                  # Main Flask application
│
├── requirements.txt        # Python dependencies
│
├── Procfile                # Application startup configuration
│
├── vercel.json             # Vercel deployment configuration
│
└── README.md               # Project documentation
```

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.x
- Git
- Visual Studio Code (recommended)

### Step 1 – Clone the Repository

```bash
git clone https://github.com/nikethaminethmi-max/wwec-website-upgrated.git
```

### Step 2 – Navigate to the Project

```bash
cd wwec-website-upgrated
```

### Step 3 – Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### Step 4 – Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5 – Configure Environment Variables

Configure the required application settings and Google integration credentials using environment variables.

Keep sensitive credentials outside the source code. Never upload passwords, API keys or private service account credentials to GitHub.

### Step 6 – Run the Application

```bash
python app.py
```

### Step 7 – Open the Website

Public website:

```text
http://localhost:5000
```

Admin login:

```text
http://localhost:5000/admin/login
```

**Note:** Google Sheets, Google Drive and administrator functionality require the appropriate backend configuration and credentials.

## 🔐 Security

The application includes several security measures:

- Secure password hashing.
- Session-based authentication.
- CSRF protection.
- Login rate limiting.
- Input validation.
- Spam and duplicate enquiry protection.
- Environment-based configuration for sensitive information.

## 🚀 Deployment

The project includes Vercel deployment configuration.

Live deployment:

https://wwec-website-upgrated.vercel.app/

## 🏢 Company Information

**World Wide Engineering & Constructions (Pvt) Ltd**

A professional construction and engineering company focused on delivering quality construction solutions.

**Building Smarter. Building Stronger. Building the Future.**

## 👨‍💻 Development

Developed and maintained as part of the digital transformation and website development work for World Wide Engineering & Constructions (Pvt) Ltd.

---

© World Wide Engineering & Constructions (Pvt) Ltd. All Rights Reserved.
