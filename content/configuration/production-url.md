---
layout: libdoc_page
permalink: configuration/production-url/index.html
eleventyNavigation:
    key: Production URL
    parent: Configuration
    order: 150
title: Production URL - Configuration
description: Optional parameter that defines the production domain URL of your project
tags:
    - configuration
---
**Optional string that is enabled only when the build is in production environment.**

This parameter allows to define an absolute URL for every link produced by Eleventy instead of root slash `/`. It defines the parameter `baseHref` of the [htmlBase plugin](https://www.11ty.dev/docs/plugins/html-base/)

This parameter affects Atom feed URL, it is highly recommended to set it properly through the [settings.json configuration](/content/configuration/index.md) to make Atom feed work.

Example:

```json
{
    "productionUrl": "https://myapp.com"
}
```

See also [development URL](/content/configuration/development-url.md)


