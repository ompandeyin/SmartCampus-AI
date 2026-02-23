# 🎓 SmartCampus AI – LPU Resource Intelligence System

SmartCampus AI is a Flask-based Smart AI-Enabled Campus Management System developed as part of the Python & Full Stack Project (LPU – 2026).

The system manages and analyzes campus resources such as blocks, classrooms, faculty, students, and sessions. It provides real-time analytics and intelligent validation to optimize campus operations.

---

## 📌 Project Objective

The objective of this project is to design and develop a smart campus management system that:

- Manages campus infrastructure efficiently
- Prevents scheduling conflicts
- Analyzes resource utilization
- Distributes faculty workload intelligently
- Provides AI-based classroom recommendation

This system simulates how modern universities can use data analytics and intelligent logic to improve operational efficiency.

---

## 🚀 Core Features

### ✅ Resource Management
- Add / Delete Campus Blocks
- Add / Delete Classrooms
- Add / Delete Courses
- Add / Delete Faculty
- Add / Delete Students
- Schedule Class Sessions

### ✅ Smart Validation
- Prevents classroom time clashes
- Prevents faculty time clashes
- Detects overcapacity sessions
- Real-time session validation

### ✅ AI-Based Enhancements
- Intelligent Classroom Recommendation (capacity optimization logic)
- Interval-based Time Conflict Detection Algorithm
- Faculty workload estimation
- Block capacity utilization analytics

---

## 📊 System Calculations & Algorithms

### 1️⃣ Capacity Utilization Formula

Utilization % = (Used Capacity / Total Capacity) × 100

This is used to calculate:
- Classroom utilization
- Block utilization

---

### 2️⃣ Faculty Workload Calculation

Faculty workload is calculated based on total assigned session hours and compared against maximum allowable hours.

---

### 3️⃣ Time Clash Detection Logic

The system uses interval overlap logic to detect conflicts:

start_a < end_b AND start_b < end_a

This prevents:
- Room booking conflicts
- Faculty scheduling conflicts

---

### 4️⃣ AI Classroom Recommendation

The system suggests the most suitable classroom using intelligent capacity matching:

- Rooms are sorted by capacity
- The smallest room that fits the course capacity is selected
- Minimizes unused capacity

This simulates a basic AI optimization approach.

---

## 🛠️ Tech Stack

- Python
- Flask
- SQLite
- Bootstrap 5
- Chart.js
- HTML5 / CSS3

---

## 📂 Project Structure

```
smartcampus-ai/
│── app.py
│── smartcampus.db
│── schema.sql
│── requirements.txt
│
├── templates/
│   │── base.html
│   │── dashboard.html
│   │── blocks.html
│   │── classrooms.html
│   │── courses.html
│   │── faculty.html
│   │── students.html
│   │── sessions.html
│   │── analytics.html
│
└── static/
    └── css/
        └── style.css
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/smartcampus-ai.git
cd smartcampus-ai
```

### 2️⃣ Create Virtual Environment

```
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 4️⃣ Run the Application

```
python app.py
```

Open in browser:

```
http://127.0.0.1:5000
```

---

## 🎯 Motivation & Real-World Relevance

Modern universities require smart systems to manage infrastructure efficiently. Manual scheduling often leads to:

- Classroom overbooking
- Faculty overload
- Poor resource utilization

SmartCampus AI demonstrates how intelligent automation and analytics can improve decision-making and operational efficiency in educational institutions.

---

## 🔮 Future Enhancements

- Role-based login system (Admin / Faculty)
- Attendance management module
- Predictive analytics using machine learning
- Mobile application integration
- Cloud database deployment

---

## 👨‍💻 Developer

## 👨‍🎓 Author
**Om Pandey**  
Computer Science Student  
Lovely Professional University, Punjab

## 📜 Academic Integrity Note

This project is developed for academic purposes as part of university coursework. All logic, structure, and implementation are designed to demonstrate understanding of Python, Flask, database integration, and intelligent system design.