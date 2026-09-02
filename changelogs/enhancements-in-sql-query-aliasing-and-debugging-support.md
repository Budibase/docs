---
title: Enhancements in SQL Query Aliasing and Debugging Support
author: Budibase
hidden: false
published_at: '2024-03-01T16:28:00.000Z'
---
In the latest 2.21.0 release, we've introduced significant improvements to SQL query aliasing. This enhancement simplifies the complexity and reduces the size of the SQL queries generated for databases when using DS+. A critical fix included in this release addresses the limitation with SQL tables having long names, which previously led to exceeding character limits in SQL queries. 

We have also introduced a new environment variable, SQL\_LOGGING\_ENABLE, for self-hosted users. This addition allows users to view the SQL queries Budibase is executing on their SQL databases.