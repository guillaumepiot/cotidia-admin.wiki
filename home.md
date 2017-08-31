# Cotidia Admin user guide

This wiki describes how to implement the Cotidia Admin into a new backend project. In itself, Cotidia Admin only provide the tools necessary to create views and generate pages from generic templates. It is designed to be fully customisable on the project level, while provided all the features necsessary to build a basic yet functional admin interface.

The UI is using Sixteen for styling, although a dedicate set of styles is created for the admin.

## Creating views

- [List view](views/list)
- [Detail view](views/detail)
- [Add view](views/add)
- [Update view](views/update)
- [Delete view](views/delete)

## Templates

- [Toolbar buttons](templates/toolbar-buttons)

## Templates tags

- [Form tags](templates/form-tags)
- [List tags](templates/list-tags)
- [Menu tags](templates/menu-tags)
- [Toolbar tags](templates/toolbar-tags)

## Menu

Each application in the project will able to have its own menu, which is pluggable by simply adding `menu.py` in the app top folder. Read the following guide to learn about how to setup the admin menu.

- [Admin menu setup](admin-menu-setup)