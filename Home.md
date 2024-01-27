# MAGNA Django Project Wiki

Welcome to the MAGNA Django Project Wiki. This repository documents the web application's setup, page structures, navigation, and styling guidelines. Our application is built using Django, a high-level Python web framework that encourages rapid development and clean, pragmatic design.

## Table of Contents

- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Page Descriptions](#page-descriptions)
  - [Login Page](#login-page)
  - [Home Page](#home-page)
  - [Requests Page](#requests-page)
- [Styling Guide](#styling-guide)
- [Navigation](#navigation)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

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

## Page Descriptions

### Login Page

The login page (`login.html`) features a simple form for user authentication. It includes fields for username and password and a submit button.

### Home Page

The home page (`home.html`) is the landing page after login, providing navigation to various sections of the application like "Time Off," "Job Openings," and "HR Safety and Well Being."

### Requests Page

The requests page (`requests.html`) displays a list of user requests with a status indicator. It includes tabs for sorting between "New Request," "Current Requests," and "Statistics."

## Styling Guide

Styling is consistent across all pages, utilizing a red, black, and white/gray color scheme. We use CSS Grid for layout and flexbox for navigation styling. Each page must maintain visual consistency with the home page design.

## Navigation

The navigation bar is consistent across all pages and includes links to the Home page and other main sections of the application. Ensure links are correctly set up with Django's URL dispatcher.

## Troubleshooting

Common issues, such as 404 errors when linking pages, are usually due to incorrect URL patterns in `urls.py`. Make sure that named routes correspond to the `href` attributes in your HTML templates.

## Contributing

We welcome contributions to the MAGNA Django Project. Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.