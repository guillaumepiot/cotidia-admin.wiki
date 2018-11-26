### Contains filters
Display type: `text`

Checks that a field contains the value passed in is basically a base filter with
`__icontains` in the `lookup_expr` by default


```python
class SearchProvider:
    override_filters = {
        'name': admin_filters.ContainsFilter(
            field_name="first_name",
        )
    }
```
