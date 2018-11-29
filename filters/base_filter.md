# Base filter

Example of how to use the base filter:

```python
from django.db.models import Q

from cotidia.admin import filters as admin_filters
from cotidia.admin.serializers import BaseDynamicListSerializer


class MyModelSerializer(BaseDynamicListSerializer):

    class SearchProvider:
        filters = ["occurrence__uuid"]
        toolbar_filters = ["occurrence__uuid"]
        sidebar_filters = ["occurrence__uuid"]
        override_filters = {
            "occurrence__uuid": admin_filters.BaseFilter(field_name="occurrence__uuid"),
        }
```