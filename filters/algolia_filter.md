### Algolia Filter
Display type: `choice`

A choice field that get's it's values from Algolia

kwargs
- `algolia_indexes` - The list of indexes to search defaults to
  `[settings.ALGOLIA_DEFAULT_INDEX]`
- `algolia_filters` - A list of filters to make sure you are getting the right
  data
- `algolia_api_key` - The search api key for algolia - defaults to
  `settings.ALGOLIA_SEARCH_API_KEY`
- `algolia_app_id` - The app_id for algolia - defaults to
  `settings.ALGOLIA["APPLICATION_ID"]`


The most minimal configuration to get an algolia filter. This assumes you have
`settings.ALGOLIA["APPLICATION_ID"]`, `settings.ALGOLIA_DEFAULT_INDEX` and 
`settings.ALGOLIA_SEARCH_API_KEY` are set on in the settings.

This will filter a model field by it's uuid.

<nb. The field name should be the same as the filter in algolia while not
strictly necessary, not doing this will break the general algolia filter>

<nb. In the example below I use `filter` to dictate the type of object in
algolia. This is the correct way going forward but with MWAC it uses the `field`
key>

```python
class SearchProvider:
    override_filters = {
        'some_model': admin_filters.AlgoliaFilter(
            field_name="some_model__uuid",
            algolia_filters=["filter:some_model"],
        )
    }

```

The maximal configuration:

```python
class SearchProvider:
    override_filters = {
        'some_model': admin_filters.AlgoliaFilter(
            field_name="some_model__uuid",
            algolia_filters=["filter:some_model"],
            algolia_api_key="<API-KEY>",
            algolia_app_id="<APP-ID>",
            algolia_indexes=["index_one", "index_two"]
        )
    }

```
