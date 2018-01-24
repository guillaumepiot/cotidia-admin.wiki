Generate model management can be used to create the boilerplate code for managing the model.

## What it does

It generates:
 - `app_label/views/admin/model_name.py`
 - `app_label/forms/admin/model_name.py`
 - `app_label/urls/admin/model_name.py`
 - `app_label/tests/admin/test_model_name.py`
 - Snippets for including urls
 - Snippets for including the model into the admin menu

Correctly naming all of the created classes and methods, and filling in the models fields. The  aim of this is to save time when a new model is added.

## What it doesn't do

The model generation code is not smart. There is no guarantee the code generated will be work. The code names and creates the above files by putting the model name, app label and fields into a static template. It does not insert code into existing files (that is what the snippets are created for) and it does not replace a pre-existing file.

The generation aims to be overly verbose when it comes to adding fields, as it is quicker to delete lines than write them. The exception to this is non-editable fields such as uuids, created and deleted field. This is due to the fact that in testing, including these lead to far more time fixing errors with these than was saved by including them.

There is currently very limited support for verbose_name and verbose_name_plural. The fields are passed to the context, but the tags have not been used in all of the relevant places see issue #44

## Usage
To use this management command you must have cotidia admin installed on the project with a version after commit 94ad7a17c09e6c0c9156dfa4801045e5435b1e2a

When you have the correct version of the admin installed you can run the command using:  
```bash
$ python manage.py generatemodelmanagement
```
You will then be prompted to enter the app_label and model_name of the model you wish to generate code for:

```bash
$ python manage.py generatemodelmanagement
Please enter the app label: someapp                                                                                                                                                                                  Please enter the model name: somemodel
```

The app_label is case sensitive the model name is not.
```bash

$ python manage.py generatemodelmanagement
Please enter the app label: someapp                                                                                                                                                                                  Please enter the model name: somemodel

# Files that are not generated are displayed here
Skipping someapp/tests/admin/test_somemodel.py as file already exists 

=========
Snippets
=========
# These snippets can be pasted into the relevant places
===============================================
URL snippet: someapp/urls/admin/somemodel.py
===============================================
url( r'^somemodel/',
    include('someapp.urls.admin.somemodel'),
),



================================
Menu snippet: someapp/menu.py
================================
{
    "text": "some model",
    "icon": "warning",
    "url": reverse("someapp-admin:somemodel-list"),
    "permissions": ["someapp.add_somemodel",
                    "someapp.change_somemodel"],
},
```

## Adding new templates
In the management command there is a list of templates to render and a list of snippets.
To add a new template, place the file in `cotidia/admin/templates/generation/` for file templates and `cotidia/admin/templates/generation/snippets` for snippets then add the file to the list in the management command:
```python
 structure = [
            {
                "path": os.path.join(
                    app_label,
                    'views',
                    'admin',
                    model_name.lower()+".py"
                ),
                "template": "generation/views.py"
            },
]

```
Path is the path the file should be rendered to, template is the the template to be rendered

##Adding snippets
Snippets are short sections of code that must be inserted into other files. These are not inserted into existing file to maintain the saftey of the command (the code may generate non-working code, but will not destroy existing code)

The format of the snippets is:
```python
snippets = [
    {
        'snippet_name': "URL snippet: %s/urls/admin/%s.py" %
        (app_label, model_name.lower()),
        'template': "generation/snippets/url_snippet.py"
    },
]
```

Templates are currently made using django-template syntax, in the future it may be worth moving over to jinja2 templates as the syntax is similar but there are more controls for whitespace.