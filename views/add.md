# Add view

When creating a new model list view in a project, the view file must organised in the following fashion:

```
<app>/
  views/
    admin/
      <model>.py
```

So for example, if we have a `Task` model inside the `Schedule` app, then the hierarchy will be as follows:

```
schedule/
  views/
    admin/
      task.py
```

## Create the view class

We inherit from `AdminListView` in `cotidia.admin.views` to create our view. `AdminCreateView` already does the authentication work and also set some generic context data. Reference [AdminCreateView](
https://code.cotidia.com/cotidia/admin/blob/master/cotidia/admin/views/generic.py#L6)

```python
from cotidia.admin.views import AdminCreateView

from cotidia.team.models import Team
from cotidia.team.forms.admin.team import TeamAddForm


class TeamCreate(AdminCreateView):
    model = Team
    form_class = TeamAddForm
```

### Example form

```python
from django import forms

from betterforms.forms import BetterModelForm

from team.models import Team


class TeamAddForm(BetterModelForm):

    name = forms.CharField(max_length=255, help_text='Must be unique.')
    active = forms.BooleanField(required=False)

    class Meta:
        model = Team
        fields = ["name", "active"]
        fieldsets = (
            ('info', {'fields': ('name', 'active'), 'legend': 'Team details'}),
        )
```

### Required attributes:

- `form_class`: a ModelForm with fields to add.
- `model`: the model we want to display in the list

### Optional attributes:

- `permission_required`: the permission required by the logged in user to access the list. 
- `template_name`: the custom (project level) template required to display the list
- `template_type`: only applies if the template name is not overridden. Options are: `fluid` or `centered`.