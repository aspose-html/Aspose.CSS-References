---
title: "HtmlSource Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Where the HTML comes from. A path's directory becomes an allowed file root; string and stream bases are absolute http(s) or file URIs, or about:blank."
type: "docs"
weight: 160
url: "/java/com.aspose.css/htmlsource/"
---
## HtmlSource class

Where the HTML comes from. A path's directory becomes an allowed file root; string and stream bases are absolute http(s) or file URIs, or about:blank.

```java
public final class HtmlSource
```

## Methods

| Name | Description |
| --- | --- |
| static [fromFile](fromfile/#fromfile_string)(String) | A local file, resolved to a full path now. |
| static [fromStream](fromstream/#fromstream_inputstream_string)(InputStream, String) | Bytes read now from the current position; the stream is left open. |
| static [fromString](fromstring/#fromstring_string_string)(String, String) | Decoded markup with its base URI. |
| static [fromUrl](fromurl/#fromurl_string)(String) | An absolute http(s) URL without credentials, fetched through the resource policy. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
