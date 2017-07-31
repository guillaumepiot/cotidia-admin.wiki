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