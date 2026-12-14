---
title: "ResourceSettings Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Resource policy: network, a caller loader, allowed origins and file roots, headers."
type: "docs"
weight: 440
url: "/java/com.aspose.css/resourcesettings/"
---
## ResourceSettings class

Resource policy: network, a caller loader, allowed origins and file roots, headers.

```java
public final class ResourceSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [ResourceSettings](resourcesettings/#resourcesettings)() | Initializes a new instance of the ResourceSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [getAllowedFileRoots](getallowedfileroots/#getallowedfileroots)() | Directories file resources may come from. A file source grants its own directory; string and stream sources grant none. Default empty. |
| [getAllowedOrigins](getallowedorigins/#getallowedorigins)() | HTTP(S) origins resources may come from; empty means any. Default empty. |
| [getHeaders](getheaders/#getheaders)() | Request headers, each sent only to its exact origin. Default empty. |
| [getLoader](getloader/#getloader)() | A caller loader asked first for every resource. Default null. |
| [getNetworkEnabled](getnetworkenabled/#getnetworkenabled)() | Whether the built-in HTTP(S) loader may be used. Default true. |
| [setAllowedFileRoots](setallowedfileroots/#setallowedfileroots_string)(String\[\]) | Directories file resources may come from. A file source grants its own directory; string and stream sources grant none. Default empty. |
| [setAllowedOrigins](setallowedorigins/#setallowedorigins_string)(String\[\]) | HTTP(S) origins resources may come from; empty means any. Default empty. |
| [setHeaders](setheaders/#setheaders_resourceheader)(ResourceHeader\[\]) | Request headers, each sent only to its exact origin. Default empty. |
| [setLoader](setloader/#setloader_iresourceloader)(IResourceLoader) | A caller loader asked first for every resource. Default null. |
| [setNetworkEnabled](setnetworkenabled/#setnetworkenabled_boolean)(boolean) | Whether the built-in HTTP(S) loader may be used. Default true. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
