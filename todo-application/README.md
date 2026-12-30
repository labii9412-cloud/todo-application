# Todo Application — My Daily Tasks

A static, responsive Todo Application created for DigiSkills 3.0 Batch-05, Full Stack Development with MERN, Hands-on Exercise No. 1.

## Features
- Semantic HTML structure (`header`, `main`, `section`, `form`, lists, and `footer`)
- Task title, due date, priority selector, and Add Task button
- All, Active, and Completed filter buttons
- Five sample tasks with checkbox, priority, due date, Edit, and Delete controls
- Distinct Low, Medium, and High priority labels
- Completed task text shown with line-through
- Responsive layout: form fields stack vertically on small screens

> This is the static first version required by the exercise. Buttons and form controls are visual only; functionality is not required yet.

## Project structure
```text
todo-application/
├── index.html
├── css/
│   └── style.css
└── README.md
```

## Run locally
Open `index.html` in a web browser.

## Git commands
```bash
git init
git status
git add index.html README.md
git commit -m "Add HTML structure for todo application"
git add css/style.css
git commit -m "Style todo application"
git add css/style.css
git commit -m "Make todo application responsive"
git log --oneline
```

## GitHub
Create a public repository named `todo-application`, then connect and push:
```bash
git remote add origin https://github.com/YOUR-USERNAME/todo-application.git
git branch -M main
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username.
