# Export views

## Use the generic export view

First, we need to make sure that the generic admin urls are included in our project:

```python
urlpatterns = [
    path(
        'admin/generic/',
        include('cotidia.admin.urls.admin', namespace="generic-admin")
    ),
]
```

Then, we can generate our generic url using the *model name* and *app label*.

```html
{% url 'generic-admin:export-csv' app_label model_name %}
{% url 'generic-admin:export-pdf' app_label model_name %}
```

## Create a custom export view

In your project urls, create a new rule using the `AdminGenericExportView` class:

```python
path(
    'export/csv',
    AdminGenericExportView.as_view(),
    {
        'model': "callsheet",
        'app_label': "callsheet",
        'serializer_class': FinanceCallsheetBillingSerializer,
        'format': 'csv',
    },
    name='billing-export-csv'
),
```

You can override the following attributes:

- `model`: the model name
- `app_label`: the app name
- `serializer_class`: the serializer to render the data, by default it uses the one associated with the model
- `format`: which format to output as