---
title: "Metered.setMeteredKey"
second_title: "Aspose.CSS for Java API Reference"
description: "Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read License.getState() regularly and call this again when it is LicenseState.EVALUATION."
type: "docs"
weight: 50
url: "/java/com.aspose.css/metered/setmeteredkey/"
---
## Metered.setMeteredKey method

## setMeteredKey(String, String) {#setmeteredkey_string_string}

Applies the metered keys; throws when they are not accepted. Call it once when the application starts. The licensing service is asked now and again every five minutes; when it later refuses the keys, or the consumption cannot be reported for longer than the service allows, this process is in evaluation mode at its next check: read [License.getState()](../../license/getstate/#getstate) regularly and call this again when it is [LicenseState.EVALUATION](../../licensestate/#evaluation).

```java
public void setMeteredKey(String publicKey, String privateKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | String | The public key of the metered subscription. |
| privateKey | String | The private key of the metered subscription. |

### Exceptions

| exception | condition |
| --- | --- |
| IllegalArgumentException | (.NET ArgumentNullException) `publicKey` or `privateKey` is null. |
| IllegalArgumentException | (.NET ArgumentException) `publicKey` or `privateKey` is empty. |
| IllegalStateException | (.NET InvalidOperationException) The keys are not accepted (refused by the licensing service, the service could not be reached, or the subscription does not license Aspose.CSS for .NET); this process stays in evaluation mode. |

### See Also

* class [Metered](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## setMeteredKey(String, String, String) {#setmeteredkey_string_string_string}

Applies the metered keys with an access token saved from [getAccessToken()](../getaccesstoken/#getaccesstoken); throws when they are not accepted. The licensing service is asked first; the saved token is used only when the service cannot be reached, and only while it is valid (an access token is valid for at most seven days after it was issued).

```java
public void setMeteredKey(String publicKey, String privateKey, String accessToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | String | The public key of the metered subscription. |
| privateKey | String | The private key of the metered subscription. |
| accessToken | String | An access token saved from [getAccessToken()](../getaccesstoken/#getaccesstoken) for these keys, or null. |

### Exceptions

| exception | condition |
| --- | --- |
| IllegalArgumentException | (.NET ArgumentNullException) `publicKey` or `privateKey` is null. |
| IllegalArgumentException | (.NET ArgumentException) `publicKey` or `privateKey` is empty. |
| IllegalStateException | (.NET InvalidOperationException) The keys are not accepted (refused by the licensing service, the service could not be reached and no valid access token was given, or the subscription does not license Aspose.CSS for .NET); this process stays in evaluation mode. |

### See Also

* class [Metered](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
