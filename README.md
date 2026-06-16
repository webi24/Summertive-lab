# 📋 Python CLI Project Management Tool

A command-line application for managing users, projects, and tasks — built with Python, argparse, OOP, and file-based JSON persistence.

---

## Features

- Create and list users
- Add projects to users (one-to-many)
- Add and complete tasks within projects (one-to-many)
- Search all projects and tasks for a user
- Data persists across sessions via `data/data.json`
- Pretty output via the `rich` library

---

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/muthomi-labs/project-manager-cli.git
cd project-manager-cli
```

### 2. Create a virtual environment
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

---

## Running CLI Commands

```bash
# Add a user
python main.py add-user --name "Alex" --email "alex@example.com"

# List all users
python main.py list-users

# Add a project to a user
python main.py add-project --user "Alex" --title "CLI Tool" --description "Build a CLI" --due "2026-07-01"

# List projects for a user
python main.py list-projects --user "Alex"

# Add a task to a project
python main.py add-task --project "CLI Tool" --title "Write tests" --assign "Alex"

# List tasks in a project
python main.py list-tasks --project "CLI Tool"

# Mark a task complete
python main.py complete-task --project "CLI Tool" --task "Write tests"

# Search all of a user's projects and tasks
python main.py search --user "Alex"
```

---

## Running Tests

```bash
pytest tests/ -v
```

---

## Project Structure

```
project_manager/
├── main.py              # CLI entry point (argparse + handlers)
├── models/
│   ├── person.py        # Base Person class
│   ├── user.py          # User extends Person; owns Projects
│   ├── project.py       # Project owns Tasks
│   └── task.py          # Task with status tracking
├── utils/
│   ├── storage.py       # JSON save/load
│   └── helpers.py       # find_user, find_project, ID sync
├── data/
│   └── data.json        # Auto-generated persistence file
├── tests/
│   └── test_models.py   # Pytest unit tests
└── requirements.txt     # rich
```

---

## OOP Design Highlights

- **Inheritance**: `User` extends `Person` (name/email validation shared)
- **Composition**: `User` has Projects; `Project` has Tasks
- **@property**: Validated setters on `name`, `email`, `title`
- **Class attributes**: `_id_counter` on each model for auto-incrementing IDs
- **`__str__` / `__repr__`**: Clean CLI and debug output
- **`to_dict` / `from_dict`**: Serialize/deserialize for JSON persistence

---

## Known Issues

- No authentication — all users are accessible to anyone running the tool
- IDs are not globally unique across sessions if `data.json` is deleted
- `rich` is optional; the tool falls back to plain print if not installed

---

## Author

Evans Muthomi — [github.com/muthomi-labs](https://github.com/muthomi-labs)
