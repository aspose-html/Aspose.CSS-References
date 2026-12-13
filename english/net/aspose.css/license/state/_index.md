---
title: "License.State"
second_title: "Aspose.CSS for .NET API Reference"
description: "The state of this process; reads ASPOSE_CSS_LICENSE first when no licence was set."
type: "docs"
weight: 30
url: "/net/aspose.css/license/state/"
---
## License.State property

## State {#state}

The state of this process; reads ASPOSE\_CSS\_LICENSE first when no licence was set.

```csharp
public static LicenseState State { get; }
```

### Property Value

[LicenseState](../../licensestate/): [LicenseState.Licensed](../../licensestate/#licensed) when the accepted licence verifies now, or else the metered keys set with [Metered.SetMeteredKey](../../metered/setmeteredkey/#setmeteredkey_string_string) hold a paid subscription for this product now; else [LicenseState.Evaluation](../../licensestate/#evaluation).

### See Also

* class [License](../)
* namespace [Aspose.Css](../../)
* assembly [Aspose.CSS](../../../)
