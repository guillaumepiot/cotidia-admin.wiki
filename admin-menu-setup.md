# Admin menu setup

The admin menu is a function that takes the context of the current view. Being called as a template tag originally, it will simply pass its context to each menu instance.

The context is passed as it may be useful for determining things like whether the user is logged in (and, if so, their name) or whether they have items in a shopping basket, etc.

Each application in the project will able to have its own menu, which is pluggable by simply adding `menu.py` in the app top folder. Read the following guide to learn about how to setup the admin menu.

## Loading up menus

By default, the admin menu template tag will go through each installed app and then look for a function called `admin_menu` in `menu.py`. If the app doesn't have it, then it will simply ignore it. Naturally, the menu will appear in the same order as the apps config list them.

Given an app called `cotidia.account`, then the menu will be searched in `cotidia.account.menu` and then try to import the function `from cotidia.account.menu import admin_menu`. Then it will call the function with the context as first argument as such `admin_menu(context)`.

In order to set up a menu, add `menu.py` in your app, and then create the `admin_menu` function that returns a list of menu items as dictionaries. See example below:

```python
from django.urls import reverse


def admin_menu(context):
    request = context["request"]
    return [
        {
            "text": context["SITE_NAME"],
            "url": reverse("dashboard"),
        },
        {
            "text": "Settings",
            "description": "Website settings",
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
            "description": "User management links",
            "icon": "user",
            "align_right": True,
            "nav_items": [
                {
                    "text": "Profile",
                    "url": reverse("account-admin:edit"),
                },
                {
                    "text": "Change password",
                    "url": reverse("account-admin:password_change"),
                },
                {
                    "text": "Logout",
                    "url": reverse("account-admin:logout"),
                }
            ]
        }
    ]
```

Each menu item can have the following attributes:

* `text`: the text display in the menu **(required)**.
* `icon`: the icon to display on the left of the text, must be a Font Awesome type, for example for "fa-plus", add "plus". If no icon is required, simply leave this key out of the dictionary.
* `permissions`: a list of Django permissions to check if the user can see the link. If no permissions are required, either use an empty list (`[]`) or do not include the key in the dictionary.
* `align_right`: if `True` then the menu item will be floated to the right hand side.
* One of  **(required)**:
    * `url`: an absolute URL that the item should link to.
    * `nav_items`: a list of sub items, following the same item structure as defined here. Note that it is possible to nest multiple levels of `nav_items`. However, this is not a currently supported feature, so the actual output may not work well (or at all).

## Menu definition

In the project settings, you can set up the menu organistion using `ADMIN_MENU_DEFINITION`.

For example: 

```python
ADMIN_MENU_DEFINITION = {
    'Booking Management': [
        "akommo",
        "invoice"
    ],
    'Content Management': [
        "accommodation",
        "events",
        "reports",
        "offers",
        "team",
        "cotidia.testimonial",
        "faq",
        "cotidia.cms",
    ],
    'Mail': [
        "cotidia.mail",
    ],
    'Account': [
        "cotidia.account"
    ],

}
```