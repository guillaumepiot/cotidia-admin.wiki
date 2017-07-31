# List view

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

We inherit from `AdminListView` in `cotidia.admin.views` to create our view. `AdminListView` already does the authentication work and also set some generic context data. Reference [AdminListView](
https://code.cotidia.com/cotidia/admin/blob/master/cotidia/admin/views/generic.py#L6)

```python
from cotidia.admin.views import AdminListView


class TeamList(AdminListView):
    columns = (
        ('Name', 'name'),
        ('Date Created', 'created_at'),
        ('Active', 'active'),
    )
    model = Team
```

### Required attributes:

- `columns`: a tuple specifying which field we want to display in each table column. The first item is the field **display name** and the second item if the **attribute name**.
- `model`: the model we want to display in the list

### Optional attributes:

- `columns`: a tuple specifying which field we want to display in each table column. The first item is the field **display name** and the second item if the **attribute name**.
- `model`: the model we want to display in the list
- `permission_required`: the permission required by the logged in user to access the list
- `template_name`: the custom (project level) template required to display the list

```python
from cotidia.admin.views import AdminListView


class TeamList(AdminListView):
    columns = (
        ('Name', 'name'),
        ('Date Created', 'created_at'),
        ('Active', 'active'),
    )
    model = Team
    permission_required = 'team.change_team'
    template_name = 'admin/team/team/team_list.html'
```