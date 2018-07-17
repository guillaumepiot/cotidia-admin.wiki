# Multiple select lookup

Changes a multiple option selector (such as `CheckboxMultipleSelect`) to a lookup input fields with a list of selected items.

## Use the `LookupSelectMultiple` widgets

From `cotidia.admin.widgets` we specify the `LookupSelectMultiple` inside the form field:

```python
from django import forms

from betterforms.forms import BetterModelForm

from lender.models import Product

from account.models import Profile
from cotidia.admin.widgets import LookupSelectMultiple


class Form(BetterModelForm):
    associated_profiles = forms.ModelMultipleChoiceField(
        widget=LookupSelectMultiple(
            attrs={
                'app_label': 'nativefinanceaccount',
                'model_name': 'profile',
                'placeholder': "Search users"
            }
        ),
        queryset=Profile.objects.all(),
        required=False
    )

    class Meta:
        model = Product
```