### Choice filter
Display type: `choice`

The base filter for filtering by a list of options

Kwargs:
- options - A list of options in the form
  ```python
  {"label": "something", "value": "something else}`
  ```

```python
class SearchProvider:
    override_filters = {
        'status': admin_filters.ChoiceFilter(
            field_name="status",
            options=[
                {"value": "NEW", "label": "New"},
                {"value": "COMPLETED", "label": "Complete"},
                {"value": "CANCELLED", "label": "Cancelled"},
            ]
        )
    }
```
