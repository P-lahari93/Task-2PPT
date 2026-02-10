 Git transactions from local to remote repo and vice versa.
 Candidates Should explain  git init, 
 git add, 
 git commit -m "message", 
 git push, and 
 git pull  
 git checkout 
 git branch 
 git merge 
 git push origin --delete



# 📊 Task-2PPT

A PowerPoint generator tool that automatically creates a **professional PPT presentation** from a user’s input text or topic descriptions.  
This project converts ideas into slide decks instantly, using Python.

📂 **GitHub Repository:**  
https://github.com/P-lahari93/Task-2PPT

---

## 📌 Overview

Task-2PPT is a Python-based project that generates Microsoft PowerPoint (.pptx) presentations programmatically from structured text input.  
It is helpful for quickly generating slides for reports, seminars, assignments, and meetings.

---

## 🚀 Features

- Creates slides automatically based on input content
- Adds titles and content to slides
- Generates usable `.pptx` files
- Useful for students, professionals, and educators

---

## 🛠 Tech Stack

- **Python**
- **python-pptx library** (for PPT generation)
- **CLI / Script based tool**

---

## 📁 Project Structure

Task-2PPT/
│
├── input/ # Folder for input text files
├── output/ # Folder where generated PPT files are saved
├── create_ppt.py # Script to generate PowerPoint
├── requirements.txt # Python dependencies
└── README.md # Project documentation


---

## 🚧 Requirements

Before running the project, ensure you have:

✔ Python installed (3.7+)  
✔ `python-pptx` library

---

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/P-lahari93/Task-2PPT.git
cd Task-2PPT
Create & activate a virtual environment (optional):

python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
Install dependencies:

pip install -r requirements.txt
📊 Usage
Edit the input text file inside the input/ folder with slide content.

Run the script:

python create_ppt.py
Check the output/ folder for the generated .pptx file.

