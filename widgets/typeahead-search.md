## Usage

Use the template tag `widgets_typeahead_search` to render the form field.

Format:

```
{% widgets_typeahead_search <form_action_url> <lookup_url> <placeholder> <extra_form_group_classes> %}
```

Options:

- `form_action_url`: the endpoint to submit the field value to
- `lookup_url`: the endpoint to submit the current typed text
- `placeholder`: the placeholder text
- `extra_form_group_classes`: classes to add to `form__group` for extra styling

E.g.:

```
{% widgets_typeahead_search '/search' '/lookup' 'Search' 'form__group--boxed' %}
```
