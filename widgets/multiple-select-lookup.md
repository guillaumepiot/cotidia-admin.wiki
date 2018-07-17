# Multiple select lookup

Changes a multiple option selector (such as `CheckboxMultipleSelect`) to a lookup input fields with a list of selected items.

## Set up the form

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

The following `attrs` are passed from the widget declaration:

- `app_label`: The app label
- `model_name`: the model name
- `paceholder`: optional placeholder

## Add the lookup field to the model

In order to know how to query the database, we must specify the lookup fields on the model level. For that purpose, we use a `LookupProvider` class.


Example:
```python
from cotidia.core.models import BaseModel


class Profile(BaseModel):
    user = models.OneToOneField(User, on_delete=models.CASCADE

    class LookupProvider:
        lookup_fields = [
            'user__first_name',
            'user__last_name',
            'user__email',
        ]
```