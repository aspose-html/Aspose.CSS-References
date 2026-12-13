---
title: "Metered.SetMeteredKey"
second_title: "Aspose.CSS for .NET API Reference"
description: "Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read License.State regularly and call this again when it is LicenseState.Evaluation."
type: "docs"
weight: 50
url: "/net/aspose.css/metered/setmeteredkey/"
---
## Metered.SetMeteredKey method

## SetMeteredKey(string, string) {#setmeteredkey_string_string}

Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read [License.State](../../license/state/#state) regularly and call this again when it is [LicenseState.Evaluation](../../licensestate/#evaluation).

```csharp
public void SetMeteredKey(string publicKey, string privateKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | string | The public key of the metered subscription. |
| privateKey | string | The private key of the metered subscription. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *publicKey* or *privateKey* is null. |
| ArgumentException | *publicKey* or *privateKey* is empty. |
| InvalidOperationException | The keys are not accepted (refused by the licensing service, the service could not be reached, or the subscription does not license Aspose.CSS for .NET); this process stays in evaluation mode. |

### See Also

* class [Metered](../)
* namespace [Aspose.Css](../../)
* assembly [Aspose.CSS](../../../)

---

## SetMeteredKey(string, string, string?) {#setmeteredkey_string_string_string}

Applies the metered keys with an access token saved from [Metered.GetAccessToken](../getaccesstoken/#getaccesstoken); throws when they are not accepted. The licensing service is asked first; the saved token is used only when the service cannot be reached, and only while it is valid (an access token is valid for at most seven days after it was issued).

```csharp
public void SetMeteredKey(string publicKey, string privateKey, string? accessToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | string | The public key of the metered subscription. |
| privateKey | string | The private key of the metered subscription. |
| accessToken | string? | An access token saved from [Metered.GetAccessToken](../getaccesstoken/#getaccesstoken) for these keys, or null. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *publicKey* or *privateKey* is null. |
| ArgumentException | *publicKey* or *privateKey* is empty. |
| InvalidOperationException | The keys are not accepted (refused by the licensing service, the service could not be reached and no valid access token was given, or the subscription does not license Aspose.CSS for .NET); this process stays in evaluation mode. |

### See Also

* class [Metered](../)
* namespace [Aspose.Css](../../)
* assembly [Aspose.CSS](../../../)
