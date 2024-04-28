# Dev Doc

## Current commands
Several commands are implemented in order to seed the database to ease development. These are
* seed_employees
* seed_absence_request 
* seed_workflows
### seed_employees
This command adds several different employees to the database, consisting of:
* 5 Kiosks
* 5 HR
* 5 Managers
* 1 Admin\
The usernames and passwords for every role (except admin) follows a simple pattern:\
Username: {role name}{1-5}\
Password: {role}pass{1-5}\
So, for example, the 4th kiosk login will be:\
username: kiosk4\
password: kioskpass4\
Admins follow a different pattern.
The one admin has the following credentials:\
Username: admin\
Password: adminpass123

### seed_absence_request 
This command seeds several absence requests in order to test the approval for this form.

### seed_workflows
This command seeds multiple workflows for each type of form, with predefined steps for testing.
This involves 3 workflows, each corresponding to a type of form.
Workflow 1 is prepared for the absence request form. The fields are defined as follows:\
steps = ['manager', 'hr']\
form_name = 'Absence Request'\
Workflow 2 is prepared for the work order form. The fields are defined as follows:\
steps = ['manager']\
form_name = 'Work Order'\
Workflow 3 is prepared for the travel authorization form. The fields are defined as follows:\
steps = ['manager', 'hr']
form_name = 'Travel Authorization'\

If any changes to these default fields is desired, they can be edited by changing the corresponding value that has been used to set the fields.\
For absence request, the fields are:\
steps_time_off: Which corresponds with the steps for absence request, in the form of a list of strings.\
form_name_time_off: Which corresponds with the form_name field, as a string.\
For work order, the fields are:\
steps_work_order: Which corresponds with the steps for the work order, in the form of a list of strings.\
form_namme_work_order: Which corresponds to the name of the form, as a string.\
For travel authorization, the fields are:\
steps_travel_auth: Which corresponds with the steps field for the travel authorization workflow, which is a list of strings.\
form_name_travel_auth: Which corresponds to the name of the form, as a string.\

This command is new, and subject to change.

## Commit messages
During development, multiple commit prefixes were used to make parsing commits easier. These are:
BUG: - Fix for runtime crash or incorrect result​

COMP: - Compiler error or warning fix​

DOC: - Documentation change​

ENH: - Improvement on current functionality​

PERF: - Performance improvement​

STYLE: - No logic impact (indentation, comments)​

WIP: - Work In Progress not ready for merge​

RM: - Removing files/ dead code​

ADD: - Adding New functionality​

These also must be paired with a detailed commit message. Simply saying "worked on html" most likely isn't enough. You should include what file was worked on, in relation to what feature. This will help other developers to see what you committed, and walk back any changes if needed during bug fixing.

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

## Forms App
A place where the documentation for the forms app will eventually live

## Home App
A place where the documentation for the home app will eventually live

## Login App
A place where the documentation for the login app will eventually live

## Management App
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