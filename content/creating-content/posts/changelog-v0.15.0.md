---
layout: libdoc_page
permalink: "{{ libdocConfig.blogSlug }}/{{ page.fileSlug }}/index.html"
tags:
    - post
    - changelog
title: Change log LibDoc v0.15.0
description: Proper per-page language in UI and added real production development URLs
date: 2026-11-25
# ogImageUrl: "https://raw.githubusercontent.com/ita-design-system/ita-medias/refs/heads/main/libdoc-v0.11.0.avif"
---
[Release v0.15.0 on Github](https://github.com/ita-design-system/eleventy-libdoc/releases/tag/0.15.0)

## Features

* [@AlexRadch](https://github.com/AlexRadch):
    * `language` in page front matter now drives every label rendered on that page. Filters and shortcodes read the language from the Liquid context (falling back to `libdocConfig.lang`) and pass it to the sandbox template; page, breadcrumb, tag and blog templates use `pageLang`. Atom entries get their own `xml:lang` from the post's `language`, falling back to the site language. <https://github.com/ita-design-system/eleventy-libdoc/pull/86>
    * Added Russian (`ru`) strings for all 56 UI messages in `_data/libdocMessages.json`. <https://github.com/ita-design-system/eleventy-libdoc/pull/84>
* [Production](/content/configuration/production-url.md) and [development URL](/content/configuration/development-url.md) are now fully functional.
* Minor: Decreased "Edit this page" button size.

## Fixes

* [@AlexRadch](https://github.com/AlexRadch): Improved slugify function and table of content anchors links for better compatibility with i18n <https://github.com/ita-design-system/eleventy-libdoc/pull/81>
* Bad detection method for arrow icon in external links.
