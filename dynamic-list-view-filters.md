## Filter lifespan:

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


