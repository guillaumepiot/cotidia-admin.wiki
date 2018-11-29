### Toggle filter
Display type: `boolean`

The base filter for toggle filters

Kwargs:
- `true_value` - The q_obj to use if true is passed
- `false_value` - The q_obj to use if false is passed
- `default_q_obj` - The q_obj to use if there is no filter (inherited from base filter)

There are also `get_true_value` and `get_false_value` methods that can be used for more
specialised queries

Currently the frontend doesn't have a way of specifying between False and no
filter, so for now we should use default_q_object to get a on/off behaviour


```python
from django.db.models import Q

from cotidia.admin import filters as admin_filters


class SearchProvider:
    override_filters = {
        'client_is_friendly': admin_filters.ToggleFilter(
            field_name="is_friendly",
            true_value=Q(description__icontains="friendly"),
            default_q_obj=Q(description__icontains="angry")
        )
    }
```

Using negative filtering:

```python
from django.db.models import Q

from cotidia.admin import filters as admin_filters


class SearchProvider:
    filters = ["show_incomplete"]
    toolbar_filters = ["show_incomplete"]
    sidebar_filters = ["show_incomplete"]
    override_filters = {
            "show_incomplete": admin_filters.ToggleFilter(
                field_name="show_incomplete",
                true_value=Q(status="INCOMPLETE"),
                default_q_obj=~Q(status="INCOMPLETE"),
            )
        }
```