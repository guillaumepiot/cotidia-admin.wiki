# List view

## URLs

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

## Serialisers

### Auto definition

TODO: Auto definition

## Create an admin serializer for your model

Declare a custom serializer for your model to specify the list options (columns, filters, etc...).

```python
from django.contrib.auth.models import Group

from cotidia.admin.serializers import BaseDynamicListSerializer


class GroupAdminSerializer(BaseDynamicListSerializer):
    class Meta:
        model = Group
        exclude = ["id"]

    class SearchProvider:
        display_field = "name"
        filters = "__all__"
```

### Declare your own serializer for the model

You can declare against the model which serializer to use:

> Ensure that the model is inherited from `cotidia.core.models.BaseModel`

```python
from cotidia.core.models import BaseModel

class DeclaredSerializerModel(BaseModel):
    class SearchProvider:
        dynamic_list_serializer = 'app.serializers.DeclaredModelSerializer'
```

### Define a custom serializer in the urls

If you need to create your own serializer in another location, yo uwill need to create a custom url view for it:

```python
from django.urls import path, reverse_lazy

from cotidia.admin.views.generic import AdminGenericListView

from callsheet.serializers.finance import (
    FinanceCallsheetSerializer

urlpatterns = [
    path(
        '',
        DynamicListView.as_view(),
        {
            'model': "callsheet",
            'app_label': "callsheet",
            'serializer_class': FinanceCallsheetSerializer,
            'endpoint': reverse_lazy("callsheet-api:finance-main"),
            'template_type': 'padded'
        },
        name='finance-main'
    ),
]

```

Optional attributes are:

* `model`: the model name representation
* `app_label`: the app label representation
* `serializer_class`: the dynamic serialiser to use for this view
* `endpoint`: the url to retrieve the list results
* `template_type`: the type of template rendering (`fluid`, `padded` or `centered`)

### Sub serialisers

To display a model through a foreign field, you must use a sub-serializer. Just define the sub-serializer as you normally would in rest_framework. Any sub serializers must extend `BaseDynamicListSerializer`. While not extending this does not currently throw an exception, it may lead to unexpected behavior.

```python
from cotidia.admin.serializers import BaseDynamicListSerializer

class SomeSerializer(BaseDynamicListSerializer):
    foreign_field = OtherModelSerializer() # Other model can now be accessed by the API
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        display_field = 'name',
        filters = '__all__'
```
Fields from the model in the sub-serializer can now be displayed, or used to filter or order data in the api.

Fields are accessed using the `__` syntax of the django ORM 

## Customizing the serializer

All options are set inside the `SearchProvider` class:

```python
from cotidia.admin.serializers import BaseDynamicListSerializer
class SomeSerializer(BaseDynamicListSerializer):
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        display_field = 'id'
```

## Data settings

### `default_order_by`

- Type: `string`

Set which column we should use to order the list if no order information is passed.

E.g.: `default_order_by = 'start_date'`

### `ignore_stored_config`

-Type: `boolean`

If this set it to True, then no filters will be stored in the app_data this is useful for when you do not want the filters to be carried over to the next view (ie using a default filter in the url)

### `display_field`

- Type: `string`

This is the field that is used to display the serializer if the serializer is used as a sub serializer with `many=True`.

While technically an optional attribute, if this is ommitted and the serializer is included as a sub serializer with `many=True` an `AttributeError` will be thrown.

E.g.: `display_field = 'job_number'`

### `filters` or `exclude_filters`

Filters is either '__all__' or a list of filters that can be filtered.
Exclude_filters is a list of filters that should not be filtered.
Filters are auto-generated.

### `override_filters`

A dictionary of filters that should be overriden and the filter object to replace it with:

```python
class SearchProvider:
    override_filters = {
        "field": ContainsFilter(field_name="filter", label="A filter", choices=[{"value":"foo", "label":"bar"}]),
    }
```

A list of filters can be found [here](dynamic-list-view-filters)

### `general_query_fields`

A list of fields to be query against for the general search.

Example:

```python
class SearchProvider:
        general_query_fields = ["name"]
```

### `field_representation`

A field representation is a way of specifying various properties about how a field is displayed in the dynamic admin. A default field representation is generated but may be overriden in the search provider.

