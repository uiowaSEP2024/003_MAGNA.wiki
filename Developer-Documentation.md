# Dev Doc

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

## Workflows App
A place where the documentation for the workflows app will eventually live
