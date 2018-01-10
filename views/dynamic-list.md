## Including in the project

To include the generic admin dashboard in a project, you must include the following url groups:

```
url(
    r'some-url-for-generic-admin',
    include('cotidia.admin.urls.admin', namespace="generic-admin")
),
url(
    r'some-url-for-generic-api',
    include('cotidia.admin.urls.api', namespace="generic-api")
),
```
You will also need to ensure you have the up to date admin installed. Once you have included the URLS you will be able to access the dynamic admin search at `/your/defined/url/list-object/:call_me_hand_tone2:content_type_id`

## Custom serialisers

### Using a custom serialiser

To use a custom serialiser for a model, you must point to it like this from the model:

```python
class Lender(models.Model):
    class SearchProvider:
        def serializer():
            from invest.serializers import LenderSerializer
            return LenderSerializer
````

There are two things to note here:

- The import is inside a function (with no arguments). This is to prevent circular import exceptions due to `ModelSerializers` needing to import the model themselves.
- This option is defined in the `SearchProvider` class, not the Django `Meta` class.

### Customizing serializer fields

You can override any of the default data about a field like so:

```python
class SomeSerializer(serializers.ModelSerializer):
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        field_representation = {
            'model_field': {
                'label': 'label',
                'display': 'verbatim',
                'filter': 'text',
            }
        }
```

Where model field is the internal name of a field on `SomeModel`.

You can also set the default fields to be displayed on the page by adding the `default_columns` field to the `SearchProvider` class:

```python
class SomeSerializer(serializers.ModelSerializer):
    class Meta:
        model = SomeModel
        fields = '__all__'

    class SearchProvider:
        default_columns = ['model_field1', 'model_field2', 'model_field3']
```

Where the model fields are the internal field names on `SomeModel`.

### Sub serialisers

Sub serialisers are currently being tested. To use them just add the sub serialiser to the model serializer and the fields should automatically be detected. Currently the view imports sub-serializers up to 2 deep. This can be configured in `cotidia.admin.utils` using the `MAX_SUBSERIALIZER_DEPTH` variable there are plans to add a configuration setting for this in `settings.py` but this is currently not implemented. 