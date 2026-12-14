---
title: "Metered.GetAccessToken"
second_title: "Aspose.CSS for .NET API Reference"
description: "The access token of the accepted metered keys, to save and give to Metered.SetMeteredKey at a later start when the licensing service cannot be reached."
type: "docs"
weight: 10
url: "/net/aspose.css/metered/getaccesstoken/"
---
## Metered.GetAccessToken method

## GetAccessToken() {#getaccesstoken}

The access token of the accepted metered keys, to save and give to [Metered.SetMeteredKey](../setmeteredkey/#setmeteredkey_string_string_string) at a later start when the licensing service cannot be reached.

```csharp
public string GetAccessToken()
```

### Return Value

string: The access token, a string the licensing service signed.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | No metered keys were accepted in this process, or their access token is no longer valid. |

### See Also

* class [Metered](../)
* namespace [Aspose.Css](../../)
* assembly [Aspose.CSS](../../../)
