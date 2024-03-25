# Style Guide

### Pre-Commit Pipeline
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

To run all of these in pycharm:
```
poetry run pre-commit run --all-files
```

### Coding Guidelines
* Opening brackets go on same line as last statement
```
    if (condition) {
        stuff;
    }
```
* A space between keywords and parenthesis for: `if`, `else`, `while`, `switch`, `catch`, `function`

### Commits
ALL Commits must follow this template:

```
Prefix: Commit Stub
Commit message
```

BUG: - Fix for runtime crash or incorrect result

COMP: - Compiler error or warning fix

DOC: - Documentation change 

ENH: - Improvement on current functionality

PERF: - Performance improvement

STYLE: - No logic impact (indentation, comments)

WIP: - Work In Progress not ready for merge

RM: - Removing files/ dead code

ADD: - Adding New functionality
     
### New HTML pages that use common header
```html
{% extends "base.html" %}

{% block title %}***PAGE NAME*** - Magna{% endblock %}

{% load static %}

{% block content %}
***PAGE CONTENT***
{% endblock %}
```