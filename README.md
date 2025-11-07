## Employee CRUD API (Django REST Framework)

A simple Employee Management System built using Django REST Framework that supports full CRUD operations, pagination, filtering, and search functionality.

## Features

Add Employee – Create a new employee record.

List Employees – View all employees with pagination.

Update Employee – Modify existing employee details.

Delete Employee – Remove an employee record.

Filter by Department – Filter employees by department name.

Search by Name or Designation – Quickly find employees.

Upload Photo – Optional employee photo (Max size: 5MB).

## Tech Stack

Backend: Django, Django REST Framework

Database: SQLite (default, easily switchable to PostgreSQL/MySQL)

Dependencies: djangorestframework, django-filter, pillow (for image uploads)

## Installation & Setup
1. Clone the Repository
git clone https://github.com/yourusername/employee-crud-api.git
cd employee-crud-api

2️. Create a Virtual Environment
python -m venv venv
venv\Scripts\activate       # On Windows
source venv/bin/activate    # On Mac/Linux

3️. Install Dependencies
pip install django djangorestframework django-filter pillow

4️. Run Migrations
python manage.py makemigrations
python manage.py migrate

5️. Run the Server
python manage.py runserver
Server will start at: http://127.0.0.1:8000/

## API Endpoints
Method -	Endpoint	- Description
POST -	/api/employees/ -	Add new employee
GET	- /api/employees/	- List all employees
PUT	- /api/employees/<id>/ -	Update employee details
DELETE - /api/employees/<id>/ -	Delete employee
GET	- /api/employees/?department=IT -	Filter employees by department
GET	- /api/employees/?search=John	- Search employees by name or designation
GET -	/api/employees/?page=2 -	Paginated listing

## Model Fields
Field -	Type -	Description
name	- CharField -	Employee full name
email	- EmailField (unique) -	Unique employee email
department -	CharField (choices) -	Department name
designation -	CharField -	Employee’s job title
salary -	DecimalField -	Employee salary
photo	- ImageField	- Optional profile photo (≤ 5MB)
