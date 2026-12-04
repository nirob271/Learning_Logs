# Learning Log

Learning Log is a personal knowledge journal built with Django. It helps users organize what they are learning into topics and record dated entries for each topic.

The interface uses Django templates, Bootstrap 5, and custom responsive CSS. Each account has private topics and entries that are only accessible to the account owner.

## Features

- Register, log in, and log out
- Create and view personal learning topics
- Add, read, and edit entries for a topic
- Automatic timestamps for topics and entries
- Account-level data isolation
- Django admin integration
- Responsive Bootstrap-based interface

## Technology Stack

- **Backend:** Python, Django 6
- **Database:** SQLite for local development
- **Frontend:** Django templates, Bootstrap 5
- **Authentication:** Django authentication system
- **Styling:** Custom CSS

## Project Structure

```text
Learning Logs/
├── accounts/                 # Registration and account routes
├── learning_logs/            # Topics, entries, views, forms, and templates
│   ├── migrations/           # Database migration files
│   ├── static/               # Custom CSS and static assets
│   └── templates/            # Application templates
├── ll_project/               # Django project settings and root URLs
├── db.sqlite3                # Local SQLite database
├── ll_env/                   # Local virtual environment
└── manage.py                 # Django management utility
```
