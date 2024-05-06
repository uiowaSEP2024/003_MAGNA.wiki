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
## Management/Commands
The workflows app is home to the seed_workflows command. This is stored under the workflows app, and is found at workflows/management/commands. These seed a workflow for each form into the database, with some predefined steps. Developers can run them by opening their virtual environment and running:\
`python manage.py seed_workflows`\
After that, the command will run seeding 3 workflows into the database. Each workflow has a list of steps and the name of the form its attached to. These fields are as follows for the 3 examples:\
Workflow 1:\
`step_time_off = ["manager", "hr"]`\
`form_name_time_off = "Absence Request`'\
Workflow 2:\
`steps_work_order = ["manager"]`\
`form_name_work_order = "Work Order`'\
Workflow 3:\
`steps_travel_auth = ["manager", "hr"]`\
`form_name_travel_auth = "Travel Authorization"`\

For all of these commands, the first field corresponds to the `steps` field for each workflow model. The second field corresponds to the `form_name` field of the workflow model.\
**If you haven't already, this step must be run prior to attempting to submit a form, or edit a workflow.** This is because the system expects there to be at least one workflow for each form on submission. If this is not the case, the form submission will fail. After this command has been run, the workflow editing and form submission should function as intended. \
On a successful run of the command, the console should output the following message:\
`Seeded the database with the example workflow.`\
Developers wishing to modify this message, or add other messages can do so at the bottom of the file.\
If developers wish to modify the creation of the workflow objects for each of the examples, they can do so by modifying the variables given, or by modifying the Workflow.object.create functionality in the seed_workflows.py file.
## Migrations
The migrations for the workflows app can be found in workflows/migrations. Here a developer can see the modification to the database that were generated during development. Developers, if they so wish, can also revert back to earlier versions of the database using these migrations.\
Migrations have 3 components in their naming scheme. First, it will have a set of numbers, denoting the order of the migrations that were created for this app. 0001 would be the oldest, usually an initial migration created to set up a model. Secondly, the workflow has a short name denoting what it does. Keeping with our 0001 example, in this case, the short name is initial, letting us know this was the initial migration. Finally, some migrations will have a number at the end. This is usually never used, generally only seen when you have conflicting migrations.\
In the case of workflows, we have 3 migrations:
* 0001_initial.py
* 0002_remove_workflow_status_workflow_form_name_and_more.py
* 0003_workflow_created_at.py

### 0001_initial.py
The first migration, number 0001, creates the initial model for the Workflow table. It then sets up two fields, ID (which is a default field) and status. ID is a default value, which all models will have. Generally, the id is a unique identifier for each tuple in the table. 1, for example, would be the first workflow we have created. Status was initially meant to be the status of the form tied to the workflow. It has 4 options:
* Submitted\
Means the form has just been submitted
* Manager Review\
Means the form is waiting to be reviewed by a manager
* HR Review\
Means the form is waiting to be reviewed by HR
* Approved\
Means the form is approved.
This initial model was never used in any implementation. It was initially thought that this would be the way workflows would work as a model. However, this wound up being changed in our second migration. 

### 0002_remove_workflow_status_workflow_form_name_and_more.py 
This migration, number 0002, was created during the first implementation of workflows, and thus, removed some fields. It removes the status field (as that was moved to forms) and adds the form_name field and steps field. The form_name field is a string, which is just supposed to be the name of the form, in camel case, spaces included. The steps field is a JSON field, with it defaulting to a list. This is meant to be a list of strings, where the information inside the string is the name of the role of the next step.
This was used for the first part of workflows implementation. Both of these fields still exist in the current iteration.

### 0003_workflow_created_at.py
This migration is quite simple, adding the created_at field. This field is a date field, auto filling with the current date and time that a new workflow instance was created at. This is because, when modifying a workflow, we actually create a new instance, as not to break older forms that are still being routed on their original workflow. This field is autofilled when a new workflow instance is created.

## Templates
All templates for workflows can be found under workflows/templates. Templates are the basic html files that django uses when displaying a page. While these can have CSS and JavaScript, in order to improve the user experience, those must be loaded. These htmls are extended from a base html that is in the templates folder of the home directory. Any javascript can be found in the static/js/ directory, and any styling can be found in the static/css/ directory. The basic format of the html pages is as follows below:
```html
{% extends "base.html" %}

{% block title %}Name of Page - Magna{% endblock %} <!-- We insert in the name of the page that will show up in the tab bar here. -->

{% load static %}

{% block content %}

<!-- We put the actual content of the page we want to display here -->

{% endblock %}

```
We have two templates under workflows. These are:
* management-dash.html
* modify_workflows_form.html

