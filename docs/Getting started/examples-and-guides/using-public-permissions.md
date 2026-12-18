---
title: Using public permissions
excerpt: Understand the risks of public access to tables, views, and queries and choose safer ways to share data
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

Public permissions let people use a resource without signing in. Review them on tables, views, and queries separately: restricting one resource does not automatically restrict another.

Setting a table's **Access** to **Public user** grants the public role both read and write access. Public users may be able to read rows and change stored data, even when your app's screens do not show those actions. Setting a view's **Access** to **Public user** also grants read and write access through that view. A public query can be run by anyone; what it exposes or changes depends on the query.

Avoid making a table public just to add a form or display part of its data. A public table can expose information you did not intend to share, including rows added later. It also lets untrusted users change data. Screen visibility is not a substitute for table permissions.

## Collect submissions without exposing the table

Keep the table restricted and use a public screen with a form. Have the form call an automation that accepts only the fields you need, checks the submitted values, and creates a row in the restricted table. The public user can run that automation without direct access to the table.

Follow [Create a secure public form](doc:public-form) for the setup steps. Review the automation's inputs and actions before publishing it; they define what a public user can submit.

## Show selected data to signed-in users

Keep the source table restricted. Create a [view](doc:views) with filters for the rows and hidden columns for the fields you intend to show. Set the view's **Access** to the intended signed-in role and check both its read and write permissions. A view limits the data returned through that view without making the source table public.

Do not set a view's **Access** to **Public user** just to create a read-only public display. A screen with no edit button does not enforce read-only access.

For signed-out visitors, use static content for information that changes rarely. For live data from an external database, a narrowly scoped public read-only query can return only approved rows and fields. Back it with a database account that cannot write, and review its inputs and output before publishing it.

## Review public queries

Anyone can run a query with **Public user** access, even outside the screens where your app uses it. Check its function and parameters. A query that writes data may let callers change records; a read query may reveal more rows or fields than a screen displays. Use a dedicated database account with only the permissions the query needs, limit the data returned, and validate any values callers can supply. Keep the query restricted if signed-out users do not need it.

## Check access before publishing

1. Check that each table and view is restricted, unless every accessible row and field is safe to share and public changes are intentional.
2. Review the form automation or query for the exact data and actions it exposes. Check related resources separately.
3. Test a public form or query as a signed-out user. Confirm it exposes only the intended action or data, and that the restricted table cannot be read or changed directly. For a restricted view, test with a user in the intended role and one without it.

If a table, view, or query is already public, change its **Access** to a restricted role and review any public resources that use it. Restricting access prevents future direct use; it cannot undo data that someone has already read or copied.
