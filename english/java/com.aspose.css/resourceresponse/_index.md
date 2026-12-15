---
title: "ResourceResponse Class"
second_title: "Aspose.CSS for Java API Reference"
description: "One hop's answer: a body with a status and media type, or a redirect."
type: "docs"
weight: 440
url: "/java/com.aspose.css/resourceresponse/"
---
## ResourceResponse class

One hop's answer: a body with a status and media type, or a redirect.

```java
public final class ResourceResponse
```

## Constructors

| Name | Description |
| --- | --- |
| [ResourceResponse](resourceresponse/#resourceresponse_int_string_byte)(int, String, byte\[\]) | A body; the bytes are copied. |

## Methods

| Name | Description |
| --- | --- |
| [getBody](getbody/#getbody)() | A copy of the body. |
| [getMediaType](getmediatype/#getmediatype)() | The media type; empty for a redirect. |
| [getRedirectLocation](getredirectlocation/#getredirectlocation)() | The redirect target, or null. |
| [getStatusCode](getstatuscode/#getstatuscode)() | The status. |
| static [redirect](redirect/#redirect_int_string)(int, String) | A redirect to `location`, resolved against the request URL. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
