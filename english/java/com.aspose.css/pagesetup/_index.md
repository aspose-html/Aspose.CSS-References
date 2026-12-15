---
title: "PageSetup Class"
second_title: "Aspose.CSS for Java API Reference"
description: "API page geometry. Fallback paper is A4 portrait with zero margins. Side-specific pages override getAnyPage(); getFirstPage() wins on page one; the first page is a right page."
type: "docs"
weight: 350
url: "/java/com.aspose.css/pagesetup/"
---
## PageSetup class

API page geometry. Fallback paper is A4 portrait with zero margins. Side-specific pages override [getAnyPage()](getanypage/#getanypage); [getFirstPage()](getfirstpage/#getfirstpage) wins on page one; the first page is a right page.

```java
public final class PageSetup
```

## Constructors

| Name | Description |
| --- | --- |
| [PageSetup](pagesetup/#pagesetup)() | Initializes a new instance of the PageSetup class. |

## Methods

| Name | Description |
| --- | --- |
| [getAnyPage](getanypage/#getanypage)() | Every page. Default null. |
| [getAtPagePriority](getatpagepriority/#getatpagepriority)() | True (default): the document's @page values win over these; false: these win. Values left null never erase the document's. |
| [getFirstPage](getfirstpage/#getfirstpage)() | Page one. Default null. |
| [getLeftPage](getleftpage/#getleftpage)() | Left pages. Default null. |
| [getPaginationMode](getpaginationmode/#getpaginationmode)() | Cut (default) slices one layout into pages; Fragmentation lays the document out in pages. |
| [getRightPage](getrightpage/#getrightpage)() | Right pages. Default null. |
| [setAnyPage](setanypage/#setanypage_page)(Page) | Every page. Default null. |
| [setAtPagePriority](setatpagepriority/#setatpagepriority_boolean)(boolean) | True (default): the document's @page values win over these; false: these win. Values left null never erase the document's. |
| [setFirstPage](setfirstpage/#setfirstpage_page)(Page) | Page one. Default null. |
| [setLeftPage](setleftpage/#setleftpage_page)(Page) | Left pages. Default null. |
| [setPaginationMode](setpaginationmode/#setpaginationmode_paginationmode)(PaginationMode) | Cut (default) slices one layout into pages; Fragmentation lays the document out in pages. |
| [setRightPage](setrightpage/#setrightpage_page)(Page) | Right pages. Default null. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
