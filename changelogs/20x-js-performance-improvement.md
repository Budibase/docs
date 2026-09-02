---
title: 20x performance improvement for JS bindings
author: Joe Johnston
hidden: false
metadata:
  title: 20x JS performance improvement
  image: >-
    https://files.readme.io/4050d55ba66511ca1cbe814a46f8c7546b5b54f0ae5813921ac36f815de252f9-fasterJSBindings.png
published_at: '2025-02-05T16:52:00.000Z'
type: improved
---
<Image align="center" src="https://files.readme.io/ecf52982e3d75b53127c612d90be73622433a5dc1144640f906dbe9818e58580-fasterJSBindings.png" />

App speed is an obsession within Budibase. While we try to pay attention to performance when adding new functionality, regressions and unoptimized codepaths do happen. 

This time around, the opposite has occurred. Whilst delivering a different feature, we discovered an opportunity to optimize performance for JS bindings within the design section. 

The change included forking vm-browersify to reduce its resource usage.

## The result

When running tests, we used a repeater to display 1000 components, each containing 1 JS binding, and the render time went from **32.8 seconds to 1.4 seconds**. This enhancement dramatically improves the performance of JS bindings.