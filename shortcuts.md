You can add shorcuts from the main menu by adding a setting to your project:

```python
from django.core.urlresolvers import reverse_lazy

ADMIN_SHORTCUTS = [
    {
        "url": reverse_lazy("lender-admin:lender-add"),
        "label": "+ Add lender",
    },
    {
        "url": reverse_lazy("invest-admin:investment-add"),
        "label": "+ Add loan",
    },
]
```

This will generate a select field in the menu, and go to the url when the option is selected.