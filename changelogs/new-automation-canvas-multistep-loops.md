---
title: New automation canvas + multi‑step loops
author: Joe Johnston
hidden: false
published_at: '2025-10-20T10:29:12.173Z'
type: added
---
To see the full list of changes, check out our releases on [Github](https://github.com/Budibase/budibase/releases).

<Image align="center" src="https://files.readme.io/8938d4f5a55fe8859bb0aced448bc0e67d7be37006d2b25ebd02b28591fcf0e9-CleanShot_2025-10-20_at_11.39.382x.png" />

<br />

**Features**

* New automation canvas built with Svelte Flow – We’ve rebuilt the automation editor on top of Svelte Flow, bringing smoother performance and drag‑and‑drop improvements.
* Layout improvements – Svelte Flow’s layout algorithm provides clearer arrangement of nodes and better auto‑layout when adding or reordering steps ￼.
* Loop over multiple steps – Loop blocks now let you include multiple steps inside a single loop, enabling more complex repeating sequences

**Fixes & improvements**

* Refined node connection behaviour and edge rendering.
* Various bug fixes around drag‑and‑drop and loop step configuration.
* TypeScript refactor – Much of the automation UI has been migrated to TypeScript for improved type safety and maintainability.