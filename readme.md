# Student Management System

## Project Overview
Student Management System ek web application hai jiska use student details ko add, update, delete aur view karne ke liye kiya jata hai.

Project architecture:

Frontend → Backend API → Azure MySQL Database

- Frontend: HTML, CSS, JavaScript
- Backend: FastAPI (Python)
- Database: Azure MySQL (PaaS Service)

---

# Project Flow

1. User frontend page open karega
2. User data enter karega
3. Frontend backend API ko request bhejega
4. Backend request process karega
5. Backend Azure MySQL database se connect karega
6. Database data store/retrieve karega
7. Response frontend ko return hoga

Flow Diagram:

Frontend
↓
Backend API
↓
Azure MySQL Database

---

# Requirements

System me ye install hona chahiye:

- Python 3.x
- VS Code
- Azure Account
- Azure MySQL Database
- Git (optional)

---

# Python Packages Installation

Terminal open kare:

```bash
pip install fastapi
pip install uvicorn
pip install sqlalchemy
pip install pymysql
```

Ya ek hi command:

```bash
pip install fastapi uvicorn sqlalchemy pymysql
```

---

# Project Folder Structure

```text
StudentManagementSystem/

│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── backend/
│   ├── main.py
│   ├── database.py
│   └── models.py
│
└── README.md
```

---

# Azure MySQL Database Setup

Step 1:
Login to Azure Portal

Step 2:
Create Azure Database for MySQL

Step 3:
Create database

Step 4:
Save:

- Server Name
- Username
- Password
- Database Name

Step 5:
Open Networking settings

Step 6:
Add client IP in firewall rules

Step 7:
Save changes

---

# Database Connection Setup

Open database.py

Add Azure database connection string:

```python
DATABASE_URL="mysql+pymysql://username:password@servername.mysql.database.azure.com/databasename"
```

Replace:

username → Azure username

password → Azure password

servername → Azure server name

databasename → Database name

---

# Run Backend Server

Open terminal:

```bash
cd backend
```

Run:

```bash
uvicorn main:app --reload
```

If server starts successfully:

```bash
Uvicorn running on:
http://127.0.0.1:8000
```

---

# Run Frontend

Open frontend folder

Run:

```bash
index.html
```

OR use Live Server in VS Code

---

# API Testing

Open browser:

```text
http://127.0.0.1:8000/docs
```

FastAPI Swagger page open hogi.

Yahan:

- Add Student
- Update Student
- Delete Student
- View Student

API test kar sakte ho.

---

# Working Process

Student data enter karega

↓

Frontend request bhejega

↓

Backend request receive karega

↓

Backend Azure database se connect karega

↓

Data database me save hoga

↓

Response frontend me display hoga

---

# Features

- Add Student
- Update Student
- Delete Student
- View Student
- Azure Database Connectivity
- FastAPI Backend
- Responsive User Interface

---

# Conclusion

Is project me frontend aur backend API ke through Azure MySQL database se connection establish kiya gaya hai. System student records ko efficiently manage karta hai.