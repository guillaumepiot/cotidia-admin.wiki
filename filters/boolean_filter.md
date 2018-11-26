### Boolean filter
Display type: `boolean`

Builds on the toggle filter to filter on boolean DB values


Example:
```python
class SearchProvider:
    override_filters = {
        'boolean_field': admin_filters.BooleanFilter(
            field_name="boolean_field",
        )
    }
```
