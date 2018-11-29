## Pre-made filters

### Base filter
- [Base filter](filters/base_filter)

### Filters based on the base filter
- [Contains filter](filters/contains_filter)
- [Exact filter](filters/exact_filter)

### Filters based on the comparable filter

- [Numeric filter](filters/numeric_filter)
- [Date filter](filters/date_filter)

### Lookup filters:

Lookup filters use a dropdown style with a typeahead search. There are different
sources of the values for the lookahead widget

- [Choice filter](filters/choice_filter)
- [Foreign key filter](filters/foreign_key_filter)
- [API filter](filters/api_filter)
- [Algolia filter](filters/algolia_filter)

### Toggle based filters:

Filters that can have one of two values

- [Toggle filter](filters/toggle_filter)
- [Boolean filter](filters/boolean_filter)

## Building block filters - for creating your own
### Base filter
The base filter on which all other  filters are made - you will not need to use
this directly

kwargs:
- `type` <required> - how the filter should be displayed
- `field_name` <required> - the name of the filter field
- `lookup_expr` - the lookup expression to be used on the field (ie
  `__icontains`)
- `query_param` - The query parameter to use for the filter
- `label` - The label used for displaying the filter
- `default_q_obj` - The q obj to use if no value is passed


### Comparable Filter
The base filter that requires any data ranges it has a specialised `parse_value`
function that gets the ranges out of the url arg passed

Kwargs:
- `data_type` - A function that converts from string to the data type to be used
  for filtering
- `field_regex` - The regex to match the formatting of the data expected from
  the client (ie `(\-?[0-9]+(?:\.[0-9]+)?)` for numbers. Notice how it is
  wrapped in parenthesis

### Toggle filter

See [toggle filter docs](filters/toggle_filter)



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
