# Blog With Authentication

Full-featured blog platform with user accounts, comments, and role-based permissions.

## Features

- User registration and authentication
- Post creation restricted to authenticated users
- Author attribution for blog posts
- Comment system on posts
- Admin-only post editing and deletion
- Rich text editing
- User profile management

## Technologies

- Python 3.x
- Flask web framework
- SQLAlchemy ORM
- SQLite database
- Jinja2 templating
- Flask-Login for authentication
- Flask-Login for authentication
- Flask-WTF for form handling and validation
- CKEditor for rich text editing

## Installation

```bash
pip install -r requirements.txt
```

## Running

```bash
python main.py
```

Navigate to `http://localhost:5000` to access the application.

## Database Schema

- Users table with authentication credentials
- Posts table with author relationships
- Comments table with user and post relationships
- One-to-many relationships between users and posts/comments
