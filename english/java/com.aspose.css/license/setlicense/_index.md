---
title: "License.setLicense"
second_title: "Aspose.CSS for Java API Reference"
description: "Applies the licence read from stream; throws when it is not accepted."
type: "docs"
weight: 30
url: "/java/com.aspose.css/license/setlicense/"
---
## License.setLicense method

## setLicense(InputStream) {#setlicense_inputstream}

Applies the licence read from `stream`; throws when it is not accepted.

```java
public void setLicense(InputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | A readable stream holding a licence file in the Aspose licence file format. |

### Exceptions

| exception | condition |
| --- | --- |
| IllegalStateException | (.NET InvalidOperationException) The licence is not accepted (bad signature, wrong product, expired). |

### See Also

* class [License](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## setLicense(String) {#setlicense_string}

Applies the licence named `licenseName`; throws when it is not accepted. The first of these that holds it is used: the name as a path; the folder of the Aspose.CSS assembly; the folder of the calling assembly; the folder of the entry assembly; an embedded resource of the calling assembly whose name equals `licenseName` or ends with "." and `licenseName`.

```java
public void setLicense(String licenseName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| licenseName | String | A full or short file name or the name of an embedded resource; an empty string returns this process to evaluation mode. |

### Exceptions

| exception | condition |
| --- | --- |
| IllegalArgumentException | (.NET ArgumentNullException) `licenseName` is null. |
| RuntimeException | (.NET FileNotFoundException) No place holds the licence; the message names the places tried. |
| IllegalStateException | (.NET InvalidOperationException) The licence is not accepted (bad signature, wrong product, expired). |
| RuntimeException | (.NET IOException) The file cannot be read. |

### See Also

* class [License](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
