# List tags

## get_admin_url(*app_label, model_name, url_type, obj*)

Returns the formatted url for a specific admin page.

- `app_label`: app label
- `model_name`: model name
- `url_type`: "list", "detail", "add", "change", "delete"
- `obj`: object instance (only required for "detail", "change" and "delete")