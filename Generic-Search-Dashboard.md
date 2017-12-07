## Config

### Config spec

- `authToken`: The currently-authenticated user's authorisation token to be sent with API requests as the bearer token.
- `endpoint`: search URL API endpoint. This needs to include anything that will uniquely identify
- `detailURL`: A prototype URL that is used to generate the actual URL that clicking on a row will take the user to. If this is not specified or is `null`, the rows are not clickable. Otherwise it is in the following form `"/path/to/detail-page/:field"` where any dynamic parts of the URL are specified as 'tag' syntax with a colon followed by the field name to lookup on the final item. Example: `/admin/person/:uuid` will create the URL by replacing `:uuid` with the result item's `uuid` field.
  the entity being searched (e.g. `?model=investor`)
- `defaultColumns`: an array (list) of the columns that should always show/show by default. Each
  entry should be the 'internal' identifier of the column (i.e. the keys of the columns array) in
  the correct order.
- `columns`: an object (dict) of all available columns with configuration options for each. The key
  for each entry is the 'internal' identifier, which will be the field in the results JSON that we
  use to read the value, and the GET parameter we use to perform any filtering/ordering.
    - `label`: The human-readable label for the column.
    - `display`: How the field's value should be displayed. Possible values:
        - `verbatim`: The value as sent in the JSON results should be output as-is.
        - `date`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and
          output as a date.
        - `datetime`: The value in the results JSON should be parsed as an ISO 8601 date/datetime
          and output as a datetime.
        - `boolean`: The value of this field in the results JSON is either `true` or `false`, and
          should be displayed as a green tick or red cross respectively.
    - `filter`: The type of filter this column uses. Possible values:
        - `text`: This is a simple 'icontains'-style text lookup.
        - `choice`: The user can pick from a defined list of options (see `options` below).
        - `boolean`: The user can select from "Yes" and "No" (or both), but the value will be passed into the search query as `"1"` and `"0"` respectively.
        - Will not yet be handled by the frontend:
            - `number`: This is a numeric filter and will pass its value into the search query in one of four formats, mimicking Python slice syntax:
                - `"n"` exactly `n`
                - `"m:n"` between `m` and `n`
                - `":n"` less than `n` (inclusive)
                - `"n:"` greater than `n` (inclusive)
            - `date`: This is a filter where a date picker will be presented to the user allowing them to choose a specific date or a date range. The filter's value will be passed into the search query in the same four (slice-like) formats as for numeric filters, and the dates will be formatted in ISO 8601 `YYYY-MM-DD` format:
                - `"d"` exactly the date `d`
                - `"d1:d2"` between `d1` and `d2`
                - `":d"` which means before `d` 
                - `"d:"` which means after `d`
    - `options`: An array (list) of key-value pairs of options for this field if it is a
      `choice`-type filter. Each entry in the array should be an object (dict) with `value` and `label` keys.

It is possible that we will need to extend the above spec to include minimum and maximum values allowable for number and date filters (and step for number filters). As such, we may introduce a key that handles all filter options, rather than having the filter options on the main config object for a column.

## Example JS config

```js
{
    authToken: '184a578daa474379a5a8e86ba553f879',
    endpoint: '/api/search',
    detailURL: '/admin/person/list/:id',
    defaultColumns: ['name', 'email'],
    columns: {
        name: {
            label: 'Name',
            display: 'verbatim',
            filter: 'text',
        },
        email: {
            label: 'Email',
            display: 'verbatim',
            filter: 'text',
        },
        type: {
            label: 'Type',
            display: 'verbatim',
            filter: 'choice',
            options: [
                {
                    value: 'unsubscribed',
                    label: 'Unsubscribed',
                },
                {
                    value: 'removed',
                    label: 'Removed',
                },
            ],
        },
        enabled: {
            label: 'Enabled',
            display: 'boolean',
            filter: 'boolean',
        },
    },
}
```

## Search query

The query that is sent when a user performs a search will made up as follows:

