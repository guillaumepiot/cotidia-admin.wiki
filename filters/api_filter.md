### API filter
Display type: `choice`

A choice field that get's it's values from an API

Kwargs
- `endpoint` <required> - The api endpoint that returns value label pairs

The endpoint should return values in the form:
```python
[
    {
        "value": "foo",
        "label": "Foo"
    }
]
```

```python
class SearchProvider:
    override_filters = {
        'some_model': admin_filters.APIFilter(
            field_name="some_model__uuid",
            endpoint=reverse("some-api:model-list")
        )
    }
```
