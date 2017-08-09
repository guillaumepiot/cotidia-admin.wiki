# Template toolbar buttons

A set of template tags to render toolbar buttons.

> You will need to import `admin_toolbar_tags` first to make the toolbar button tags available in the context.

```
{% load admin_tags %}
```

## Action buttons

Tag name: `toolbar_action_button`

Attributes:

- `app_label` *required*: the name of the app (lowercase)
- `model_name` *required*: the name of the model (lowercase)
- `action` *required*: one of the following option `add`, `change` or `delete`
- `text` *required*: the text to display in the button
- `object_id` *optional*: the id of the object to change or delete

```html
{% load admin_tags %}
{% block toolbar %}
    {% toolbar_action_button app_label model_name "add" "Add item" %}
    {% toolbar_action_button app_label model_name "change" "Change item" 1 %}
    {% toolbar_action_button app_label model_name "delete" "Delete item" 1 %}
{% endblock toolbar %}
```
    

## Custom buttons

Tag name: `toolbar_custom_button`

Attributes:

- `url` *required*: the url to link to
- `text` *required*: the text to display in the button
- `permission` *optional*: the permission required to see the button. E.g. `app.add_modelname`. Leave blank `""` if no permission is required and you need to specify an icon or classname.
- `icon` *optional*: the Font Awesome icon classname. For example, use `plus` for class "fa-plus"
- `classname` *optional*: the Sixteen button classname. For example, use `delete` for class "btn--delete"

```html
{% load admin_toolbar_tags %}
{% block toolbar %}
    {% toolbar_custom_button "/admin" "Download CSV" %}
    {% toolbar_custom_button "/admin" "Import CSV" "team.add_team" "plus" %}
    {% toolbar_custom_button "/admin" "Delete all" "" "trash" "delete" %}
{% endblock toolbar %}
```