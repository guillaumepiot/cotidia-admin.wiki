# Admin settings

### `ADMIN_MENU_DEFINITION`

*Default: {}*

Specifies a list of application to display in the menu. It will look for a `menu.py` file in each app and display in the same order as it is specified.

Example:

```python
ADMIN_MENU_DEFINITION = {
    "Menu": ["myproject", "cotidia.account"],
    "Mail": ["cotidia.mail"],
    "Actionable": ["cotidia.actionable"],
}
```