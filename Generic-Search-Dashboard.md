## Config

### Config spec

- `authToken`: The currently-authenticated user's authorisation token to be sent with API requests as the bearer token.
- `endpoint`: search URL API endpoint. This needs to include anything that will uniquely identify
- `detailURL`: A prototype URL that is used to generate the actual URL that clicking on a row will take the user to. If this is not specified or is `null`, the rows are not clickable. Otherwise it is in the following form `"/path/to/detail-page/:field"` where any dynamic parts of the URL are specified as 'tag' syntax with a colon followed by the field name to lookup on the final item. Example: `/admin/person/:uuid` will create the URL by replacing `:uuid` with the result item's `uuid` field. the entity being searched (e.g. `?model=investor`)
- `batchActions`: An optional array (list) of objects (dicts) that correspond to all the batch actions that can be performed on the search results. If this is specified and has at least one item, each search result will have a checkbox next to it to allow for multiple selection. Additionally, if `detailURL` (above) is not set, clicking anywhere in the row will also select the item. Each batch action object should follow the following structure:
    - `action`: A unique identifier to use for internal naming of this batch action.
    - `label`: The human-readable name for this action (shown in the button/dropdown).
    - `endpoint`: A URL to send the list of UUIDs to. This endpoint will be called with a POST request using a content type of `multipart/form-data`, specifying the list of UUIDs as a single parameter `uuids` (which may appear multiple times if there are multiple selections).
    - `onSuccess`: An optional function to call if the endpoint POST response is a `2xx` one. A single argument is passed to the function, which will be the JSON-decoded response text.
    - `onError`: An optional function to call if the endpoint POST response is not `2xx` one (i.e. 4xx or 5xx) or if the request fails entirely. A single argument is passed to the function, which will be either the JSON-decoded response text if the response text can be decoded as JSON or the response text as a single string if not or the exception that was thrown if the request could not be performed.
    - `onComplete`: An optional function to call after the batch action request has been made. This will be called regardless of whether the request succeeded with a `2xx` response, a non-`2xx` response or failed entirely.
