---
title: "Metered Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Applies a metered licence to this process: the public and private keys of a metered subscription, authenticated with the Aspose licensing service, make the library run without the evaluation limits and mark, as a licence file applied with License does. The licence file is checked first; a metered key is used beside it. Nothing of the metered licensing runs, and no network request is sent, until setMeteredKey(String, String) is called."
type: "docs"
weight: 290
url: "/java/com.aspose.css/metered/"
---
## Metered class

Applies a metered licence to this process: the public and private keys of a metered subscription, authenticated with the Aspose licensing service, make the library run without the evaluation limits and mark, as a licence file applied with [License](../license/) does. The licence file is checked first; a metered key is used beside it. Nothing of the metered licensing runs, and no network request is sent, until [setMeteredKey(String, String)](setmeteredkey/#setmeteredkey_string_string) is called.

```java
public class Metered
```

## Constructors

| Name | Description |
| --- | --- |
| [Metered](metered/#metered)() | Creates a metered licence object; call [setMeteredKey(String, String)](setmeteredkey/#setmeteredkey_string_string) on it. |

## Methods

| Name | Description |
| --- | --- |
| [getAccessToken](getaccesstoken/#getaccesstoken)() | The access token of the accepted metered keys, to save and give to [setMeteredKey(String, String)](setmeteredkey/#setmeteredkey_string_string) at a later start when the licensing service cannot be reached. |
| static [getConsumptionCredit](getconsumptioncredit/#getconsumptioncredit)() | The credit the licensing service has recorded as used by the metered keys of this process. |
| static [getConsumptionQuantity](getconsumptionquantity/#getconsumptionquantity)() | The consumption the licensing service has recorded for the metered keys of this process, in megabytes. |
| [setMeteredKey](setmeteredkey/#setmeteredkey_string_string)(String, String) | Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read [License.getState()](../license/getstate/#getstate) regularly and call this again when it is [LicenseState.EVALUATION](../licensestate/#evaluation). |
| [setMeteredKey](setmeteredkey/#setmeteredkey_string_string_string)(String, String, String) | Applies the metered keys with an access token saved from [getAccessToken()](getaccesstoken/#getaccesstoken); throws when they are not accepted. The licensing service is asked first; the saved token is used only when the service cannot be reached, and only while it is valid (an access token is valid for at most seven days after it was issued). |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
