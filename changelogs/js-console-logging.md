---
title: JS Console Logging
author: Joe Johnston
hidden: false
metadata:
  image: >-
    https://files.readme.io/7b6bb7169dc5f517150a9f947ca21fcafdfc548f73c0893fd1753700f7d30bec-consoleLog.png
published_at: '2025-02-06T09:45:00.000Z'
type: added
---
<Image align="center" src="https://files.readme.io/746f226895dca209d56f58ccc9d575e3978f4898918d18c8bc3c3e771ed91b28-consoleLog.png" />

Introducing console.log type functions within JavaScript bindings, enhancing the developer experience by providing previewable logs directly in the platform.

## Key Features:

**Previewable Logs**: console.log, console.warn, and console.error calls within JavaScript bindings are now displayed in the preview pane. This allows developers to debug and understand binding behavior before deployment.

**Distinct Log Levels**: console.warn and console.error messages are visually differentiated from regular console.log messages, improving readability and highlighting potential issues.

**Comprehensive Formatting**: The implementation supports comma-separated log statements and correctly displays different data types, including proper highlighting for JSON objects.

**Frontend-Only Logging (Initial**): Currently, all logging is handled on the frontend. This means logs are visible when previewing formulas or automation bindings (where preview is supported). Backend logging is not yet implemented.

**Design to App Preview Persistence**: Logs generated in the design section will persist and be visible when previewing the actual application. This enables you to effectively debug binding evaluations within a realistic app preview.