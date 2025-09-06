# 📚 Book Library

A simple web-based book library application built with **Python**, **Flask**, and **SQLAlchemy**.  
This is my first project using a database — it allows adding, editing, and listing books stored in SQLite.

---

## 🚀 Features
- Add new books to the collection
- Edit existing book details
- View a list of all books
- Data stored in SQLite via SQLAlchemy ORM

---

## 📂 Project Structure
project-folder/
├── instance/ # Database
│ └── new_books_collection.db
├── static/ # CSS files
│ └── styles.css
├── templates/ # HTML templates
│ ├── add.html
│ ├── edit.html
│ └── index.html
├── main.py # Entry point
└── README.md # Project documentation

---

## 🔧 Installation
Clone the repo and install dependencies:


git clone https://github.com/your-username/your-repo.git
cd your-repo
pip install -r requirements.txt

# Run the project:

VS Code → Click the Run button at the top right.

PyCharm → Click the Play button next to main.py.

Or via terminal:

python main.py

# 🤝 Contributing

Fork the project

Create a feature branch (git checkout -b feature/YourFeature)

Commit changes (git commit -m "Add feature")

Push to branch (git push origin feature/YourFeature)

Open a Pull Request