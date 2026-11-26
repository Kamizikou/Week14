# Campus Student Web Portal (Week 14 — Django Templates)

**Student:** Ismael Haven Caday  
**Course:** Python Programming 2  
**Activity:** Week 14 Laboratory Activity — Django Template Language (DTL)  

## Project Overview
A branded student web portal built with Django featuring reusable template inheritance (`{% extends %}`, `{% block %}`, `{% include %}`), static asset management (`{% load static %}`, `{% static %}`), responsive CSS styling, and accessible UI navigation across **Home** and **About** pages.

## Folder Structure
```text
campus_portal/
├── manage.py
├── campus_portal/
│   ├── settings.py
│   └── urls.py
└── portal/
    ├── views.py
    ├── urls.py
    ├── static/
    │   └── portal/
    │       ├── css/
    │       │   └── style.css
    │       └── images/
    │           └── logo.png
    └── templates/
        └── portal/
            ├── base.html
            ├── home.html
            ├── about.html
            └── partials/
                └── navbar.html

```

## Setup & Local Execution

1. **Clone the repository** and navigate into the project directory:
```bash
git clone (https://github.com/Kamizikou/Week14.git)
cd campus_portal

```


2. **Create and activate a virtual environment:**
```bash
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

```


3. **Install Django:**
```bash
python -m pip install django

```


4. **Run the development server:**
```bash
python manage.py runserver

```


5. **Open in your browser:**
* **Home Page:** `http://127.0.0.1:8000/`
* **About Page:** `http://127.0.0.1:8000/about/`



## Accessibility & UI Features

* **High-Contrast Color Palette:** Slate-blue header and footer (`#214d68`) with white text (`#ffffff`), paired with dark charcoal-navy body text (`#203040`) on a light background (`#f5f8fb`).
* **Keyboard Navigation:** Semantic `<nav aria-label="Main navigation">` landmark with high-visibility gold focus rings (`3px solid #ffdb70` via `:focus-visible`).
* **Descriptive Media:** Header logo rendered via `{% static %}` with meaningful `alt` text.
* **Responsive Layout:** CSS media query (`@media (max-width: 600px)`) stacks navigation links cleanly on mobile screens.

---

## Reflection Questions

### 1. Why is a shared `base.html` more maintainable than duplicating page layouts?

With a shared base, the header, navigation, footer, and CSS link live in one place. If I want to change a menu item or the logo, I edit it once and every page updates. If I copied the layout into each page, I'd have to change every file, and it would be easy to miss one and end up with pages that don't match.

### 2. What is the difference between `{% load static %}` and `{% static %}`?

{% load static %} goes at the top of the template and makes Django's static tag available. {% static 'path/to/file' %} is the tag you actually use in href or src to build the URL of a specific file. Without the load line, the second one throws an error.

### 3. If a CSS file fails to load, what would you check first and why?

I'd open the browser's Network tab first to see the exact URL it requested and whether it returned a 404, because that shows where the problem is. Then I'd check that the path in {% static %} matches the real folder structure (portal/static/portal/css/style.css), that {% load static %} is at the top of base.html, and that portal is in INSTALLED_APPS.
