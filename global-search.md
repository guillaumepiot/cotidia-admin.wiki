Adds the ability to search models across the whole admin. The setting defines the models and the fields that can be searched against.

```python
ADMIN_GLOBAL_SEARCH = [
    {
        "model": "lender.Lender",
        "fields": ["company"]
    },
    {
        "model": "invest.Investment",
        "fields": ["name", "area"]
    }
]
```

This feature relies on the `generic-admin` urls to be added to your project:
```python
    url(
        r'^admin/generic/',
        include('cotidia.admin.urls.admin', namespace="generic-admin")
    ),
```