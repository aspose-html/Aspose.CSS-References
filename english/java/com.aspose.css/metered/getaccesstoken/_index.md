---
title: "Metered.getAccessToken"
second_title: "Aspose.CSS for Java API Reference"
description: "The access token of the accepted metered keys, to save and give to setMeteredKey(String, String) at a later start when the licensing service cannot be reached."
type: "docs"
weight: 10
url: "/java/com.aspose.css/metered/getaccesstoken/"
---
## Metered.getAccessToken method

## getAccessToken() {#getaccesstoken}

The access token of the accepted metered keys, to save and give to [setMeteredKey(String, String)](../setmeteredkey/#setmeteredkey_string_string) at a later start when the licensing service cannot be reached.

```java
public String getAccessToken()
```

### Return Value

String: The access token, a string the licensing service signed.

### Exceptions

| exception | condition |
| --- | --- |
| IllegalStateException | (.NET InvalidOperationException) No metered keys were accepted in this process, or their access token is no longer valid. |

### See Also

* class [Metered](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
