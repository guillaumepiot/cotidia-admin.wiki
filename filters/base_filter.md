# Base filter

Example of how to use the base filter:

```python
override_filters = {
            "show_incomplete": admin_filters.ToggleFilter(
                field_name="show_incomplete",
                true_value=Q(status="INCOMPLETE"),
                default_q_obj=~Q(status="INCOMPLETE"),
            ),
            "occurrence__uuid": admin_filters.BaseFilter(field_name="occurrence__uuid"),
        }
```