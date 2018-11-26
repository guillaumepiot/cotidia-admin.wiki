### Foreign key filter
Display type: `choice`

Used for querying models automatically generates the options from the model's
queryset. <This filter renders the queryset on the page and is not appropriate for
models with a large number of records, unless you use the `queryset` option and
confine the queryset to a manageable level>

This filters on a model's uuid. The model must have a uuid.

Kwargs
- model_class - The model to generate choices for
- queryset - The queryset to use for generating choices

<One of the two kwargs is required>

With the whole client queryset used (by using the model kwarg)

```python
class SearchProvider:
    override_filters = {
            "client": admin_filters.ForeignKeyFilter(
                label="Client",
                field_name="callsheet__client",
                model_class=Client
            )
    }
```

Using the queryset field to limit the queryset to only US based clients
```python
class SearchProvider:
    override_filters = {
            "client": admin_filters.ForeignKeyFilter(
                label="Client",
                field_name="callsheet__client",
                queryset=Client.objects.filter(country__code="US")
            )
    }
```