```python
class SearchProvider:
    field_representation = {
        'field_name': {
            # The label at the top of the table
            'label': 'How the field should be labelled'

            # How the field should be displayed
            # options: 
            #     verbatim, currency:[code](e.g. currency:GBP or currency:USD)
            #     date, datetime, boolean, link, link:tel, link:mailto, raw
            #     label, label:[type], file:[endpoint]:[extra_data], function
            # For more specific details (especially for file):
            # https://code.cotidia.com/cotidia/admin/wikis/Dynamic-List-JS-Spec
            'display': 'function'

            # If the display is "function" you must specify the template the js 
            # function is defined in
            'function_template': 'some/path/to/js/template.js'
            
            # Specifies which aggregate to use at the bottom - if missing none
            # is used. Options: 
            #     sum, avg
            "footer": "sum",

            # This is for calculated fields to allow sensible ordering
            'ordering_fields': ['first_name', 'last_name'],

            # Is the field editable
            'editable': True

            # The api endpoint to use for updating the value
            'editEndpoint': reverse('some-url')

            # The template that defines what js function should be called
            # when the field is updated
            'after_edit_function_template': 'some/js/file.js'
        }
    }
```

### Field representation options

- `label`: The human-readable label for the column.
- `display`: How the field's value should be displayed.
    Possible values:
    - `verbatim`: The value as sent in the JSON results should be output as-is.
    - `currency:[code]`: The value should be formatted as if it were a currency amount. `code` should be a valid currency code (e.g. `currency:GBP` or `currency:USD`) and is not optional.
    - `date`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a date.
    - `datetime`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a datetime.
    - `boolean`: 
    - `link`: Output the value as a link
        - `link:tel`: As above but make it a `tel:` link
        - `link:mailto`: As above but make it a `mailto:` link
    - `raw`: Take the value of the column and output it directly (i.e. as raw HTML - please use sparingly!)
    - `label`: Output the value wrapped in a `span.label`
        - `label:[type]`: As above but also add a label sub-class, e.g. `label:primary` is `span.label.label--primary`
    @@TODO
    - `file:[endpoint]:[extra_data]`: Display a file view/upload/replace widget.
        `endpoint` is the URL to which an uploaded file should be POSTed. This URL can have a polaceholder in the form `:uuid` which will be replaced with the row's `uuid` field.
        `extra_data` is an object that allows for passing extra data to the upload script (e.g. `{ public: true }`)
        It is worth noting that neither of these configuration points are likely to be achievable in the string style syntax. Therefore, to specify `endpoint` with the `:uuid` placeholder, or to specify `extra_data` at all, the array syntax must be used.
    - A `function`: Use the passed function to render the value for the given column for each row. If this value is used you must also include a function_template that contains the  definition of the js function.
- `orderable`: Whether or not the column is orderable. By default all columns are orderable, so this only need to be specified if you wish to turn ordering off by setting it to `false`. (Note that ordering is also disabled if `categoriseBy` is set, see that option for more details.)
- `ordering_fields`: a list of field to order by when we sort the column. E.g.: `['first_name', 'last_name']`
- `listHandling`: How the UI should treat a list if it is returned in the results. This is an object with the following shape:
    - `style`: One of `'string'` or `'element'`
    - `value`: If style is 'string', it is the string with which to separate list items (e.g. `', '`), if style is 'element' it is the HTML element to use to wrap each list item (e.g. `'div'` or `'p'`).
    - `props`: If style is 'element' you can also specify props to add to the HTML element wrapper (e.g. `{ className: 'something-here' }`)
- `editable`: Whether the field is editable directly from the listing. If this is set to `true`, `editEndpoint` must be provided (see below).
- `editEndpoint`: The endpoint to send a `PATCH` call to with the field that changed when an edit is saved. Notes:
    - As mentioned, the HTTP verb used will be `PATCH`. The content type will be `multipart/form-data` (not JSON). It will contain only a single key-value pair, the column/field being edited.
    - The current search result will automatically be refreshed if this returns a `2xx` response. Any other response is deemed to be failure, and is not currently handled (i.e. there is no validation).
    - This field can be provided with a `:uuid` placeholder as other endpoints, which is how the endpoint will know which row is being edited. However, unlike the other endpoint configuration keys, *only* `uuid` is supported currently.
- `after_edit_function_template`: The tempalte directory for the function that should run after a value has been updated
- `footer`: The string representing the aggregate function that should be used for the footer bar. Options:
    - `avg`
    - `sum`

