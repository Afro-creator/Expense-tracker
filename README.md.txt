💰 Expense Tracker (Python)

A simple **command-line Expense Tracker** built with Python, inspired by Corey Schafer’s tutorial roadmap.  
It allows you to record, view, and manage your expenses — storing data in a text file (v1) or SQLite database (v2).

---

## 🧠 Features

- 📝 Add new expenses with amount, category, and description  
- 📅 Automatically timestamp each transaction  
- 💾 Save expenses to a file or database  
- 📊 View total and category-wise summaries  
- 🧹 Delete or clear expense records  
- ⚙️ Easy to extend with more features (e.g., charts, budgets)

---

## 🏗️ Project Structure

```

expense-tracker/
│
├── main.py                 # Entry point for the program
├── expense_tracker.py      # Core functions and logic
├── expenses.txt            # Data file (for v1)
├── expenses.db             # Database (for v2)
├── requirements.txt        # Dependencies
└── README.md               # Project documentation

````

---

## 🖥️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/expense-tracker.git
cd expense-tracker
````

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # On macOS/Linux
venv\Scripts\activate         # On Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python main.py
```

---

## 🧩 Example Usage

```
========= Expense Tracker =========
1. Add Expense
2. View Expenses
3. Summary
4. Delete Expense
5. Exit
===================================
Select an option: 1

Enter amount: 15.50
Enter category: Food
Enter description: Lunch with friends
Expense added successfully!
```

---

## 🧮 Technologies Used

* **Python 3.9+**
* **datetime**, **csv**, **os**, **sqlite3** (built-in modules)
* Optional: **tabulate** for pretty console tables

---

## 🚀 Future Enhancements

* [ ] Add budget goals and alerts
* [ ] Export reports to CSV or PDF
* [ ] Visualize spending with Matplotlib
* [ ] Add CLI arguments (via `argparse`)
* [ ] Create a Flask/Django web version

---

## 🧑‍💻 Author
Edwin Koech
📫 [koechedwin115@gmail.com]
🌐 [github.com/AFRO]

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
`
