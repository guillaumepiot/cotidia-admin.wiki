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
https://code.cotidia.com/cotidia/admin/blob/master/cotidia/admin/views/generic.py)

```python
from cotidia.admin.views import AdminListView

from cotidia.team.models import Team


class TeamList(AdminListView):
    columns = (
        # ('Column header', 'Model attr', 'Alias (use for custom template)'),
        ('Name', 'name', 'template_alias'),
        ('Date Created', 'created_at'),
        ('Active', 'active'),
        ('Email', 'user.email', 'email'),
    )
    model = Team
```

### Required attributes:

- `columns`: a tuple specifying which field we want to display in each table column. The first item is the field **display name**, the second item if the **attribute name** and the third *optional* is the **alias name** used to retrieve a custom template e.g. `alias.html`.
- `model`: the model we want to display in the list.

### Optional attributes:

- `permission_required`: the permission required by the logged in user to access the list. 
- `template_name`: the custom (project level) template required to display the list.
- `template_type`: only applies if the template name is not overridden. Options are: `fluid`, `padded` or `centered`.
- `row_click_action`: the behaviour when a row is clicked: `update` (default) or `detail`.
- `row_actions`: which action to have on the item row. Options are: `view`, `update` and `delete`.

Example with defaults:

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

## Custom column templates

If you wish to render a column value using a custom template, you can create a template with the following format:

`admin/<app_label>/<model_name>/columns/<column_name>.html`

For example, for the `status` attribute of the `Page` model in the `CMS` app, the file path should be:

`admin/cms/page/columns/status.html`

The template should **only** output the value, with no table html code. For example:

```html
{% if object.status == 'APPROVAL_NEEDED' %}
    <span class="label label--warning">
        {{object.status_verbal}}
    </span>
{% elif object.status == 'PUBLISHED' %}
    <span class="label label--success">
        {{object.status_verbal}}
    </span>
{% else %}
    <span class="label">
        {{object.status_verbal}}
    </span>
{% endif %}
```

## Add filters

Create a filterset using `django_filters`:

```python
class PageFilter(django_filters.FilterSet):
    display_title = django_filters.CharFilter(
        lookup_expr="icontains",
        label="Title"
    )

    class Meta:
        model = Page
        fields = ['display_title']
```

Then, include that filter in the view attributes:

```python
class PageList(AdminListView):
    ...
    filterset = PageFilter
```

### Custom filter queryset

If you wish to have a custom filter query, for example filtering name looking up both first name and last name, you can pass a `method` argument to a field, with reference to the custom filter method.

```python
class MemberFilter(django_filters.FilterSet):
    name = django_filters.CharFilter(
        label="Name",
        method="filter_name"
    )

    class Meta:
        model = Member
        fields = ['name', 'active']

    def filter_name(self, queryset, name, value):
        return queryset.filter(
            Q(first_name__icontains=value) |
            Q(last_name__icontains=value)
        )
```

## Actions

* Create an action method that take the object as argument.
* Declare this action in the `actions` list.

```python
class TeamList(AdminListView):
    actions = ["delete_item"]

    def delete_item(self, object):
        object.delete()

    delete_item.action_name = "Delete application"

```