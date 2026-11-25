---
layout: libdoc_page
permalink: configuration/development-url/index.html
eleventyNavigation:
    key: Development URL
    parent: Configuration
    order: 150
title: Development URL - Configuration
description: Optional parameter that defines the development domain URL of your project
tags:
    - configuration
---
**Optional string that is enabled only when the build is NOT in production environment.**

When the website is not in production environment, this parameter allows to define an absolute URL for every link produced by Eleventy instead of root slash `/`. It defines the parameter `baseHref` of the [htmlBase plugin](https://www.11ty.dev/docs/plugins/html-base/)

Example:

```json
{
    "developmentUrl": "http://localhost:8080"
}
```

See also [production URL](/content/configuration/production-url.md)


