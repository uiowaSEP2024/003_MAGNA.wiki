# MAGNA Django Project Wiki

Welcome to the MAGNA Django Project Wiki. This repository documents the web application's setup, page structures, navigation, and styling guidelines. Our application is built using Django, a high-level Python web framework that encourages rapid development and clean, pragmatic design.

## Table of Contents

- [Project Structure](#project-structure)
- [Page Descriptions](#page-descriptions)
  - [Login Page](#login-page)
  - [Home Page](#home-page)
  - [Requests Page](#requests-page)
- [Styling Guide](#styling-guide)

## Project Structure

Our project follows the standard Django project structure:

```
magna/
├── __init__.py
├── asgi.py
├── settings.py
├── urls.py
├── wsgi.py
├── static/
├── templates/
└── manage.py
```

- `static/`: Contains CSS, JS, and other static files.
- `templates/`: Contains HTML files for the web pages.

## Start Up
Clone the project
```
git clone https://github.com/uiowaSEP2024/003_MAGNA.git
```

Set up project
* Ensure python is installed *
* Ensure poetry is installed *
``` terminal
cd project_directory
poetry install
python manage.py migrate
```

Run Django server
``` terminal
poetry run python manage.py runserver
```

Run Docker server

How to set up a Docker Environment:
- Install the Docker application on your device
- Open the Docker application and make sure it says "Engine running" in the bottom left
- Open the terminal in the root directory of the project
- Run the command "docker-compose build" to initialize the Docker environment
- Run "docker-compose up" or "docker-compose up --build" to start the container
``` terminal
docker-compose build
docker-compose up
docker-compose up --build
```
- Open your browser and open https://localhost:8000 to see the application

Notes:
- A database must be set up for Docker to work
- You only need to run docker-compose build the first time
- Updates to the application will be shown without needing to restart Docker
- Environment changes must be done with Docker open in order for it to be changed in Docker

## Page Descriptions

### Login Page

The login page (`login.html`) features a simple form for user authentication. It includes fields for username and password and a submit button.

### Home Page

The home page (`home.html`) is the landing page after login, providing navigation to various sections of the application like "Time Off," "Job Openings," and "HR Safety and Well Being."

### Requests Page

The requests page (`requests.html`) displays a list of user requests with a status indicator. It includes tabs for sorting between "New Request," "Current Requests," and "Statistics."

## Styling Guide

Styling is consistent across all pages, utilizing a red, black, and white/gray color scheme. We use CSS Grid for layout and flexbox for navigation styling. Each page must maintain visual consistency with the home page design.