- `config.endpoint` will be used as the basis for the URL to be queried
- Query string:
    - Anything already passed in the `config.endpoint`. See the config spec for examples of why the
      endpoint may already contain query string parameters, but the URL may also contain any
      pagination parameters (see the results spec below).
    - `_q`: If a search is being performed in the top search bar, its value will be passed in
      this field.
    - `_order`: The field on which the results should be ordered. If the field is preceded by `-`
      the ordering should be performed in a descending manner. Examples:
        - `_order=name`: Sort by the `name` field ascending.
        - `_order=-age`: Sort by the `age` field descending.
    - An entry for each filter that is active, with a value that corresponds to the filter's value.
      If the field is being filtered to multiple values, the filter key will appear multiple
      times, e.g. `&type=unsubscribed&type=removed` for all items where the `type` field is either
      `"unsubscribed"` or `"removed"`.

### Example search query

    /api/search?content_type_id=89&_q=type+here&_order=-age&name=alex&type=unsubscribed&type=removed&enabled=1
    \____________________________/\___________/\__________/\________/\_____________________________/\________/
       The endpoint as specified    Generic       Order    name field     type field is either        enabled
             in the config           query       by age     contains    "unsubscribed" or "removed"   field is
                                               descending    "alex"                                     true

## Results JSON

The results JSON should return the following structure:

- `results`: A list of items that match the filters/ordering for the current page. The items should
  be JSON objects with all fields that are defined in the initial search config's `columns` object,
  and named exactly the same.
- `count`: The total number of results that match the filters.
- `next`: The full URL to the next page for this exact search or `null`.
- `previous`: The full URL to the previous page for this exact search or `null`.

### Example results JSON

```json
{
    "count": 100,
    "next": "http://example.com/api/search?content_type_id=89&_q=some+search&_order=-age&email=cotidia&enabled=1&offset=5",
    "previous": null,
    "results": [
        {
            "name": "Gavin Filmer",
            "email": "gavin.filmer@cotidia.com",
            "age": 34,
            "enabled": true
        },
        {
            "name": "Alex Russell",
            "email": "alex.russell@cotidia.com",
            "age": 32,
            "enabled": true
        }
    ]
}
```


## Including in the project

To include the generic admin dashboard in a project, you must include the following url groups:

```
url(
    r'some-url-for-generic-admin',
    include('cotidia.admin.urls.admin', namespace="generic-admin")
),
url(
    r'some-url-for-generic-api',
    include('cotidia.admin.urls.api', namespace="generic-api")
),
```
You will also need to ensure you have the up to date admin installed. Once you have included the URLS you will be able to access the dynamic admin search at `/your/defined/url/list-object/:content_type_id`

## Custom serializers
### Using a custom serializer
To use a custom serializer for a model, you must point to it like this:

```python
class __meta__:
    def serializer():
        from cotidia.admin.tests.serializers import GenericRecordSerializer
        return GenericRecordSerializer
````

There are two things to note here:
 - The import is inside a function (with no arguments). This is to prevent circular import exceptions due to `ModelSerializers` needing to import the model themselves
- This option is defined in the `__meta__` class, not the django `Meta` class. This is because the django Meta class cannot have arbitrary fields added to it.

### Customizing serializer fields

You can override any of the default data about a field like so:

```python
class SomeSerializer(serializers.ModelSerializer)
    class Meta:
        model = SomeModel

        fields = '__all__'
    class __meta__:
        field_representation = {
            "model_field": {
                "label": "label",
                "display": "verbatim",
                "filter": "text",
                }
            }
```
Where model field is the internal name of a field on `SomeModel`. Again note the use of `__meta__` not `Meta`

You can also set the default fields to be displayed on the page by adding the `default_columns` field to the `__meta__` class:
```python
class SomeSerializer(serializers.ModelSerializer)
    class Meta:
        model = SomeModel

        fields = '__all__'
    class __meta__:
        default_columns = [ "model_field1", "model_field2", "model_field3"]
```
Where the model fields are the internal field names on `SomeModel`
### Sub serializers
Sub serializers are currently being tested. To use them just add the sub serializer to the model serializer and the fields should automatically be detected. Currently the view imports sub-serializers up to 2 deep. This can be configured in cotidia.admin.utils using the `MAX_SUBSERIALIZER_DEPTH` variable there are plans to add a configuration setting for this in settings.py but this is currently not implemented. 