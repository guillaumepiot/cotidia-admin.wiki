# Admin menu setup

The admin menu is a function that takes the context of the current view. Being called as a template tag originally, it will simply pass its context to each menu instance.

## Loading up menus

By default, the admin menu template tag will go through each installed app and then look for a function called `admin_menu` in `menu.py`. If the app doesn't have it, then it will simply ignore it. Naturally, the menu will appear in the same order as the apps config list them.

Given an app called `cotidia.account`, then the menu will be searched in `cotidia.account.menu` and then try to import the function `from cotidia.account.menu import admin_menu`. Then it will call the function with the context as first argument as such `admin_menu(context)`.

In order to setup a menu, add `menu.py` in your app, and then create the `admin_menu` function that returns a list of menu organised in dictionaries. See example below:

```python
from django.core.urlresolvers import reverse


def admin_menu(context):
    request = context["request"]
    return [
        {
            "text": context["SITE_NAME"],
            "url": reverse("dashboard"),
        },
        {
            "icon": "wrench",
            "align_right": True,
            "nav_items": [
                {
                    "text": "Users",
                    "url": reverse("account-admin:user_list"),
                    "permissions": ["account.add_user", "account.change_user"],
                },
                {
                    "text": "Roles",
                    "url": reverse("account-admin:group_list"),
                    "permissions": [
                        "perms.auth.add_group",
                        "perms.auth.change_group"
                    ],
                }
            ]
        },
        {
            "text": str(request.user),
            "align_right": True,
            "nav_items": [
                {
                    "text": "Profile",
                    "url": reverse("account-admin:edit"),
                    "permissions": [],
                },
                {
                    "text": "Change password",
                    "url": reverse("account-admin:password_change"),
                    "permissions": [],
                },
                {
                    "text": "Logout",
                    "url": reverse("account-admin:logout"),
                    "permissions": [],
                }
            ]
        }
    ]
```

Each menu item accept the following attributes:

*  `text`: the text display in the menu **(required)**.
*  `url`: the menu link to **(required if no sub items)**.
*  `icon`: the icon to display on the left of the text, must be a Font Awesome type, for example for "fa-plus", add "plus".
*  `permissions`: a list of Django permissions to check if the user can see the link, leave an empty list `[]` if no permissions are required.
*  `align_right`: if `True` then the menu item will be floated to the right hand side.
*  `nav_items`: a list of sub items, following the same item structure.