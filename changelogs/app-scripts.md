---
title: App scripts
author: Joe Johnston
hidden: false
metadata:
  image: >-
    https://files.readme.io/ebf9201a2c1c9f273d3ffca20cb660a3dd8f055563a9a7a48081bc1c74e247e7-app_scripts.png
published_at: '2025-03-26T13:33:00.000Z'
type: added
---
<Image align="center" src="https://files.readme.io/8308a81a4e86bab41ec989d55df99f76280633a517dd0556b94bbf1a6d4ba2da-app_scripts.png" />

Budibase Enterprise now supports injecting custom scripts directly into your applications. This feature enables advanced customization and integration with third-party libraries and services.

Often, you want to inject JavaScript snippets into all pages of your site, either in the head or at the end of the body tag. Most analytics providers, font services, and A/B testing services will give you an HTML snippet and ask you to add it to every page on your site. Budibase now lets you do this from the app settings interface.

**Technical Details:**

* Configuration is managed within the application settings, allowing for granular control.
* Refer to the documentation for implementation details: [https://docs.budibase.com/docs/app-scripts](https://docs.budibase.com/docs/app-scripts)
* See the pull request for implementation details:  [https://github.com/Budibase/budibase/pull/15762](https://github.com/Budibase/budibase/pull/15762)