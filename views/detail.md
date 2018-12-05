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
https://code.cotidia.com/cotidia/admin/blob/master/cotidia/admin/views/generic.py)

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
- `model`: the model we want to display in the list.

### Optional attributes:

- `permission_required`: the permission required by the logged in user to access the list. 
- `template_name`: the custom (project level) template required to display the list.
- `template_type`: only applies if the template name is not overridden. Options are: `fluid` or `centered`.

### Display types:

You can decide to display specific fields with a preset HTML markup:

- `currency`: output a pound symbol before the value and format the number using `intcomma`. 
- `percent`: prepend the value with `%`.
- `number`: verbatim.
- `email`: output email link.
- `link`: output anchor link.
- `image`: output image tag.

Example:

```python
{
    "label": "Active",
    "field": "active",
    "display_type": "image"
}
```

## Fieldset actions

You can add a custom action at the bottom of a fieldset, using the `actions` parameter. It must be a list dictionary.

Example action dict:

```python
'actions': [
    {
        'label': 'Add item',
        'url': '/some/url',
        'class': 'btn--create'
    }
]
```

```python
class ExampleDetail(AdminDetailView):
    def get_fieldsets(self):
        fieldsets = self.fieldsets.copy()

        obj = self.get_object()

        fieldsets.append(
            {
                'legend': "People",
                'template_name': "admin/account/user/profile.html",
                'actions': [
                    {
                        'label': "Add item",
                        'url': reverse('example-admin:item-add', kwargs={'user_id': obj.id}),
                        'class': "btn--create",
                    }
                ]
            }
        )
        return fieldsets
```

## URL rule

The detail url view can support both ID and UUID as primary lookup. In order for this to work, we must have a non-restrictive (e.g. regex) url path so both an `int` and `uuid` can be passed. The detail view will then handle logic of figuring out which one to use.

Example:

```python
urlpatterns = [
   path("<pk>", InvoiceDetail.as_view(), name="invoice-detail"),
]
```
