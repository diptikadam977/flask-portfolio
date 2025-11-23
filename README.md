Overview

This project is a simple personal portfolio website built using Flask.
It includes:

A homepage

A short introduction

A list of projects

A basic contact form

The purpose of this task is to understand how Flask renders templates using HTML files inside the templates folder.

Folder Structure
project_folder/
│── app.py
│── templates/
│     └── index.html
└── README.md

Files Included

app.py – Flask application file

index.html – HTML template for the homepage

README.md – Documentation file

Tools & Technologies Used

Python 3

Flask

HTML

VS Code (recommended editor)

How to Run This Project
1. Install Flask

Open terminal in your project folder and run:

pip install flask

2. Run the Flask App

In the terminal:

python app.py

3. Open in Browser

Go to:

http://127.0.0.1:5000


Your portfolio page will appear.

app.py (Flask Code Used)
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def home():
    return render_template("index.html")

if __name__ == "__main__":
    app.run(debug=True)

index.html (Template Code Used)
<!DOCTYPE html>
<html>
<head>
    <title>My Portfolio</title>
</head>

<body>

<h1>Hi, I'm Dipti 👋</h1>
<p>Beginner Python Developer and BSc CS Student</p>

<h2>Projects</h2>
<ul>
    <li>Calculator App</li>
    <li>To-do App</li>
    <li>Web Scraper</li>
    <li>REST API</li>
</ul>

<h2>Contact Me</h2>
<form>
    <input type="text" placeholder="Your Name"><br>
    <input type="email" placeholder="Email"><br>
    <textarea placeholder="Your message"></textarea><br>
    <button>Send</button>
</form>

</body>
</html>

Conclusion

This task demonstrates:

How Flask loads HTML templates

How routing works (@app.route("/"))

How to structure a simple web project

How to build a basic portfolio page

The project successfully runs on Flask and displays your portfolio as required.