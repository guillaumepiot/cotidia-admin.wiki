# Cotidia Admin user guide

This wiki describes how to implement the Cotidia Admin into a new backend project. In itself, Cotidia Admin only provide the tools necessary to create views and generate pages from generic templates. It is designed to be fully customisable on the project level, while provided all the features necsessary to build a basic yet functional admin interface.

The UI is using Sixteen for styling, although a dedicate set of styles is created for the admin.

## Admin views

- [List view](views/list)
- [Dynamic List View](views/dynamic-list)
- [New Dynamic List View](views/dynamic-list-new)
- [New Dynamic List Filters](dynamic-list-view-filters)
- [Detail view](views/detail)
- [Add view](views/add)
- [Update view](views/update)
- [Delete view](views/delete)
- [Export view (CSV/PDF)](views/export)

## Templates

- [Toolbar buttons](templates/toolbar-buttons)

## Templates tags

- [Form tags](templates/form-tags)
- [List tags](templates/list-tags)
- [Toolbar tags](templates/toolbar-tags)
- [Menu tags](templates/menu-tags)

## Menu

- [Admin menu setup](admin-menu-setup)
- [Shortcuts](shortcuts)
- [Global search](global-search)
- [Theming menu](menu-theme)

## Widgets

- [Typeahead search](widgets/typeahead-search)
- [Multiple select lookup](widgets/multiple-select-lookup)

## Settings

- `ADMIN_MENU_DEFINITION` *(default: {})*: specify a list of application in the order to appear in the menu

## Signals

- [Admin signals](admin-signals)

## Management Commands
- [generatemodelmanagement](generatemodelmanagement)

## Dynamic List JS Spec

- [Docs](Dynamic-List-JS-Spec)
