 
# 💰 Expense Tracking System – Smarter Budgeting, Better Living

![Project Banner](frontend_ui.png)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-success)](https://fastapi.tiangolo.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-orange)](https://www.mysql.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

---

## 📌 Overview
Managing finances is more than just tracking numbers — it’s about making **informed decisions** that shape your future.  
The **Expense Tracking System** is a **full-stack personal finance manager** designed to help users **log, monitor, and analyze** their expenses with ease.  

With its **intuitive interface** and **powerful backend**, this project turns financial tracking from a tedious task into a productive habit.

---

## 🎯 Problem Statement
In today’s fast-paced lifestyle, many individuals struggle to:
- Keep track of daily expenses  
- Monitor monthly budgets effectively  
- Identify spending patterns for better decision-making  

The **Expense Tracking System** addresses these challenges by providing:
- **Real-time insights**
- **Budget monitoring tools**
- **Interactive analytics**
  
---

## 🚀 Key Highlights
- 📒 **Expense Management** – Add, update, and view expenses  
- 💡 **Budget Planning** – Set monthly limits & get real-time progress alerts  
- 📊 **Interactive Analytics** – Visualize spending trends & categories  
- 🖥 **User-Friendly UI** – Minimal learning curve, maximum efficiency  
- ⚡ **Fast & Scalable Backend** – Built with FastAPI + MySQL  

---

## 🛠 Tech Stack
| Layer         | Technology |
|--------------|------------|
| **Frontend** | Streamlit / Custom Python UI |
| **Backend**  | FastAPI (Python) |
| **Database** | MySQL |
| **Visualization** | Matplotlib |
| **Testing**  | Pytest |
| **Design**   | Canva |

---

## 📂 Project Structure
```

Expense-Tracking-System/
├── backend/
│   ├── server.py
│   ├── db\_helper.py
│   └── logging\_setup.py
├── frontend/
│   ├── app.py
│   ├── add\_update.py
│   ├── budgets\_ui.py
│   └── analytics\_ui.py
├── tests/
│   ├── backend/
│   └── frontend/
├── frontend\_ui.png
└── requirements.txt

````

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/tharannum/Expense-Tracking-System.git
cd Expense-Tracking-System
````

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Configure MySQL Database

```sql
CREATE DATABASE expense_manager;
```

Update credentials in `backend/db_helper.py`:

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "your_user",
    "password": "your_password",
    "database": "expense_manager"
}
```

### 4️⃣ Run the Backend

```bash
uvicorn backend.server:app --reload
```

### 5️⃣ Run the Frontend

```bash
streamlit run frontend/app.py
```

---

## 📊 Example Dashboard

![Frontend UI](frontend_ui.png)

---

## 💡 Skills Learned

* Backend API Development (FastAPI)
* SQL Database Design & Management
* Data Visualization (Matplotlib)
* Testing with Pytest
* UI/UX Design Principles

---

## 🤝 Contributing

1. Fork this repository
2. Create a new branch (`feature-xyz`)
3. Commit your changes
4. Push to your branch and open a PR

---

## 📬 Contact

**Author:** [Tharannum Nakwa](https://www.linkedin.com/in/tharannum-nakwa/)
**GitHub:** [tharannum](https://github.com/tharannum)

---

⭐ *If this project helps you manage your finances better, don’t forget to star the repository!* ⭐


