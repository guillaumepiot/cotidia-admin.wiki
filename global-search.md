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