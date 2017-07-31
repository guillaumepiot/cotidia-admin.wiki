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