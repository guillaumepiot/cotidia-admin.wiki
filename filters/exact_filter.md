### Exact filters
Display type: `text`

Checks that a field matches the value passed in exactly is basically a base filter with
`__iexact` in the `lookup_expr` by default

```python
class SearchProvider:
    override_filters = {
        'name': admin_filters.ExactFilter(
            field_name="name",
        )
    }
```
