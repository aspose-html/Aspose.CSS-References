---
title: "License.getState"
second_title: "Aspose.CSS for Java API Reference"
description: "The state of this process; reads ASPOSE_CSS_LICENSE first when no licence was set."
type: "docs"
weight: 10
url: "/java/com.aspose.css/license/getstate/"
---
## License.getState method

## getState() {#getstate}

The state of this process; reads ASPOSE\_CSS\_LICENSE first when no licence was set.

```java
public static LicenseState getState()
```

### Return Value

[LicenseState](../../licensestate/): [LicenseState.LICENSED](../../licensestate/#licensed) when the accepted licence verifies now, or else the metered keys set with [Metered.setMeteredKey(String, String)](../../metered/setmeteredkey/#setmeteredkey_string_string) hold a paid subscription for this product now; else [LicenseState.EVALUATION](../../licensestate/#evaluation).

### See Also

* class [License](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