### management-dash.html
The management dashboard's html is relatively similar to the home page. Firstly, upon opening the file, you can see the basic format as described above. Then, as on many of our pages, we need a spot to write messages to the screen. This is done in a block, part of which is implemented in django's template language. This language, designed to be simple and used for passing variables to the html files. We pass in messages, so we can see it in a block as so:
```html
{% if messages %}

    <div class="messages">
        {% for message in messages %}
        <div class="{% if message.tags %}{{ message.tags }}{% endif %}">
            {{ message }}
        </div>
            {% endfor %}
    </div>
    {% endif %}
```
Here, we check if there are any messages. If there is not, we don't display anything.\
If there is, we use the css class for messages (found in the static/css/styles.css file) and loop over the messages that we have. We then check if the message tag, such as error, matches with another css class that changes the color. We then use the `{{ message }}` block to display the message text, then we close the inner div, close the for loop, and close the outer div, before closing the if statement.
Other than the messages, the management-dash html is simple. In the body, we first display the name of the form, followed by two links, enclosed in a div. Each button has its own css class, `management-container` that is used to create the hover effect we see on the html page. We then use an html `<a>` tag to enclose the link. We use the href tag to link to the page that button should link to. For example, we'll use the first button on the page, the approve/deny requests for the absence request form.

```html
<div class="management-container">
        <a href="/requests/AbsenceRequest" class="card-link" id="absence-request-approval-page">
            <div class="card">
                <h2>Approve/Deny Requests</h2>
            </div>
        </a>
```
The card link class is used for further styling. More can be found in the static/css/styles.css file. The id is important, as our cucumber front end tests use this to actually click on the link. Without it, the button is not given an id, and the test will fail. Inside of the <a> tag, we have a card class, where we then show the text to Approve/Deny requests. If we have another button, we place it below. If not, we use a <br> tag to include a line break.\
This is the same process for each form, however the link changes to match the name of the form, in camel case, with the spaces removed.\
The button for modifying workflows is locked behind admins. In order to make sure only admin users can see the links to these pages, we use a django template language line:
```
{% if current_user.role == "admin" %}

```
This simply checks if the current user has the admin role. Other than being closed by an `{% endif %}` tag, the html is similar, but it does also have a changed link. The link to modify any workflow for a form follows the format:\
`modify-workflow/Form Name`\
The form name is the name of the form, with any spaces, and both letter capitalized. This must match the form_name field in the workflow model you are trying to edit.\
At the very bottom of the file, there is a link to the employee onboarding page. This follows the same format as all other buttons on this page, except that both HR and admin users can see this card. The card's link is also different, being simply `/onboard`
The entire onboarding button looks like:
``` html
<h2>Onboard Employee</h2>
        <div class="management-container">
            {% if current_user.role == "hr" or current_user.role == "admin"%}
                <a href="/onboard" class="card-link" id="onboard">
                    <div class="card">
                        <h2>Onboard Employee</h2>
                    </div>
                </a>
            {% endif %}
        </div>
```

### modify-workflows.html
The other template in the workflows folder is the modify-workflows.html file. This html file gets multiple variables passed in from the view. These include:
* form_name\
The human readable name of the form, spaces included.
* forms\
The state of one of the embedded forms on the page.
* steps\
The steps, listed as a string, for the workflow.
* step_num\
The steps, indexed at 1, so that we can display that to the user.\
This page uses multiple embedded html forms, with each step of the workflow being it's own form. We set up an html form like usual, and then use django's template language to iterate over forms, steps, and step_num. 
```html
{% for form, step, step_num in form_steps %}
```
Then we use a div called workflows grid, in order to lay it out in a specific pattern. Then, a select tag is used in order to let the user select a new step from a dropdown. Then, in a "row" next to the select, we have a form_index submit (which is used to track the index) and two action buttons, for add and remove. The add button is wrapped in an if statement, making sure it does not appear on the first form. This is so we cannot remove the only step in a workflow. These then pass an action to the view when the submit button at the bottom of the page is selected. We then iterate over the amount of steps for each of the forms we need.

