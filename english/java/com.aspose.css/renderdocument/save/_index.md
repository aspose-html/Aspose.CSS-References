---
title: "RenderDocument.save"
second_title: "Aspose.CSS for Java API Reference"
description: "Saves to the streams output creates, one per part."
type: "docs"
weight: 40
url: "/java/com.aspose.css/renderdocument/save/"
---
## RenderDocument.save method

## save(SaveOptions, ICreateStreamProvider) {#save_saveoptions_icreatestreamprovider}

Saves to the streams `output` creates, one per part.

```java
public ConversionResult save(SaveOptions options, ICreateStreamProvider output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | [SaveOptions](../../saveoptions/) | PDF or image options with a null configuration. |
| output | [ICreateStreamProvider](../../icreatestreamprovider/) | The stream provider. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [RenderDocument](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## save(SaveOptions, OutputStream) {#save_saveoptions_outputstream}

Saves to `output`, left open.

```java
public ConversionResult save(SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | [SaveOptions](../../saveoptions/) | PDF or image options with a null configuration. |
| output | OutputStream | A writable stream. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [RenderDocument](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
