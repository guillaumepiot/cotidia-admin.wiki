# Admin settings

### `ADMIN_MENU_DEFINITION`

*Default:* `{}`

Specifies a list of application to display in the menu. It will look for a `menu.py` file in each app and display in the same order as it is specified.

Example:

```python
ADMIN_MENU_DEFINITION = {
    "Menu": ["myproject", "cotidia.account"],
    "Mail": ["cotidia.mail"],
    "Actionable": ["cotidia.actionable"],
}
```

### `ADMIN_SHOW_DEFAULT_MENU`

*Default:* `True`

Automatically pull menu from all apps if not added in the menu definition.

### `ADMIN_DETAIL_CURRENCY`

*Default:* `"&pound;"`

When using a currency display type on a detail view, use this symbol for currency.

### `ADMIN_MAX_SUBSERIALIZER_DEPTH`

*Default:* `4`

The number of acceptable sub-serializer children in a `BaseDynamicListSerializer`.

### `ADMIN_SHORTCUTS`

*Default:* `[]`

A list of URLs to display in the toolbar.

### `ADMIN_SHORTCUTS_TEXT`

*Default:* `Add`

The text to use for the shortcut button (drop-down).

### `ADMIN_GLOBAL_SEARCH`

*Default:* `[]`

A list of models and respective fields to search by from the toolbar.

Example:

```python
ADMIN_GLOBAL_SEARCH = [
    {
        "model": "booking.Booking",
        "fields": ["first_name", "last_name", "email", "spiritual_name", "reference"],
    },
    {"model": "course.Course", "fields": ["title"]},
    {"model": "course.Occurrence", "fields": ["course__title"]},
]
```

Display value: by default it will use `model.__str__()` method but you can create your own. It needs to be called `model.search_repr()` and will automatically get used if it exists.

### `ADMIN_SITE_LOGO`

*Default:* `None`

Provide a path for a logo to display instead of the site name text.

### `ADMIN_SHOW_BRANDING`

*Default:* `True`

Show the Cotidia.Connect branding.