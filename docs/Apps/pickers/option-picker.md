---
title: Options picker
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Use the Options Picker to let a user select a single value from a list.

Add it inside a [Form](doc:forms).

## Option sources

You can populate options from:

* Schema
* Data provider
* Custom options

## Use schema options

Use schema options when the values are stored on the form's table schema.

This works best for static values that do not change often.

## Use a data provider

Use a [Data provider](doc:data-provider) when the options should come from
another datasource.

You need a provider, a label column, and a value column.

## Use custom options

Use custom options when you want to define the labels and values manually.

This is useful for public forms, API-driven values, and other custom workflows.

## Other settings

* Autocomplete
* Radio button type
* Horizontal layout
* Field
* Name
* Placeholder
* Default value
* Disabled
* Validation

## Styling

When **Radio button type** is enabled, a **Customization** section appears in the **Styles** tab with color controls:

* **Label color** - The color of the radio option label text.
* **Background color** - The background color of the radio button circle.
* **Border color** - The border color of the unselected radio button circle.
* **Selected color** - The border and fill color of the selected radio button circle.
* **Selected hover color** - The hover color of the selected radio button circle.

## Related pages

* [Forms](doc:forms)
* [Multi-select picker](doc:multi-select-picker)
* [Relationship picker](doc:filter-by-relationships)
* [Bindings](doc:bindings)
