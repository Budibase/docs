---
title: Custom CSS
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: kba_5hagy
  robots: index
next:
  description: ''
---
Use custom CSS when you need to override the default styling of a component.

## Add custom CSS to a component

1. Select the component
2. Open the `Styles` tab in the settings panel
3. Select `Edit custom CSS`
4. Enter inline CSS for the component

Custom CSS here applies only to that component.

Selectors are not supported in this field.

## Add CSS selectors

You can assign custom CSS classes and HTML IDs to a component in the `Styles` tab under **CSS selectors**:

* **CSS classes**: Enter one or more class names separated by spaces or commas (for example, `my-component`).
* **HTML ID**: Enter a unique ID without spaces (for example, `my-component-id`). IDs in repeaters are duplicated, so use a CSS class instead when styling repeated components.

These attributes are applied directly to the component root element, allowing you to target components with custom rules in global styles or link to them using HTML ID anchors.

## Apply global styles

Use an [Embed](doc:embed) component when you need page-wide CSS selectors.

Add a `<style>` tag inside the Embed component and place it where the styles should load.

## Use bindings

You can use bindings to set CSS values dynamically.

This is useful when styling depends on app state or other runtime values.

## Use conditions

Use [Conditional UI](doc:conditions) when you want to change a setting or hide a component based on logic instead of CSS.
