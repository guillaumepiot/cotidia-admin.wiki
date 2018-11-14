## Pre-made filters
### Base filter
The base filter on which all other  filters are made - you will not need to use
this directly

kwargs:
- `type` <required> - how the filter should be displayed
- `field_name` <required> - the name of the filter field
- `lookup_expr` - the lookup expression to be used on the field (ie
  `_____icontains`)
- `query_param` - The query parameter to use for the filter
- `label` - The label used for displaying the filter
- `default_q_obj` - The q obj to use if no value is passed

### Contains filters
Display type: `text`

Checks that a field contains the value passed in is basically a base filter with
`__icontains` in the `lookup_expr` by default


### Exact filters
Display type: `text`

Checks that a field matches the value passed in exactly is basically a base filter with
`__iexact` in the `lookup_expr` by default

### Comparable Filter
The base filter that requires any data ranges it has a specialised `parse_value`
function that gets the ranges out of the url arg passed

Kwargs:
- `data_type` - A function that converts from string to the data type to be used
  for filtering
- `field_regex` - The regex to match the formatting of the data expected from
  the client (ie `(\-?[0-9]+(?:\.[0-9]+)?)` for numbers. Notice how it is
  wrapped in parenthesis

### Numeric Filter
Display type: `numeric`

A filter for filtering numeric values/ranges. Basically a comparable filter with
```python
field_regex = r'(\-?[0-9]+(?:\.[0-9]+)?)'
data_type = Decimal
```

### DateTime Filter
Display type: `date`

A filter for filtering dates/date ranges. A comparable filter with 
```python
field_regex = r'([0-9]{4}-[0-9]{2}-[0-9]{2})'
data_type = lambda self, x: datetime.datetime.strptime(x, '%Y-%m-%d').date()
```

### Toggle filter
Display type: `boolean`

The base filter for toggle filters

Kwargs:
- `true_value` - The q_obj to use if true is passed
- `false_value` - The q_obj to use if false is passed

There are also get_true_value and get_false_value that can be used for more
specialised queries

### Boolean filter
Display type: `boolean`

Builds on the toggle filter to filter on boolean DB values

### Choice filter
Display type: `choice`

The base filter for filtering by a list of options

Kwargs:
- options - A list of options in the form
  ```python
  {"label": "something", "value": "something else}`
  ```

### Foreign key filter
Display type: `choice`

Used for querying models automatically generates the options from the model's
queryset

Kwargs
- model_class - The model to generate choices for
- queryset - The queryset to use for generating choices

<One of the two kwargs is required>

### API filter
Display type: `choice`

A choice field that get's it's values from an API

Kwargs
- `endpoint` <required> - The api endpoint that returns value label pairs

### Algolia Filter
Display type: `choice`

A choice field that get's it's values from Algolia

kwargs
- `algolia_indexes` - The list of indexes to search defaults to
  `[settings.ALGOLIA_DEFAULT_INDEX]`
- `algolia_filters` - A list of filters to make sure you are getting the right
  data
- `algolia_api_key` - The search api key for algolia - defaults to
  `settings.ALGOLIA_SEARCH_API_KEY`
- `algolia_app_id` - The app_id for algolia - defaults to
  `settings.ALGOLIA["APPLICATION_ID"]`

## Developing filters - Filter lifespan:

A filter has 3 stages in it's lifespan
- Annotation
- Building q_object
- Global Filtering

## Annotation
This is the first step of each filter being applied it is used to add additional fields to the model for filtering (an example usecase of this is concating first name and last name to search the fullname)

Methods involved:

```python
def annotate(self, queryset):
    return queryset
```
This takes a queryset and expects a queryset to be returned this should be used for annotating querysets, not for filtering

## Building Q object
This directly after annotation, before the next filter is annotated.

Method lifespan:

```python
def get_q_object(self, values):
```
Gets given a list of values, and must construct a q_object to filter for all of them. Default behaviour is to `OR` each individual value together

```python
def parse_value(self, value):
```
If you do not want to change the default behaviour of ORing the q_objects for each value, and just want to change the q_object generated for each value, use this method. It gets a single value and returns a q_object

## Global filtering
This occurs after the queryset filtering it should only be used very rarely. It is for custom filtering that cannot be simply done using q_objects.
```python
def filter(self, queryset, filter_params):
```
This takes a queryset and the full ordered_dict of query_params. It expects the filtered queryset to be returned

## Using existing filter classes

Important filter classes:

### BaseFilter
Most filters are just wrappers around base filter. There are a few fields you can use to customise the base filter without any overriding any methods.

```python
class BaseFilter(object):
    field_name = None # The name of the field to filter on
    lookup_expr = "" # The suffix used to filter if required (ie. `__icontains`, `__iexact`)
    query_param = "" # The query param to be used in the URL
    field_type = "" # The type of data the filter is expecting (text, number, date, boolean)
    label = "" # How the filter should be labelled
```

```python
class ComparableFilter(BaseFilter):
    field_regex = None #The regex to detect the filter value

    def data_type(self, value): # The function to parse the filter value into the relevant class
        return value

# An example of this
class DateTimeFilter(ComparableFilter):
    field_regex = r'(\-?[0-9]+(?:\.[0-9]+)?)'
    data_type = lambda x: datetime.datetime.strptime(x, '%Y-%m-%d').date()
    type="date"
```



## Common filtering patterns

### Using existing filters
#### Filter on a different field to the display field
```python
filtering_field = serializers.CharField(source="foo.bar")

def SearchProvider:
    filters = (
        "filtering_field",
    )

    override_filters = {
        "filtering_field": filters.ContainsFilter(
            label="Filtering field",
            field_name="foo__bar",
        )
    }
```

#### Creating a choice filter using the model field style choices (tuple)
```python
'job_status': admin_filters.ChoiceFilter(
    label="Job status",
    field_name="status",
    options=[
        {"value":v, "label":l}
        for v, l in callsheet_settings.JOB_STATUS
    ]
),
```

#### Using custom queryset for foreign key filter
```python
admin_filters.ForeignKeyFilter(
    label="State",
    field_name="region",
    queryset=Region.objects.filter(country__code="US")

)
```
### Using custom filters
#### Only offer a subset of model choices

```python
class StateFilter(filters.ForeignKeyFilter):
    def get_queryset(self):
        return Region.objects.filter(country_code="US")
```

#### Default filter if there is no other filters selected
```python
class JoblistDateFilter(admin_filters.DateTimeFilter):
    def filter(self, queryset, query_params):
        # Gets all filter keys that are parsed, anything starting with _ is not
        # for filtering
        filter_keys = [key for key in query_params.keys() if not key.startswith('_')]

        # If there are not any elements
        if not filter_keys:
            
            # Do some filtering stuff
            delta = datetime.timedelta(days=settings.JOB_LIST_DATE_RANGE)
            start_date = timezone.now() - delta
            start_date = start_date.date()
            queryset = queryset.filter(date__gte=start_date)
        return queryset
```
