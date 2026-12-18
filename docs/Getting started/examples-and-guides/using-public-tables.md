---
title: Using public tables
excerpt: Understand the risks of public table access and choose a safer way to collect or show data
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

Setting a table's **Access** to **Public user** makes its data available to people who have not signed in. In the table Access control, this grants the public role both read and write access. Public users may be able to read rows and change stored data, even when your app's screens do not show those actions.

Avoid making a table public just to add a form or display part of its data. A public table can expose information you did not intend to share, including rows added later. It also lets untrusted users change data. Screen visibility is not a substitute for table permissions.

## Collect submissions without exposing the table

Keep the table restricted and use a public screen with a form. Have the form call an automation that accepts only the fields you need, checks the submitted values, and creates a row in the restricted table. The public user can run that automation without direct access to the table.

Follow [Create a secure public form](doc:public-form) for the setup steps. Review the automation's inputs and actions before publishing it; they define what a public user can submit.

## Show selected data to signed-in users

Keep the source table restricted. Create a [view](doc:views) with filters for the rows and hidden columns for the fields you intend to show. Set the view's **Access** to the intended signed-in role and check both its read and write permissions. A view limits the data returned through that view without making the source table public.

Do not set a view's **Access** to **Public user** just to create a read-only public display. The Builder Access control grants that role both read and write access to the view. A screen with no edit button does not enforce read-only access.

For signed-out visitors, use static content for information that changes rarely. For live data from an external database, use a narrowly scoped read-only query backed by a database account that cannot write, and return only approved rows and fields. Review the query's public access separately before publishing it.

## Check access before publishing

1. Check that the source table's **Access** is restricted, unless every row and field is safe to share and public changes are intentional.
2. Review the form automation or view for the exact data and actions it exposes. Check related resources, including queries, separately.
3. Test a public form or query as a signed-out user. Confirm it exposes only the intended action or data, and that the restricted table cannot be read or changed directly. For a restricted view, test with a user in the intended role and one without it.

If a table is already public, change its **Access** to a restricted role and review any public views, queries, screens, and automations that use it. Restricting the table prevents future direct access; it cannot undo data that someone has already read or copied.
