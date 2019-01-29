[[_TOC_]]

## Documentation TODO

- Add `page`/`perPage` to query (can't remember if they are underscored right now.
- Detail `columns` top-level config item format.

## Config

### Top-level config items

- [`authToken`](#user-content-authtoken): *required* The currently-authenticated user's authorisation token to be sent with API requests as the bearer token.

- [`endpoint`](#user-content-endpoint): *required* The search URL API endpoint. This needs to include anything that will uniquely identify the search, e.g. query string parameters for content type, etc. if using a "generic" endpoint.

- [`batchActions`](#user-content-batchactions): *optional* An array (list) of objects (dicts) that correspond to all the batch actions that can be performed on the search results.

- [`defaultOrderBy`](#user-content-defaultorderby): *optional* A string that represents the default (initial) sort column and direction, in the same format as that which is provided to the eventual search API endpoint (see below), e.g. `-name` for `name` descending. If this is not passed, the first column from `defaultColumns` above will be used.

- [`defaultPerPage`](#user-content-defaultperpage): *optional* How many to results should appear per page by default.

- [`defaultFilters`](#user-content-defaultfilters): *optional* An object (dict) that represents the default (initial) filters.

- [`filterConfiguration`](#user-content-filterconfiguration): *optional* An object (dict) that represents all filters to be used in the system.

- [`filterSuggestConfiguration`](#user-content-filtersuggestconfiguration): *optional* An object (dict) that, when present, enables filter suggest mode, and specifies the configuration for it.

- [`ignoreStoredConfig`](#user-content-ignorestoredconfig): *optional* An boolean value (which defaults to `false` if not present) that specified whether the remembered configuration should not be used for this view (and, by extension, any changes to the configuration should not be persisted).

- [`columnConfiguration`](#user-content-columnconfiguration): *required* An object (dict) of all available columns with configuration options for each.

- `columns`: *required* An array of objects that defines how to display the columns for picking in the "choose columns" modal.

- [`globalActions`](#user-content-globalactions): *optional* An array (list) of objects (dicts) of extra action buttons that will reside in the search/filter toolbar.

- [`categoriseBy`](#user-content-categoriseby): *optional* An object that, if specified, will enable categorisation of the search results. The search results are categorised by a specific column/field and the categorisation is done naïvely in order.

- [`toolbarFilters`](#user-content-toolbarfilters): *optional* The filters to include in the toolbar. See description for details.

- [`sidebarFilters`](#user-content-sidebarfilters): *optional* The filters to include in the sidebar. See description for details.

- [`config`](#user-content-config-1): *optional* An object that specifies extra config for the UI. The object itself and all keys are optional.

- [`listFields`](#user-content-listfields): *conditionally required* An object that defines the fields (columns) that should be used to render the list view.

- [`allowedResultsModes`](#user-content-allowedresultsmodes): *optional* An array of strings that define the results modes allowed for this instance of the Dynamic List. If not supplied, will default to `['table']` for table-only view.

- [`defaultResultsMode`](#user-content-defaultresultsmode): *optional* The results mode that will be selected on the first instantiation of the Dynamic List. After this, the "current mode" will be stored in local storage as per the other `default*` configuration properties. Defaults to `'table'`.

- [`mapConfiguration`](#user-content-mapconfiguration): *optional* The configuration for "map" mode.

In summary, the following properties are absolutely required:

- `authToken`
- `columnConfiguration`
- `columns`
- `endpoint`

The following are recommended:

- `defaultColumns` - just so that, initially, a user seems something sensible

### Config items in detail

#### `authToken`

*required* The currently-authenticated user's authorisation token to be sent with API requests as the bearer token.

#### `endpoint`

*required* The search URL API endpoint. This needs to include anything that will uniquely identify the search, e.g. query string parameters for content type, etc. if using a "generic" endpoint.

#### `batchActions`

*optional* An array (list) of objects (dicts) that correspond to all the batch actions that can be performed on the search results.

If this is specified and has at least one item, each search result will have a checkbox next to it to allow for multiple selection.

Additionally, if detail url/modal is *not* enabled, clicking anywhere in the row will also select the item.

Each batch action object should follow the following structure:

- `action`: A unique identifier to use for internal naming of this batch action.
- `label`: The human-readable name for this action (shown in the button/dropdown).
- `endpoint`: A URL to send the list of UUIDs to. This endpoint will be called with a POST request using a content type of `multipart/form-data`, specifying the list of UUIDs as a single parameter `uuids` (which may appear multiple times if there are multiple selections).
- `onSuccess`: An optional function to call if the endpoint POST response is a `2xx` one. A single argument is passed to the function, which will be the JSON-decoded response text.
- `onError`: An optional function to call if the endpoint POST response is not `2xx` one (i.e. 4xx or 5xx) or if the request fails entirely. A single argument is passed to the function, which will be either the JSON-decoded response text if the response text can be decoded as JSON or the response text as a single string if not or the exception that was thrown if the request could not be performed.
- `onComplete`: An optional function to call after the batch action request has been made. This will be called regardless of whether the request succeeded with a `2xx` response, a non-`2xx` response or failed entirely.

When a batch action succeeds (i.e. the response was a `2xx` one) the current search is re-performed on the assumption that the batch action is likely to have changed *something* about the results (either removing some or changing a displayed field), so you don't need to implement this yourself.

#### `defaultColumns`

*optional* (while optional, this really should be passed if you want a usable UI, as it's otherwise default to not showing any columns) An array (list) of the default (initial) columns that should on the page. Each entry should be the 'internal' identifier of the column (i.e. the keys of the columnConfiguration object) in the correct order.

If you want a separator/divider column at any point, just use the string `'_separator'` as a column's reference.

#### `defaultOrderBy`

*optional* A string that represents the default (initial) sort column and direction, in the same format as that which is provided to the eventual search API endpoint (see below), e.g. `-name` for `name` descending. If this is not passed, the first column from `defaultColumns` above will be used.

#### `defaultPerPage`

*optional* How many results should be displayed per page by default. This 'setting', like `defaultOrderBy`, `defaultFilters`, etc. is subject to being stored in the localstorage config and overridden by it unless `ignoreStoredConfig` is set to `true`.

While this is a number and *any* number an be used, in order to make the UI work properly, the correct options you can use are:

- `25`
- `50`
- `75`
- `100`
- `150`
- `200`

#### `defaultFilters`

*optional* An object (dict) that represents the default (initial) filters - the object should be keyed by the filters' internal names (i.e. the keys used in the `filterConfiguration` object, **not** query parameter names) and have values that are the values the filter should have. These should be native types where appropriate (i.e. `boolean`s for boolean filters, `number`s for numeric ones) and only `string`s where the filter's value cannot be represented natively (e.g. dates). If a filter should have multiple values, the value should be a JS array of native types as described above.

#### `filterConfiguration`

*optional* An object (dict) that represents all filters to be used in the system. The objects are keyed by their internal reference name and have the following shape:

- `label`: The human-readable label for this filter.
- `filter`: The type of filter. Possible values:
    - `text`: This is a simple 'icontains'-style text lookup.
    - `choice`: The user can pick from a defined list of options (see `options` below).
    - `choice-single`: The user can pick one of a defined list of options (see `options` below).
    - `boolean`: The user can select from "Yes" and "No" (or both). The value will be passed into the search query as the strings `"true"` and `"false"` respectively.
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
- `configuration`: A polymorphic configuration object, which:
    - If the `type` is set to `'choice'` or `'choice-single'`, is *required* and should be a ["suggest configuration object"](#user-content-suggest-configuration-object).
- `queryParameter`: An *optional* string that will be used as the query parameter for the filter when the search API query string is generated. If this is not provided, the filter's own key in the `filterConfiguration` object will be used.

#### `filterSuggestConfiguration`

*optional* An object (dict) which, if provided and set to a real object, enables "filter suggestion mode" for this instantiation of the dynamic list. This will override and replace the toolbar search and any toolbar filters supplied, but batch actions will still work (i.e. when rows are selected, the filter suggest toolbar will disappear and be replaced by the batch actions toolbar).

This key's value should be in the form of a ["suggest configuration object"](#user-content-suggest-configuration-object) with the addition of a field in the "option object" (i.e. the `value`/`label` results from Algolia, the API or the `options` array) to specify *which* filter's value is to be set:

- `filter` - the filter's internal name as defined in the [`filterConfiguration`](#user-content-filterconfiguration) configuration

#### `ignoreStoredConfig`

*optional* A boolean value (which defaults to `false` if not present) that specified whether the remembered configuration should not be used for this view (and, by extension, any changes to the configuration should not be persisted).

#### `columnConfiguration`

*required* An object (dict) of all available columns with configuration options for each. The key for each entry is the 'internal' identifier, which will be the field in the results JSON that we use to read the value, and the GET parameter we use to perform any filtering/ordering.

- `label`: The human-readable label for the column.
- `display`: How the field's value should be displayed.

    Initially this was a string-only field, with the display types having configuration passed as positional arguments by sepaarting these aruments wirth a colon in the `display` specification 9see below for how this is used).

    However, in order to actually be able to include colons in some of these arguments, an alternative array syntax can be used here. It works exactly the same as the string syntax, but is an array of the individual arguments, and therefore doesn't require separator colons.

    Possible values:

    - `verbatim`: The value as sent in the JSON results should be output as-is.
    - `number`: The value should be formatted as if it were a number in the user's locale (e.g. `2500` -> `2,500` in British English).
    - `percentage`: The value should be formatted as if it were a percentage amount in the user's locale (e.g. `0.45` -> `45%` in British English).
    - `currency:[code]`: The value should be formatted as if it were a currency amount in the user's locale. `code` should be a valid currency code (e.g. `currency:GBP` or `currency:USD`) and is *not* optional.
    - `date`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a date.
    - `datetime`: The value in the results JSON should be parsed as an ISO 8601 date/datetime and output as a datetime.
    - `boolean`: The value of this field in the results JSON is either `true` or `false`, and should be displayed as a green tick or red cross respectively.
    - `link`: Output an anchor (`a`) element whose `href` and text content is the value of the column in question
        - `link:tel`: As above but make it a `tel:` link
        - `link:mailto`: As above but make it a `mailto:` link
    - `raw`: Take the value of the column and output it directly (i.e. as raw HTML - please use sparingly!)
    - `label`: Output the value wrapped in a `span.label`
        - `label:[type]`: As above but also add a label sub-class, e.g. `label:primary` is `span.label.label--primary`
    - `file:[endpoint]:[extra_data]`: Display a file view/upload/replace widget.
        `endpoint` is the URL to which an uploaded file should be POSTed. This URL can have a polaceholder in the form `:uuid` which will be replaced with the row's `uuid` field.
        `extra_data` is an object that allows for passing extra data to the upload script (e.g. `{ public: true }`)
        It is worth noting that neither of these configuration points are likely to be achievable in the string style syntax. Therefore, to specify `endpoint` with the `:uuid` placeholder, or to specify `extra_data` at all, the array syntax must be used.
    - A `function`: Use the passed function to render the value for the given column for each row. The function will be passed the calculated value of the field (for simplicity), the whole row object and the name of the field (column) in question.
- `allowWrap`: Whether wrapping should be allowed for the column (defaults to `false`, which means the table columns have `nowrap` applied). Set this to `true` to override that and allow wrapping in this column.
- `maxWidth`: A maximum width to be applied to the column. This should just be a bare number that represents the width in pixels, e.g. `120`, *not* `120px`.
- `filter`: An *optional* string that defines the filter this column uses. The string should exactly match one of the keys from the `filterConfiguration` object. If this is not provided, set to `null` or does not match an available filter, the column will not be filterable from the table's headers (but may still be filterable elsewhere if a filter that filters on this column appears in the sidebar or toolbar).
- `orderable`: Whether or not the column is orderable. By default all columns are orderable, so this only need to be specified if you wish to turn ordering off by setting it to `false`. (Note that ordering is also disabled if `categoriseBy` is set, see that option for more details.)
- `listHandling`: How the UI should treat a list if it is returned in the results. This is an object with the following shape:
    - `style`: One of `'string'` or `'element'`
    - `value`: If style is 'string', it is the string with which to separate list items (e.g. `', '`), if style is 'element' it is the HTML element to use to wrap each list item (e.g. `'div'` or `'p'`).
    - `props`: If style is 'element' you can also specify props to add to the HTML element wrapper (e.g. `{ className: 'something-here' }`)
- `editConfiguration`: *object* that defines how editing works for this column's values. Presence of this object (actually technically presence of the `endpoint` key within this object) turns editing on for this column. Possible keys:
    - `endpoint`: A *required* *string* that defines the endpoint to send a `PATCH` call to with the field that changed when an edit is saved. Notes:
        - As mentioned, the HTTP verb used will be `PATCH`. The content type will be `multipart/form-data` (not JSON). It will contain only a single key-value pair, the column/field being edited.
        - The current search result will automatically be refreshed if this returns a `2xx` response. Any other response is deemed to be failure, and is not currently handled (i.e. there is no validation).
        - This field can be provided with a `:uuid` placeholder as other endpoints, which is how the endpoint will know which row is being edited. However, unlike the other endpoint configuration keys, *only* `uuid` is supported currently. If more is required I can do this, so just let me know.
    - `type`: A *required* *string* that defines the type of editing widget to use for this column. Available options:
        - `boolean`
        - `choice` - This will send an array to the endpoint.
        - `choice-single`
        - `date`
        - `number`
        - `text`
    - `onSuccess`: An optional function that is called if the edit `PATCH` returns a 2xx response code. The new value is passed into that function.
    - `options`: An `array` of `value`/`label` objects that is *required if* `type` is set to `'choice'` or `'choice-simple'` in order to populate the dropdowns. Otherwise it is not used at all.

#### `globalActions`

*optional* An array (list) of objects (dicts) of extra action buttons that will reside in the search/filter toolbar.

The buttons, when clicked, trigger a simple action and do not act like batch actions or filters, etc.

The objects have the following shape:

- `action`: A unique machine-readable name to give to the action.
- `label`: The human-readable label for the action - this will be displayed in the button unless `icon` is also supplied, in which case it'll be used for the button's title (tooltip).
- `icon`: A Font Awesome icon to use to make this button an icon-only button.
- `classes`: Any extra classes to add to the button's classlist.
- `func`: The function to call when the button is clicked. The function is passed two arguments:
    - `data`: An object representing the current state of the filters, ordering, etc. that would be used to generate the query string for the search API endpoint.
    - `queryString`: The generated query string based on the above data.

#### `categoriseBy`

*optional* An object that, if specified, will enable categorisation of the search results. The search results are categorised by a specific column/field and the categorisation is done naïvely in order.

Ordering is disabled in the UI for all columns, however the `defaultOrderBy` setting will still take effect, and should be used to set a sensible ordering column that complements the `categoriseBy` setting.

Categorisation of the search results only works in `table` mode.

Object has the following shape:

- `column`: The field/column on the result item to use as the value to track for changes
- `display`: How to format that value for display. Specified in the exact same format as column config's `display` property.

#### `sidebarFilters`

*optional* The filters to include in the toolbar.

This item can take two main forms: a simple string array or an array of objects.

When the form is a string list, the list should be a list of filters' "internal references", and the filters will be displayed in the order specified.

When a list of objects in included, the object signifies a collapsible area that includes a header and a list of filters as per above. The two formats may be mixed, so the `sidebarFilters` config prop can be a list of a string then an object and then a string and then an object. The UI won't look amazingly great but it *is* supported.

The object has the following shape:

- `name`: *required string* The "internal" name given to the filter group. This can be anything you want, but should be unique as it refers to a single filter group specifically. This is only used internally to identify groups and for nothing else.
- `title`: *required string* The title of the group, used in the header.
- `defaultOpen`: *optional boolean*, default *false* Whether the group starts "open" on page load. The "open" state of a filter group is not stored in local storage like other settings in the app, so is not preserved between refreshes.
- `filters`: *required string array* The list of filters to include in the group. The strings should match the "internal references" of the available filters.

While including a "sub-object" inside the `filters` array of a filter group is probably supported by the system, the UI was not designed for this, so it will likely not work quite right. Don't do it.

#### `toolbarFilters`

*optional* An array (list) of filters to include in the sidebar. This should be an array of the filter's "internal references", and the filters will be displayed in the order specified.

Technically the format as specified above in `sidebarFilters` is supported for the configuration. However, because the toolbar doesn't currently have a way to include disclosure sections, the filter list is flattened to a single level of filters.

#### `config`

*optional* An object that specifies extar config for the UI. The object itself and all keys are optional.

Possible properties:

- `dateFormat`: A formatting string (see [`moment`'s docs](https://momentjs.com/docs/#/displaying/)) that is used to format anything that is considered to be a date. Default `'D MMM YYYY'`.
- `datetimeFormat`: A formatting string (see [`moment`'s docs](https://momentjs.com/docs/#/displaying/)) that is used to format anything that is considered to be a datetime. Default `'D MMM YYYY @ HH:mm'`
- `weekDayStart`: A number (`0`-`7`) defining which day (`0` and `7` are both Sunday) should be classed as the first day of the week.
- `primaryColor`: A colour hex string (with `#` prefix) used to colour the selected date range in the date picker (a bit specific I know, but it's specified in code not in CSS so what can I do?). Default `'#00abd3'` (which is Sixteen's default primary colour).
- `tableStriped`: A boolean value (defaults to `false`) which, when `true` adds the `table--striped` class to the table, thus making it have striped rows even when not hovering.
- `columnsConfigurable`: Whether columns should be configurable (i.e. the "show columns" button with the modal and checkboxes to turn them on and off). Default `true`.
- `listHandling`: How the UI should treat a list if it is returned in the results. This config will be used if none is present on any column with a list, and the default is to separate by the string `', '`. This is an object with the following shape:
    - `style`: One of `'string'` or `'element'`
    - `value`: If style is 'string', it is the string with which to separate list items (e.g. `', '`), if style is 'element' it is the HTML element to use to wrap each list item (e.g. `'div'` or `'p'`).
    - `props`: If style is 'element' you can also specify props to add to the HTML element wrapper (e.g. `{ className: 'something-here' }`)
- `sidebarStartsShown`: Whether the dynamic list should launch with the filter sidebar already showing (if, it would be able to be shown in the first place).
- `detailConfig`: An object that represents whether the items in table and map mode can be clicked on to show more detail. If this is not provided, no items will be clickable for detail (though they may still be clickable to select for batch actions).
    - `mode`: What detail mode to use: `'url'` or `'modal'`. In `url` mode, `urlField` is a required extra object property, in `modal` mode, `modalComponentReference` is a required extra property (and `modalComponentProps` is an optional extra property).
    - `urlField`: *required if* `mode` is `'url'` - A *string* that refers to the field on result items that defines the URL that clicking the row, list item or map marker will redirect the user to.
        - If the value that this resolves to on an individual item is `null` or the field is not present on the item, or is the empty string (`''`), the item will not be clickable (or in the case of CSS making the item appear clickable that I can't override, clicking it will have no effect).
    - `modalComponentReference`: *required if* `mode` is `'modal'` - A *string* that refers to the property of the browser's `window` object on which to find the actual component to use inside the modal. For example, if your component can be found on `window.MyBestComponent`, this property should be `'MyBestComponent'`. Sorry you can't just pass the reference directly in, but redux.
    - `modalComponentProps`: *optional*, only used if `mode` is `'modal'` - An *object* whose entries will be passed as props to the component referenced in `modalComponentReference`. In addition to the entries in this object, the item as clicked in the UI will be passed as the `item` prop (and overrides any `item` key in this object).
    - `modalConfiguration`: *optional*, only used if `mode` is `'modal'` - An *object* whose entries control the actual hosting modal. Currently available options are:
        - `padded`: *boolean, optional* Whether to pad the modal's body, defaults to `false`.
        - `size`: *string, optional* One of the modal sizes:
            - `'full-width'` (default)
            - Others I can't remember right now, see sixteen/Cotidia UI. If you want a no-size-specific modal, just use `'default'` or similar.
- `filterTagBarVisible`: *boolean* Whether the filter tag bar is shown. Defaults to `false`.
- `searchVisible`: *boolean* Whether the search box is shown. Default to `true`. If there is a filter suggest configuration, the search box will not be shown as the filter suggest box is in its place. You'd likely want to enable the filter tag bar in this case.

#### `listFields`

An object that defines the fields (columns) that should be used to render the list view. If this is specified, list view will be made available to the user.

The object should have the following shape (though all properties are optional to keep an area blank):

- `left`:
    - `top`: The field that should be rendered in the top-left list item area.
    - `bottom`: The field that should be rendered in bottom-left list item area.
- `right`:
    - `top`: The field that should be rendered in the top-right list item area.
    - `bottom`: The field that should be rendered in bottom-right list item area.

#### `allowedResultsModes`

*optional, array*

An array of strings that define the results modes allowed for this instance of the Dynamic List. If not supplied, will default to `['table']` for table-only view.

Possible values to choose from:

- `'list'`
- `'map'`
- `'table'`

This array, when provided, should contain at least one entry otherwise you might have some fun issues.

#### `defaultResultsMode`

*optional, string*

The results mode that will be selected on the first instantiation of the Dynamic List. After this, the "current mode" will be stored in local storage as per the other `default*` configuration properties. Defaults to `'table'`.

#### `mapConfiguration`

*optional, required if `'map'` is in `allowedResultsModes`*

The configuration object for the "map" results mode. Definition:

- `defaultCoords` - *optional, array of objects* Array of lat/lng co-ordinate objects that define points that should be visible on the map when there are no results to show. You should therefore supply at least two (NE/SW corners or NW/SE corners) to get a sensible zoom on the map in this case, but you can supply as many as you want.
    - `lat` - *required, number* The latitude of the point in decimal degrees.
    - `lng` - *required, number* The longitude of the point in decimal degrees.
- `marker` - *optional, object* An object that defines how to create markers for each result item. If this is not supplied or otherwise invalid, the standard Google Maps red pin marker will be used. For reference, the markers are drawn with a width that is calculated at 10 pixels per character in the text.
    - `labelField` *required, string* The field on each result item to use as the value of the marker's label (this is drawn onto the marker itself, as well as being used in its hover tooltip).
    - `backgroundField` *required, string* The field on each result item to use as the value of the marker's background colour.
    - `foregroundField` *required, string* The field on each result item to use as the value of the marker's foreground (i.e. text) colour.

### Example JS config

This is probably out of date, but it may help.

```js
{
    authToken: '184a578daa474379a5a8e86ba553f879',
    endpoint: '/api/products/search',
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
        exclude_archived: true,
    },
    filterConfiguration: {
        exclude_archived: {
            label: 'Exclude archived',
            filter: 'boolean',
        },
        name: {
            label: 'Name',
            filter: 'text',
        },
        type: {
            label: 'Type',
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
            label: 'Enabled?',
            filter: 'boolean',
            queryParameter: 'is_enabled',
        },
    },
    toolbarFilters: ['exclude_archived'],
    sidebarFilters: ['email', 'exclude_archived', 'enabled'],
    ignoreStoredConfig: true,
    columnConfiguration: {
        name: {
            label: 'Name',
            display: 'verbatim',
            filter: 'name',
        },
        email: {
            label: 'Email',
            display: 'verbatim',
        },
        type: {
            label: 'Type',
            display: 'verbatim',
            filter: 'type',
            listHandling: {
                style: 'element',
                value: 'div',
                props: {
                    className: 'person-type',
                },
            },
        },
        enabled: {
            label: 'Enabled',
            display: 'boolean',
            filter: 'enabled',
            editable: true,
            editEndpoint: '/api/person/:uuid/update',
        },
    },
    globalActions: [
        {
            action: 'download-csv',
            label: 'Download CSV',
            icon: 'download',
            func: function (data, queryString) {
                window.open('/api/generic/download/csv' + queryString)
            }
        },
        {
            action: 'download-pdf',
            label: 'Download PDF',
            icon: 'file-pdf',
            func: function (data, queryString) {
                window.open('/api/generic/download/pdf' + queryString)
            },
        },
    ],
    config: {
        dateFormat: 'MMMM D, YYYY', // American
        sidebarStartsShown: true,
        detailConfig: {
            mode: 'url',
            urlField: '_detail_url',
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

> TODO: Add page/perPage to query - can't remember right now if they are underscored.

### Example search query

    /api/search?content_type_id=89&_q=type+here&_order=-age&name=alex&type=unsubscribed&type=removed&enabled=true
    \____________________________/\___________/\__________/\________/\_____________________________/\________/
       The endpoint as specified    Generic       Order    name field     type field is either        enabled
             in the config           query       by age     contains    "unsubscribed" or "removed"   field is
                                               descending    "alex"                                     true

## Results JSON

The results JSON should return the following structure:

- `results`: *required array of objects* A list of items that match the filters/ordering for the current page. The items should be JSON objects with all fields that are defined in the initial search config's `columnConfiguration` object, and named exactly the same.
- `totalResultsCount`: *required integer* Total number of results in result set.
- `pageResultCount`: *required integer* Number of results returned on this page.
- `pageCount`: *required integer* Total number of pages.
- `page`: *required integer* Current page number.
- `meta`: *optional object* Any metadata for the result set. For now this is *only* used for a string to place in the footer where the pagination usually is, if specified. Eventually we will open this up to other metadata like column totals, etc.
    - `paginationInfo`: *optional string* If specified, this string will be output in the DynamicList footer in place of the pagination controls. This is currently designed for the "map" results mode, where pagination doesn't make much sense, but it's useful to still display the number of results in the footer. If this s not specific and the DynamicList is in "map" results mode, the pagination will just contain the text "Showing [number_of_results] results", so you only need to specify this should you wish to override that default.

### Example results JSON

```json
{
    "totalResultsCount": 59,
    "pageResultCount": 2,
    "pageCount": 30,
    "page": 5,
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
    ],
    "meta": {
        "paginationInfo": "Showing 2 people from 1 company."
    }
}
```

## Appendix

### Suggest configuration object

- `mode`: *string*, *required*, *one of* `['algolia', 'api', 'options']` - if `'algolia'` I will query Algolia directly, if `'api'` I will query an API using fetch/XHR, if `'options'`, you must provide a definitive list of available options.
- `algoliaConfig`: *object*, *required if* mode is `'algolia'`:
    - `appId`: *string*, *required*
    - `apiKey`: *string*, *required*
    - `indexes`: *array*, *required* - array of indexes to search, must be an array even if only one index is to be searched
    - `filters`: *array* - array of strings that represent filters to "OR" when searching
- `endpoint`: *string*, *required if* mode is `'api'` - URL of endpoint to send request. Typed text will be sent in as `GET` parameter `q` and the expected output will be as above (i.e. just like Algolia).
- `options`: *array* of *objects*, *required if* mode is `'options'`. This is an array of objects which have the following keys:
    - `value`: *string*, *required* - the internal value for the option
    - `label`: *string*, *required* - the label to display for the option

In Algolia mode, the standard way that Algolia returns results is parsed and highlighting, etc. is done as standard. The system expects the following keys to be on each result item at a minimum:

- `value` - the internal ("machine-readable") value for the option (this will be sent in the search API call)
- `label` - the label ("human-readable") to display for the option
- Optionally:
    - `_highlightResult` - I won't go into the details of this as it gets complex - basically the Algolia `_highlightResult` structure - other than to say the fields that make up the keys of this object will be turned from `snake_case` to `Title Caps Case` by converting all underscores to spaces and capitalising each word: `some_field` → `Some Field`, etc.

If in "API" mode, the same goes for the result items, however the endpoint will receive a GET request with an additional parameter `q` (if one already exists in the endpoint provided, it will be overridden by the generated one in the code) that contains the search text. The expected response is a JSON array of suggestions, in the same form as above (i.e. containing `value` and `label` at a minimum, and the optional `_highlightResult` structure.