### Django Template Language
To learn more about Django's template language go to:
[Django Documentation](https://docs.djangoproject.com/en/4.2/ref/templates/language/)
## Tests
Workflow's model and view tests are located under the testing file for workflows (workflows/tests). There's multiple tests in here for the views and the models that are implemented in workflows. These are:\
* test_workflow_creation_with_valid_data
* test_workflow_creation_with_missing_form_name
* test_workflow_creation_with_missing_step
* test_modifyWorkflow_form
* test_index_kiosk
* test_index_manager
* test_save_changes_get
* test_save_changes_steps_success
* test_modify_workflows_get
* test_modify_workflows_post_add
* test_modify_workflows_post_remove
* test_modify_workflows_post_remove_first_step
* test_modify_workflows_post_save
* test_modify_workflows_invalid_action
All of these tests do what the name says. They can be run by running `pytest workflows/tests/test_workflow.py` or by running all tests using the `pytest` command.
## __init__.py
This file only exists in case a developer would like to run certain code segments when the workflows app is imported. For now, the __init__.py file is empty, but cannot be deleted without causing problems.
## admin.py
Admin.py is empty, but is required for django to properly load the app. It can be used in order to display the database to an admin user on the built-in admin dashboard. This is not currently in use for this release, and was left in in order to ensure compatibility with an older release, that did use it.
## apps.py
This is where Django stores the default information for the app. It has one function, WorkflowsConfig, which is generated by Django by default. It is highly recommended that you do not edit this file without knowing exactly what you are doing, as breaking it can cause major issues when importing this app to other apps.
## forms.py
Django can leverage forms, which take specific inputs from html, does some logic to them, and then saves them as a model. The workflows app has only one form, found under the workflows/forms.py. This form is the same one used to modify the workflow in the html. We first have the choices field, which is meant to display the roles that a user can select when interacting with the form. These are the roles for the steps. These are:
* manager
* hr
* admin
These 3 are then used when selecting from the dropdown menu in the modify-workflows.html file.
We then have the new_item field, which is where the item that we read in from the html is stored, before we save it to the model. We also have the action field, which is if the user selects the add or remove button. This information is passed to the view.
### __init___
This init is used when the form is created, to store the index, and check if the new value is actually different than the current one. This implementation was never fully implemented.

## Models.py
For the workflows app, we only have one model, Workflow.
```python
class Workflow(models.Model):
    """Model representing a workflow. Steps is meant to be a list of strings, where each string corresponds to a role.
    form_name is a string with the name of the form that the workflow correlates to."""

    steps = models.JSONField(default=list, blank=False, null=False)
    form_name = models.CharField(max_length=20, blank=False, null=False)
    created_at = models.DateTimeField(auto_now_add=True, null=True)
```
It inherits from Django's base model class, and has 3 fields. Steps, which is a JSON field, which is expected to be a list by default. This is a list of all the steps that the workflow currently has. This field cannot be blank or null. Form_name is the name of the form, which is a string that is the name of the form the workflow is tied to, with the first letter capitalized and a space between any words. It has a max length of 20 characters. This field cannot be blank or null. Lastly, there is created at, which is the time the form was created at. This is used by forms to check what the most recent saved workflow is, and so that we can keep a form on that workflow. The auto_add_now tag means it is added on workflow creation, and can be null. This can be null in case, for whatever reason, we cannot grab the date.

## views.py
There are 3 views in views.py. These are:
* index
* modify_workflows
* save_changes

### index
#### Input:
Index takes in a get request. 
#### Output:
Index either returns the render request for the manager dashboard, along with the current user, or redirects you to home. The view redirects you to home if you attempt to navigate to the page as a kiosk, and all other roles will be shown the page.
#### Logic:
We just check if the current user's role matches either a manager, hr, or admin role. We do this by using the current_user.role. If it doesn't match any of these, we redirect
### modify_workflows
#### Input:
The request from the browser, as well as the name of the form. This is from the url arguments, outlined in the urls.py file.
#### Output:
There are 3 options. When an action button is pressed by the user, it returns a redirect to itself. If there's been no modifications made, then it returns a request with forms, workflows.step, and the index of each step. This is what the html file reads in the for loop with 3 variables. Otherwise, if the current user does not match an admin, we return a redirect to the home page.
#### Logic:
Firstly, we filter the workflows with the form name and the created at date, in order to get the most recent version of that workflow. Then, we check if it's a post request. If it is, we wait to see if any of the action buttons were pressed (add, remove, or submit). In the case of add or remove, we split on the name of the action along an underscore, which gets us the index of the action. We then take that, insert the new step, and save it, before outputting a message to the user that we have added a step.\
Removal works in the same way, except rather than adding a step, we pop one out, and give it to the user.\
If we get the save_changes action, it means the big "Save Changes" button on the html has been pressed. If that is the case, we get all of the items in the dropdown menu, match them to the updated steps, and save the workflow. Then, we output a success message.
Finally, if it is a get request, we zip all of the information we have on the form into one list. These are forms, the step of each index on the workflow, and the index of each step. Then, we pass that with the form name to the html to display it to the user.
### save_changes
**NOTE: Due to some modification to the workflows editing form, we now save this directly when we press save changes. This means this view is no longer used. However, it was decided to leave it in as we felt it would be useful if a developer wanted to do anything more complicated with the modify_workflows function. There are also tests for it, to ensure it still would work with minimum modification**
#### Input:
Input takes the html request from the browser, as well as the form name.
#### Output:
Either a redirect to the management page if you save changes, or a redirect to the home page if you are not supposed to be there.
#### Logic:
This function was meant to be used to only save if, for a specific key, when you hit the save button, it was different than the information already in the model. If the steps have been changed, then we save it. This implementation would need to be modified significantly to work with the current iteration of modify_workflows.
