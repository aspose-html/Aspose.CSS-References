---
title: "SaveOptions Class"
second_title: "Aspose.CSS for Java API Reference"
description: "The options every output takes. Closed: use PdfSaveOptions or ImageSaveOptions."
type: "docs"
weight: 460
url: "/java/com.aspose.css/saveoptions/"
---
## SaveOptions class

The options every output takes. Closed: use [PdfSaveOptions](../pdfsaveoptions/) or [ImageSaveOptions](../imagesaveoptions/).

```java
public abstract class SaveOptions
```

## Methods

| Name | Description |
| --- | --- |
| [getConfiguration](getconfiguration/#getconfiguration)() | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. |
| [getCss](getcss/#getcss)() | Media type and viewport. Getter-only. |
| [getPageSetup](getpagesetup/#getpagesetup)() | Page geometry and pagination. Getter-only. |
| [setConfiguration](setconfiguration/#setconfiguration_configuration)(Configuration) | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
