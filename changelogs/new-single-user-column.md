---
title: New single user column 👤
author: Jamie Birss
hidden: false
published_at: '2024-05-15T12:38:05.502Z'
type: added
---
<Image align="center" src="https://files.readme.io/985348a-single-user-column.png" />

We have introduced a single-user column to Budibase, offering a more intuitive way to manage values through bindings. The old multi-user column, previously named **“User”** has been renamed **“Multi user”**, and the new single-user column is now called **“Single user.”**

Previously, to display the user's name of an Assigned To column, the binding would have been:

`{{ row.Assigned To.0.name }}`  (note the .0. )

This has now been simplified to:

`{{ row.Assigned To.name }}`