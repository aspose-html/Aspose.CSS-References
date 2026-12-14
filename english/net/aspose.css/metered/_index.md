---
title: "Metered Class"
second_title: "Aspose.CSS for .NET API Reference"
description: "Applies a metered licence to this process: the public and private keys of a metered subscription, authenticated with the Aspose licensing service, make the library run without the evaluation limits and mark, as a licence file applied with License does. The licence file is checked first; a metered key is used beside it. Nothing of the metered licensing runs, and no network request is sent, until Metered.SetMeteredKey is called."
type: "docs"
weight: 180
url: "/net/aspose.css/metered/"
---
## Metered class

Applies a metered licence to this process: the public and private keys of a metered subscription, authenticated with the Aspose licensing service, make the library run without the evaluation limits and mark, as a licence file applied with [License](../license/) does. The licence file is checked first; a metered key is used beside it. Nothing of the metered licensing runs, and no network request is sent, until [Metered.SetMeteredKey](setmeteredkey/#setmeteredkey_string_string) is called.

```csharp
public class Metered
```

## Constructors

| Name | Description |
| --- | --- |
| [Metered](metered/#metered)() | Creates a metered licence object; call [Metered.SetMeteredKey](setmeteredkey/#setmeteredkey_string_string) on it. |

## Methods

| Name | Description |
| --- | --- |
| [GetAccessToken](getaccesstoken/#getaccesstoken)() | The access token of the accepted metered keys, to save and give to [Metered.SetMeteredKey](setmeteredkey/#setmeteredkey_string_string_string) at a later start when the licensing service cannot be reached. |
| static [GetConsumptionCredit](getconsumptioncredit/#getconsumptioncredit)() | The credit the licensing service has recorded as used by the metered keys of this process. |
| static [GetConsumptionQuantity](getconsumptionquantity/#getconsumptionquantity)() | The consumption the licensing service has recorded for the metered keys of this process, in megabytes. |
| [SetMeteredKey](setmeteredkey/#setmeteredkey_string_string)(string, string) | Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read [License.State](../license/state/#state) regularly and call this again when it is [LicenseState.Evaluation](../licensestate/#evaluation). |
| [SetMeteredKey](setmeteredkey/#setmeteredkey_string_string_string)(string, string, string?) | Applies the metered keys with an access token saved from [Metered.GetAccessToken](getaccesstoken/#getaccesstoken); throws when they are not accepted. The licensing service is asked first; the saved token is used only when the service cannot be reached, and only while it is valid (an access token is valid for at most seven days after it was issued). |

### See Also

* namespace [Aspose.Css](../)
* assembly [Aspose.CSS](../../)
