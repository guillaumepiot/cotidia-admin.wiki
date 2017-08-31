# Detail view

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

We inherit from `AdminListView` in `cotidia.admin.views` to create our view. `AdminDetailView` already does the authentication work and also set some generic context data. Reference [AdminDetailView](
https://code.cotidia.com/cotidia/admin/blob/master/cotidia/admin/views/generic.py#L6)

```python
from cotidia.admin.views import AdminDetailView

from cotidia.team.models import Team


class TeamDetail(AdminDetailView):
    model = Team
    fieldsets = [
        {
            "legend": "Team details",
            "fields": [
                [
                    {
                        "label": "Name",
                        "field": "name",
                    },
                    {
                        "label": "Active",
                        "field": "active",
                    }
                ]
            ]
        },
        {
            "legend": "People",
            "template_name": "admin/team/team/people.html"
        }
    ]
```

### Required attributes:

- `fieldsets`: a dictionary specifying the data to be displayed on the detail page.
- `model`: the model we want to display in the list

### Optional attributes:

- `permission_required`: the permission required by the logged in user to access the list. 
- `template_name`: the custom (project level) template required to display the list
- `template_type`: only applies if the template name is not overridden. Options are: `fluid` or `centered`.