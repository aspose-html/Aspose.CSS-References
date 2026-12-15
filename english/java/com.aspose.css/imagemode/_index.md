---
title: "ImageMode Enum"
second_title: "Aspose.CSS for Java API Reference"
description: "What an image shows."
type: "docs"
weight: 210
url: "/java/com.aspose.css/imagemode/"
---
## ImageMode enum

What an image shows.

```java
public enum ImageMode
```

## Values

| Name | Description |
| --- | --- |
| VIEWPORT {#viewport} | The viewport, clipped. |
| FULL\_CONTENT {#full_content} | The whole content extent, as one raster capped by ConversionLimits.MaxImagePixels (default 64,000,000, about 50,000 px tall at 1280 px wide). A longer page fails with LimitExceeded: raise Configuration.Limits.MaxImagePixels, or use [PRINT\_PAGES](./#print_pages) for one image per page. |
| PRINT\_PAGES {#print_pages} | One image per printed page. |

## Methods

| Name | Description |
| --- | --- |
| static [valueOf](valueof/#valueof_string)(String) | Returns the enum constant of this type with the specified name. The string must match *exactly* an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| static [values](values/#values)() | Returns an array containing the constants of this enum type, in the order they are declared. This method may be used to iterate over the constants as follows: |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