- `defaultColumns`: an optional (though this really should be passed if you want a usable UI) array (list) of the default (initial) columns that should on the page. Each entry should be the 'internal' identifier of the column (i.e. the keys of the columns array) in the correct order.
- `defaultOrderBy`: an optional string that represents the default (initial) sort column and direction, in the same format as that which is provided to the eventual search API endpoint (see below), e.g. `-name` for `name` descending. If this is not passed, the first column from `defaultColumns` above will be used.
- `defaultFilters`: an optional object (dict) that represents the default (initial) filters - the object should be keyed by the columns' internal names and have values that are the filtered values. These should be native types where appropriate (i.e. `boolean`s for boolean filters, `number`s for numeric ones) and only `string`s where the filter's value cannot be represented natively (e.g. dates).
- `overrideStoredConfig`: an optional boolean value (defaults to `false`) that specified whether the above `default*` configurations should override any remembered configuration.
- `columns`: an object (dict) of all available columns with configuration options for each. The key for each entry is the 'internal' identifier, which will be the field in the results JSON that we use to read the value, and the GET parameter we use to perform any filtering/ordering.
    - `label`: The human-readable label for the column.
    - `display`: How the field's value should be displayed. Possible values:
        - `verbatim`: The value as sent in the JSON results should be output as-is.
        - `date`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a date.
        - `datetime`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a datetime.
        - `boolean`: The value of this field in the results JSON is either `true` or `false`, and should be displayed as a green tick or red cross respectively.
        - `link` - output an `a` element whose `href` and text content is the value of the column in question
            - `link:tel` - as above but make it a `tel:` link
            - `link:mailto` - as above but make it a `mailto:` link
        - `raw` - take the value of the column and output it directly (i.e. as raw HTML - please use sparingly!)
        - `label` - output the value wrapped in a `span.label`
            - `label:*` - as above but also add a label sub-class, e.g. `label:primary` is `span.label.label--primary`
        - A `function`: Use the passed function to render the value for the given column for each row. The function will be passed the whole row object, the name of the field (column) in question, and the calculated value of the field (this is useful, for example, if the column is a foreign relation with `foreign__label` style, doing `item[field]` won't get anything useful as the true value is at `item[foreign][label]`.
    - `filter`: The type of filter this column uses. Possible values:
        - `text`: This is a simple 'icontains'-style text lookup.
        - `choice`: The user can pick from a defined list of options (see `options` below).
        - `boolean`: The user can select from "Yes" and "No" (or both), but the value will be passed into the search query as `"1"` and `"0"` respectively.
        - Will not yet be handled by the frontend:
            - `number`: This is a numeric filter and will pass its value into the search query in one of four formats, mimicking Python slice syntax:
                - `"n"` exactly `n`
                - `"m:n"` between `m` and `n` (inclusive)
                - `":n"` less than `n` (inclusive)
                - `"n:"` greater than `n` (inclusive)
            - `date`: This is a filter where a date picker will be presented to the user allowing them to choose a specific date or a date range. The filter's value will be passed into the search query in the same four (slice-like) formats as for numeric filters, and the dates will be formatted in ISO 8601 `YYYY-MM-DD` format:
                - `"d"` exactly the date `d`
                - `"d1:d2"` between `d1` and `d2` (inclusive)
                - `":d"` which means on or before `d` 
                - `"d:"` which means on or after `d`
    - `options`: An array (list) of key-value pairs of options for this field if it is a
      `choice`-type filter. Each entry in the array should be an object (dict) with `value` and `label` keys.

It is possible that we will need to extend the above spec to include minimum and maximum values allowable for number and date filters (and step for number filters). As such, we may introduce a key that handles all filter options, rather than having the filter options on the main config object for a column.

## Example JS config

```js
{
    authToken: '184a578daa474379a5a8e86ba553f879',
    endpoint: '/api/products/search',
    detailURL: '/admin/person/list/:id',
    batchActions: [
        {
            action: 'match',
            label: 'Match products',
            endpoint: '/api/admin/loan/1/match',
            onSuccess: function () { window.postMessage({ target: 'SearchDashboard',endpoint: '/api/loans/matches', action: 'refresh' }, location.origin) },
            onError: function (error) { alert(error) },
        },
    ],
    defaultColumns: ['name', 'email'],
    defaultOrderBy: '-name',
    defaultFilters: {
        email: '@cotidia.com',
        type: ['unsubscribed'],
    },
    overrideStoredConfig: true,
    columns: {
        name: {
            label: 'Name',
            display: 'verbatim',
            filter: 'text',
        },
        email: {
            label: 'Email',
            display: 'verbatim',
            filter: 'text',
        },
        type: {
            label: 'Type',
            display: 'verbatim',
            filter: 'choice',
            options: [
                {
                    value: 'unsubscribed',
                    label: 'Unsubscribed',
                },
                {
                    value: 'removed',
                    label: 'Removed',
                },
            ],
        },
        enabled: {
            label: 'Enabled',
            display: 'boolean',
            filter: 'boolean',
        },
    },
}
```

## Search query

The query that is sent when a user performs a search will made up as follows:

- `config.endpoint` will be used as the basis for the URL to be queried
- Query string:
    - Anything already passed in the `config.endpoint`. See the config spec for examples of why the
      endpoint may already contain query string parameters, but the URL may also contain any
      pagination parameters (see the results spec below).
    - `_q`: If a search is being performed in the top search bar, its value will be passed in
      this field.
    - `_order`: The field on which the results should be ordered. If the field is preceded by `-`
      the ordering should be performed in a descending manner. Examples:
        - `_order=name`: Sort by the `name` field ascending.
        - `_order=-age`: Sort by the `age` field descending.
    - An entry for each filter that is active, with a value that corresponds to the filter's value.
      If the field is being filtered to multiple values, the filter key will appear multiple
      times, e.g. `&type=unsubscribed&type=removed` for all items where the `type` field is either
      `"unsubscribed"` or `"removed"`.

### Example search query

    /api/search?content_type_id=89&_q=type+here&_order=-age&name=alex&type=unsubscribed&type=removed&enabled=1
    \____________________________/\___________/\__________/\________/\_____________________________/\________/
       The endpoint as specified    Generic       Order    name field     type field is either        enabled
             in the config           query       by age     contains    "unsubscribed" or "removed"   field is
                                               descending    "alex"                                     true

## Results JSON

The results JSON should return the following structure:

- `results`: A list of items that match the filters/ordering for the current page. The items should
  be JSON objects with all fields that are defined in the initial search config's `columns` object,
  and named exactly the same.
- `count`: The total number of results that match the filters.
- `next`: The full URL to the next page for this exact search or `null`.
- `previous`: The full URL to the previous page for this exact search or `null`.

### Example results JSON

```json
{
    "count": 100,
    "next": "http://example.com/api/search?content_type_id=89&_q=some+search&_order=-age&email=cotidia&enabled=1&offset=5",
    "previous": null,
    "results": [
        {
            "name": "Gavin Filmer",
            "email": "gavin.filmer@cotidia.com",
            "age": 34,
            "enabled": true
        },
        {
            "name": "Alex Russell",
            "email": "alex.russell@cotidia.com",
            "age": 32,
            "enabled": true
        }
    ]
}
```

