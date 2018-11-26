### DateTime Filter
Display type: `date`

A filter for filtering dates/date ranges. A comparable filter with 
```python
field_regex = r'([0-9]{4}-[0-9]{2}-[0-9]{2})'
data_type = lambda self, x: datetime.datetime.strptime(x, '%Y-%m-%d').date()
```

```python
class SearchProvider:
    override_filters = {
        'start_date': admin_filters.DateFilter(
            field_name="start",
        )
    }
```