## UI settings


### `default_columns`

- Type: `list` of `string`

This is the default list of columns to be displayed on the page. The order they are listed dictates the order they will be displayed.

E.g.: `default_columns = ['job_number', 'job_date']`

### `columns`

Group the columns that we want to be available for the user to pick from.

- Type: `list` of `dict`

E.g.

```python
    class SearchProvider:
        columns = [
            {
                "label": "Lender",
                "columns": [
                    'lender',
                    'lender__company'
                ]
            },
            {
                "label": "Profile",
                "columns": [
                    'profile',
                    'profile__user__email',
                    'profile__mobile_number',
                    'profile__phone_number'
                ]
            }
        ]
```

### `list_fields`

- Type: `dict`

This is a way to define how the "list" view mode of the search dashboard should work. It can either be not specified or `None`, or can be a dict with the following shape:

E.g:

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

### `list_handling`

How the UI should treat a list if it is returned in the results. This config will be used if none is present on any column with a list, and the default is to separate by the string `', '`. This is an object with the following shape:

- Type: `dict`

Options:

- `style`: One of `'string'` or `'element'`
- `value`: If style is 'string', it is the string with which to separate list items (e.g. `', '`), if style is 'element' it is the HTML element to use to wrap each list item (e.g. `'div'` or `'p'`).
- `props`: If style is 'element' you can also specify props to add to the HTML element wrapper (e.g. `{ className: 'something-here' }`)

E.g.:

```python
list_handling = {
    'style': 'element',
    'value': 'div',
    'props': {
        'className': 'primary'
    }
}
```

### Defining custom filters

To declare a custom filter you must include it in the `filters` key and then define the type of filter in the overrides section. If it is not in the override filters section it will break.

```python

```

> You will then need to add this filter to the toolbar or sidebar filters:
> ```python
toolbar_filters = [
    'exclude_z_jobs',
],
sidebar_filters = [
    'exclude_z_jobs',
]
```

### `toolbar_filters`

Declare which filters should appear in the toolbar.

- Type: `list`

E.g.:

```python
toolbar_filters = [
    'exclude_z_jobs',
]
```

### `sidebar_filters`

Declare which filters should appear in the sidebar.

- Type: `list`

E.g.:

```python
sidebar_filters = [
    'exclude_z_jobs',
]
```

### `primary_color`

Declare the base color to use in the UI (date picker for example).

- Type: `hexcode`

E.g.:

```python
primary_color = '#d50000'
```

### `date_format`

