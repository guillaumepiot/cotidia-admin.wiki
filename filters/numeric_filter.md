### Numeric Filter
Display type: `numeric`

A filter for filtering numeric values/ranges. Basically a comparable filter with
```python
field_regex = r'(\-?[0-9]+(?:\.[0-9]+)?)'
data_type = Decimal
```

```python
class SearchProvider:
    override_filters = {
        'formatted_price': admin_filters.NumericFilter(
            field_name="price",
        )
    }
```
