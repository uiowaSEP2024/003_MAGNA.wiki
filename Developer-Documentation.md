# Dev Doc

## Current commands
Several commands are implemented in order to aid in setting up a solid development environment. They are as follows:

### Setting Up Dependencies
```bash
poetry install
```
This command will look at the poetry.lock to find all decencies needed to install for the application. If there are any major changes made in the pyproject.toml file to the dependancies, it will prompt you to run an additional command, follow the instructions it gives in terminal to update your poetry.lock with the new values and rerun the above command.
 
### Creating Migrations and Migrating the Database
```bash
poetry run python manage.py makemigrations
```
This command will look through your project and create any migrations needed for changes made in the models that will need to be translated into database changes.
```bash
poetry run python manage.py migrate
```
The migrations you have made will not be reflected in the database without running this command. The command will run all migration files and apply them to the database.
### Running the Application Locally
```bash
poetry run python manage.py runserver
```
This command will allow to run the application on local in order to easily find bugs and check out UI changes. Email is not setup on local however. When running this command, you should see a blue link returned in terminal, click on this to go to the website running locally. If you do not see this, the instance should be running here (http://127.0.0.1:8000/). 

### Flushing the Database
```bash
poetry run python manage.py flush
```
If for any reason you need to completely empty your database and start new, either with seeded values that can be inserted with the commands below or to be completely empty, this command can be used. It will ask for a permission to empty the database, to confirm this, type yes into the terminal when prompted. If you wish to not do this, you can type no to abort the action.

### Seed Workflows for Forms 
(003_MAGNA/workflows/management/commands/seed_workflows.py)
```bash
poetry run python manage.py seed_workflows
```
**This command in necessary for proper function of form submission.** On success you should see the following message in terminal: "Seeded the database with the example workflow". It will add in a basic workflow for each of the forms implemented. 
* Absence Request: Manager -> HR
* Work Order: Manager
* Travel Authorization: Manager -> HR 

If any changes are desired for the seeded workflows, steps can be changed in the seed file in the array of strings. In order to add a completely new form workflow in, 3 lines will needed to be added. For this example, new_workflow is the name of the new form and these lines can be added near similar lines corresponding to other forms:
```python
steps_new_workflow = ["manager", "hr"] # (Corresponds to the form being sent to a manager, and the the hr department)
form_name_new_workflow = "New Workflow"
Workflow.objects.create(steps=steps_new_workflow, form_name=form_name_new_workflow)
```

### Seed Employees
(003_MAGNA/login/management/commands/seed_employees.py)
```bash
poetry run python manage.py seed_employees
```
This command adds several different employees to the database, consisting of:
* 25 Floor: Basic workers interacting with kiosk, not logged into system
* 5 Kiosks: Logged in on floor kiosks, connect a form with where it was filled out.
* 5 HR: Employees in Human Resources department
* 5 Managers: Managers of floor employees
* 1 Admin: A superuser that has extra permissions 

The usernames and passwords for every role (except admin) follows a simple pattern:  
> Username: {role name}{#}  
> Password: {role name}pass{#} 
 
So, for example, the 4th kiosk login will be:  
> Username: kiosk4
> Password: kioskpass4  

The one admin has the following credentials:  
> Username: admin  
> Password: adminpass123  

### Seed Absence Requests
```bash
poetry run python manage.py seed_absence_requests
```
Seeds the database with 25 Absence request forms

### Seed Work Orders
```bash
poetry run python manage.py seed_work_orders
```
Seeds the database with 25 Work Order forms

### Seed Travel Authorizations
```bash
poetry run python manage.py seed_travel_authorizations
```
Seeds the database with 25 Travel authorization forms.

### One command that does all
```bash
python setup.py
```
For developer convenience, we have provided an easy, all-in-one command to do all of the above for you. The command will prompt you if you would like to flush and seed the database, this should be done if it is your first time setting up, or if you would like to fully reset the database with all seeded values. This does come with the following prerequisites:
1. Python 3.11 or greater is installed.
2. Poetry version 1.2.2 or greater.
3. You have navigated to the base directory (003_MAGNA)


## Commit messages
During development, multiple commit prefixes were used to make parsing commits easier. When making a commit, it is best practice to structure your commit as one of the codes below followed by a colon and a short sentence of what you did. 

Codes: 

BUG: - Fix for runtime crash or incorrect result​

COMP: - Compiler error or warning fix​

DOC: - Documentation change​

ENH: - Improvement on current functionality​

PERF: - Performance improvement​

STYLE: - No logic impact (indentation, comments)​

WIP: - Work In Progress not ready for merge​

RM: - Removing files/ dead code​

ADD: - Adding New functionality​

TEST: - Adding tests

These also must be paired with a detailed commit message. Simply saying "worked on html" most likely isn't enough. You should include what file was worked on, in relation to what feature. This will help other developers to see what you committed, and walk back any changes if needed during bug fixing.

## Pre-Commit Pipeline
To help keeps things clean throughout the development process, we have added a pre-commit pipeline that should work with GitHub desktop, within PyCharm, and with command line git. These help enforce best coding and style practices as well as minimize small merge conflicts. The following shows the included steps in order of how they are run.
* Black
Repo: https://github.com/psf/black
>* Version: 24.1.1
>* Hook: Black
>* Description: Uses the Black code formatter to ensure code is formatted consistently.
* Flake8
>* Repo: https://github.com/pycqa/flake8
>* Version: 7.0.0
>* Hook: Flake8
>* Description: Runs the Flake8 linter, which checks for code style violations and potential programming errors in Python code.
* isort
>* Repo: https://github.com/timothycrosley/isort
>* Version: 5.13.2
>* Hook: Isort
>* Description: Uses the isort tool to organize Python imports in a standardized and consistent manner.
* pre-commit-hooks
>* Repo: https://github.com/pre-commit/pre-commit-hooks
>* Version: v4.5.0
>* Hooks:
>>* check-ast: Checks for syntax errors using Python's AST (Abstract Syntax Tree).
>>* check-case-conflict: Ensures that filenames in the repository have consistent case.
>>* check-executables-have-shebangs: Verifies that executable files have a shebang line.
>>* check-merge-conflict: Prevents commits with unresolved merge conflicts.
>>* debug-statements: Checks for leftover debug statements in code.
>>* end-of-file-fixer: Ensures files end with a newline character.
>>* name-tests-test: Checks if test function names comply with conventions (Django-specific in this case).
>>* trailing-whitespace: Checks for and removes trailing whitespace.
* bandit
>* Repo: https://github.com/pycqa/bandit
>* Version: 1.7.7
>* Hook: Bandit
>* Description: Uses Bandit, a security linter for Python, to identify common security issues in code.
* interrogate
>* Repo: https://github.com/econchick/interrogate
>* Version: 1.5.0
>* Hook: Interrogate
>* Description: Runs the interrogate tool to check for missing docstrings in Python code. The specified arguments include verbosity, ignore init, and setting a failure threshold.

To force run all of these in command line:
```
poetry run pre-commit run --all-files
```

## Code Coverage
### Python Testing with PyTest
In order to get the most recent code coverage report, in the terminal, in the main directory (003_MAGNA), run one of the following commands:
```bash 
poetry run pytest --cov-report html:cov_html --cov-branch --cov
```
The above command will look at your PyTest tests that gave been written, run them, and output how many passed/failed. A more detailed report however can be found by viewing the index.html file located in the cov_html directory. This page when viewed in your browser will show what lines are covered, missing, branches, partials, and the ability to look into each specific file and see a color coded guide of the status of the code.
### JavaScript Testing with Jest
```bash 
npx jest --coverage
```
This command does similar to the previous command for pytest, but this will run the jest tests for the javascript elements in the codebase. The index file for for this report is located at coverage/lcov-report/index.html.

### Cucumber Testing
To run the cucumber tests, the command is simple, but it does come with a few prerequisites that will be listed below. Alongside this, when running the tests it will be opening, running, and closing tabs of a variety of browsers. This will make it difficult to do anything else on your computer as it will constantly redirect you. We found it is best to let it run its course and then resume with productivity. 
```bash 
poetry run behave
```
To successfully run the tests you need to following:
1. The local server running, see above commands
2. Microsoft Edge installed on computer
3. FireFox installed on computer
4. Chrome installed on computer
 
## New HTML page that uses the common header
When creating a new html page, in order to enforce coherency, you can use the following template for your html file. This extends from a built, base.html, that includes a top bar with the magna logo and quick links to forms if the user is logged in.
```html
{% extends "base.html" %}

{% block title %}***PAGE NAME*** - Magna{% endblock %}

{% load static %}

{% block content %}
***PAGE CONTENT***
{% endblock %}
```


## Creating a new form
1. In forms/models: add a new class containing your desired information ([Django fields](https://docs.djangoproject.com/en/5.0/ref/models/fields/))
2. Create an html for your new form page in forms/templates/page_name.html
```html
{% extends "base.html" %}

{% block title %}Page Name - Magna{% block title %}        <!-- Name of your page -->

{% block content %}
                                                           <!-- HTML for your page -->
                                                           <!-- Must include {% csrf_token %} -->
                                                           <!-- See other templates for reference -->
{% end block %}
```
3. In forms/views: add a function to allow to view the page
```python
def page_name(request):
   return render(request, "page_name.html")
``` 
4. In magna/urls.py, in the urlpatterns array add: 
```python
urlpatterns = [
   path("page-name", forms.views.page_name, name="page-name"),
   ...
]
```
5. In terminal run the following command:
```bash
poetry run python makemigrations
```

DEV DOCS

# Forms
## Management/Commands
- seed_absence_requests.py
- seed_travel_authorization.py
- seed_work_orders.py

## Migrations
Holds all a history of changes in the database to allow the developer to see changes made over time, revert to any version of the database, and any new changes made to the database through the model and migrations will be stored in this directory. The migrations will have a number, followed by a few words that may help narrow down what it does and then some will have a number at the end. Any migrations with the same prepended number do not necessarily do the same thing, this is two to developers creating migrations on different branches at the same time. The number gives a general outline of in what order the migrations were created, lowest being the earliest. All migrations in this folder relate to a form available on our product. This includes: 
- Absence Request
- Travel Authorization
- Work Order
- Job PDFs

## Templates
The Templates directory holds the html pages for all of the form in our application, excluding the login which we do not count as one of our core forms. These htmls are extended from a base html that is in the templates folder of the home directory. Any javascript can be found in the static/js/ directory, and any styling can be found in the static/css/ directory. The basic format of the html pages is as follows below:
```html
{% extends "base.html" %}

{% block title %}Name of Page - Magna{% endblock %} <!-- We insert in the name of the page that will show up in the tab bar here. -->

{% load static %}

{% block content %}

```

## Tests

## __init__.py

## admin.py

## apps.py

## forms.py

## models.py

## views.py


# Home App
A place where the documentation for the home app will eventually live

# Login App
A place where the documentation for the login app will eventually live

# Management App
A place where the documentation for the management app will eventually live

# Workflows App
## Models
### Workflow
The workflow model is a model meant to represent the workflow of a specific form. This model consists of two fields:
* steps (A JSONField, decoded into a list.) - represents the steps for a form to take after submission
* form_name (A charfield) - the name of the form the workflow is supposed to apply to

## Views
### Index
The index view is a temporary view, meant to just create the new page and act as a placeholder until the UI design has been more fleshed out. 
This view also redirects the user if they are a kiosk user.
Inputs: request - same as all forms, the type of request
Outputs: Returns either the html page, or if the user is a kiosk, the home page.

### modify_workflows
The modify workflows view is a temporary view, meant to get a basic version of the list modification working. 
This view is currently broken. It is supposed to serve the user the modifyWorkflows form, however this currently does not work.
Inputs: request - same as all forms, the type of request
Outputs: A redirect when the form is submitted.

## Forms
### modifyWorkflows (form)
This is a form that is meant to take a specific index of the list, and replace the item at the index (mostly handled in the view)
The reason for the limit on index is so that as items are added and removed, a new iteration of the form can be displayed, with the index automatically set.
This form consists of two fields:
* new_item (a choice field) - The item that should be loaded in to that index
* replace_index (an integer field) - the index of the list that should be replaced.

## Tests
### test_workflow_creation_with_valid_data
This test is meant to test that a workflow can be created with valid data. This test is passing.