A formatting string (see [`moment`'s docs](https://momentjs.com/docs/#/displaying/)) that is used to format anything that is considered to be a date. Default `'D MMM YYYY'`.

- Type: `string`

E.g.:

```python
date_format = 'D MMM YYYY'
```

### `datetime_format`

A formatting string (see [`moment`'s docs](https://momentjs.com/docs/#/displaying/)) that is used to format anything that is considered to be a datetime. Default `'D MMM YYYY @ HH:mm'`

- Type: `string`

E.g.:

```python
date_format = 'D MMM YYYY @ HH:mm'
```

### `columns_configurable`

Whether columns should be configurable (i.e. the "show columns" button with the modal and checkboxes to turn them on and off). Default `True`.

- Type: `boolean`

E.g.:

```python
columns_configurable = False
```

### `categorise_by`

An object that, if specified, will enable categorisation of the search results. The search results are categorised by a specific column/field and the categorisation is done naïvely in order.

Ordering is disabled in the UI for all columns, however the `defaultOrderBy` setting will still take effect, and should be used to set a sensible ordering column that complements the `categoriseBy` setting.
Categorisation of the search results only works in `table` mode.

- Type: `dict`

Options:

- `column`: The field/column on the result item to use as the value to track for changes
- `display`: How to format that value for display. Specified in the exact same format as column config's `display` property.

```python
categorise_by = {
    'column': 'job_date',
    'display': 'date'
}
```

### `detail_url_field`

By default, the item detail url is outputted as the `_detail_url` key, which is automatically generated from the base model `get_admin_detail_url()` method.

If you wish to specify a custom detail url key and value, you can add a custom `SerializerMethodField` field and a custom field name (e.g. `my_detail_url`).

Example:

```python
from cotidia.admin.serializers import AdminModelSerializer

class MyAdminSerializer(AdminModelSerializer):
    my_detail_url = serializers.SerializerMethodField()
    
    def get_my_detail_url(self, obj):
        if obj.get_invoice():
            return obj.get_invoice().get_absolute_url()
        else:
            return 'invoice-not-submitted'
    
    class SearchProvider:
        detail_url_field = 'my_detail_url`
```

> **Please beware that you custom method must starts with `get_` followed by the field name `my_detail_url` for it to work automatically.**

### `sidebar_starts_shown`

Wether to show the filter sidebar by default. Default to `False`.

- Type: `boolean`

### `title`

The title to show in the header. If not supplied, defaults to the verbose plural name of the model, which is fine in most cases.

- Type: `string`

### `global_actions`

A list of actions to include in the footer bar. These actions are not batch actions (i.e. don't rely on selections being made) but are 'global' actions that can be performed at any time. Because these actions are supposed to be related to the current search query, however, the action function is passed the filter dict and query string for the current search. The action function can, however, do what it wants with that information.

Each action is a dict with the following keys:

- `action` - A string representing a unique identifier for the action (recommended to be slug style, e.g. `'export-as-csv'`)
- `label` - A string that is the text to be output on the button for the action (e.g. `'Download CSV'`)
- `icon` - An optional string that, if specified, will make a Font Awesome icon be displayed with the button (e.g. `'file-excel'`)
- `classes` - An optional string that will be added to the `btn`'s classlist if provided.
- `function_template` - A string that points to a template to render in order to get the JS code for the action. Used in a similar way to `function_template` in a `field_representation` field, when its `display` is set to `'function'`. See the [JS doc](Dynamic-List-JS-Spec) for how the function is called.

```python
global_actions = [
    {
        'action': 'export-as-csv',
        'label': 'CSV',
        'icon': 'file-excel',
        'classes': 'btn--create',
        'function_template': 'admin/callsheet/finance/js/finance-export-as-csv.js'
    }
]
```

Example function template:

```javascript
function (data, queryString) {
  window.open("{% url 'callsheet-admin:finance-export-csv' %}" + queryString)
}
```

> A function that returns a URL. The function takes the data object and the current filter setup as a query string. Using the query string is useful to reload the data with the same parameters in another view.

### `ignore_stored_config`

Instruct the dynamic list module to ignore currently stored config in local storage. Essentially reset to its original state.

- `type`: boolean. Default: `False`

### `table_striped`

Add the `table--striped` class to the table and highlight every other row.

- `type`: boolean. Default: `False`

### `week_day_start`

Define the first day of the week used in the inline editor datepicker.

- `type`: integer. Default: `1`

Options:

- `0` Sunday
- `1` Monday
- `2` Tuesday
- `3` Wednesday
- `4` Thursday
- `5` Friday
- `6` Saturday
- `7` Sunday

### `allowed_results_modes`

List the type of display we want to allow.

Available modes are:

- table
- list
- map


Example:

```python
allowed_results_modes = ["table", "list", "map"]
```

Example with map:

```python
allowed_results_modes = ["table", "list", "map"]
        default_results_mode = "list"
        list_fields = {
            "left": {"top": "name", "bottom": "address"},
            "right": {"top": "dob", "bottom": ""},
        }
        default_per_page = 10000  # Show "most" results on the map
        map_configuration = {
            "defaultCoords": [
                {"lat": 57.3165865, "lng": -13.4594233},
                {"lat": 50.3232307, "lng": 5.0124407},
            ],
            "marker": {
                "labelField": "name",
                "foregroundField": "marker_foreground_color",
                "backgroundField": "marker_background_color",
            },
        }
```

### `default_results_mode`

Which display to show by default.

```python
default_results_mode = "list"
```

### `default_results_mode`

Which field to display on each list item corner.

```python
        list_fields = {
            "left": {"top": "name", "bottom": "tags"},
            "right": {"top": "latest_job_verbal", "bottom": "jobs_link"},
        }
```

## Custom methods

### `get_queryset`

By default, the serializer view will return all record. If you wish to provide your own custom queryset, you can declare your own `get_queryset` method.

E.g.:

```python
class __SearchProvider__:
    @staticmethod
    def get_queryset():
        return CallSheet.objects.filter(invoice_status='PAID')
```

> Please note that it must be a queryset of the same model as specified in the serializer's meta class.
