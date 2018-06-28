# URLs

To include the generic admin dashboard in a project, you must include the following urls to your project:

```python
url(
    r'admin/generic/',
    include('cotidia.admin.urls.admin', namespace="generic-admin")
),
url(
    r'api/generic/',
    include('cotidia.admin.urls.api', namespace="generic-api")
),
```

You will also need to ensure you have the up to date admin installed. Once you have included the URLS you will be able to access the dynamic admin search at `/your/defined/url/list-object/:call_me_hand_tone2:content_type_id`

# Serialisers

## Import from an expected location

By default, the view will try to import the serializer in `app.serializers.ModelDynamicListSerializer`.

## Declare your own serializer

If you need to create your own serializer in another location, yo uwill need to create a custom url view for it:

```python
from django.urls import path, reverse_lazy

from cotidia.admin.views.generic import AdminGenericListView

from callsheet.serializers.finance import (
    FinanceCallsheetSerializer

urlpatterns = [
    path(
        '',
        AdminGenericListView.as_view(),
        {
            'model': "callsheet",
            'app_label': "callsheet",
            'serializer_class': FinanceCallsheetSerializer,
            'endpoint': reverse_lazy("callsheet-api:finance-main"),
        },
        name='finance-main'
    ),
]

```

### Sub serialisers

To display a model through a foreign field, you must use a sub-serializer. Just define the sub-serializer as you normally would in rest_framework. Any sub serializers must extend `AdminModelSerializer`. While not extending this does not currently throw an exception, it may lead to unexpected behavior.
```python
from cotidia.admin.serializers import AdminModelSerializer
class SomeSerializer(AdminModelSerializer):
    foreign_field = OtherModelSerializer() # Other model can now be accessed by the API
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        display_field = 'name',
```
Fields from the model in the sub-serializer can now be displayed, or used to filter or order data in the api.

Fields are accessed using the `__` syntax of the django ORM 
## Customizing serializer fields

You can override any of the default data about a field like so:

```python
from cotidia.admin.serializers import AdminModelSerializer
class SomeSerializer(AdminModelSerializer):
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        display_field = 'id',
        field_representation = {
            
            'model_field': {
                'label': 'label',
                'display': 'verbatim',
                'filter': 'text', # The 
            },

        }
        default_columns = ['model_field1', 'model_field2', 'model_field3']
        list_fields = {
            "left": {
                "top": "name",
                "bottom": "type",
            },
            "right": {
                "top": "price",
            },
        }
```

Where model field is the internal name of a field on `SomeModel`.
### display_field

This is the field that is used to display the serializer if the serializer is used as a sub serializer with `many=True`.

While technically an optional attribute, if this is ommited and the serializer is included as a sub serializer with `many=True` an `AttributeError` will be thrown.

### field_representation

The options for field representation are as follows:
 - `naming_field` - Defines the attribute of the model the field
 - `label` - The text used to label the column representing the field
 - `display` - The way the field should be displayed see the API documentation for options
 - `filter` - The type of filter that should be used on the model see the API documentation for options

NOTE: Field representations are not inherited from sub-serializers. You must define field representations for sub-serializers in the top level serializer

### default_columns

This is the default list of columns to be displayed on the page. The order they are listed dictates the order they will be displayed.

### list_fields

This is a way to define how the "list" view mode of the search dashboard should work. It can either be not specified or `None`, or can be a dict with the following shape:

```python
list_fields = {
    "left": {
        "top": "[column_name]",
        "bottom": "[column_name]",
    },
    "right": {
        "top": "[column_name]",
        "bottom": "[column_name]",
    },
}
```

The column names can be any of the ones that are specified in the column config to the search dashboard, including ones that follow relationships (e.g. `company__name`).

Any of the keys can be excluded, but they must be provided in that shape. If you only want one item of detail on the left or right, just include one of `top` or `bottom` for that sub-dict. Most of the time you'll want `top` as that has better prominence 9styling-wise) when rendered on the page.