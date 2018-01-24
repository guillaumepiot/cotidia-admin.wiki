Generate model management can be used to create the boilerplate code for managing the model.

## What it does

It generates:
 - `app_label/views/admin/model_name.py'
 - `app_label/forms/admin/model_name.py'
 - `app_label/urls/admin/model_name.py'
 - `app_label/tests/admin/test_model_name.py'
 - Snippets for including urls
 - Snippets for including the model into the admin menu

Correctly naming all of the created classes and methods, and filling in the models fields. The  aim of this is to save time when a new model is added.

## What it doesn't do

The model generation code is not smart. There is no guarantee the code generated will be work. The code names and creates the above files by putting the model name, app label and fields into a static template. It does not insert code into existing files (that is what the snippets are created for) and it does not replace a pre-existing file.

The generation aims to be overly verbose when it comes to adding fields, as it is quicker to delete lines than write them. The exception to this is non-editable fields such as uuids, created and deleted field. This is due to the fact that in testing, including these lead to far more time fixing errors with these than was saved by including them.

## Usage
To use this management command you must have cotidia admin installed on the project with a version after commit 94ad7a17c09e6c0c9156dfa4801045e5435b1e2a

When you have the correct version of the admin installed you can run the command using:  
```bash
$ python manage.py generatemodelmanagement
```
You will then be prompted to enter the app_label and model_name of the model you wish to generate code for:

```bash
$ python manage.py generatemodelmanagement
Please enter the app label: some_app                                                                                                                                                                                  Please enter the model name: somemodel
```

The app_label is case sensitive the model name is not.
```bash

$ python manage.py generatemodelmanagement
Please enter the app label: some_app                                                                                                                                                                                  Please enter the model name: somemodel

Skipping myfarewell/views/admin/testmodel.py as file already exists
Skipping myfarewell/forms/admin/testmodel.py as file already exists
Skipping myfarewell/tests/admin/test_testmodel.py as file already exists
Skipping myfarewell/urls/admin/testmodel.py as file already exists

=========
Snippets
=========

===============================================
URL snippet: myfarewell/urls/admin/testmodel.py
===============================================
url( r'^testmodel/',
    include('myfarewell.urls.admin.testmodel'),
),



================================
Menu snippet: myfarewell/menu.py
================================
{
    "text": "test model",
    "icon": "warning",
    "url": reverse("myfarewell-admin:testmodel-list"),
    "permissions": ["myfarewell.add_testmodel",
                    "myfarewell.change_testmodel"],
},
```