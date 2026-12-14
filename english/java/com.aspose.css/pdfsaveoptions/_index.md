---
title: "PdfSaveOptions Class"
second_title: "Aspose.CSS for Java API Reference"
description: "PDF output. Media type defaults to Print."
type: "docs"
weight: 370
url: "/java/com.aspose.css/pdfsaveoptions/"
---
## PdfSaveOptions class

PDF output. Media type defaults to Print.

```java
public final class PdfSaveOptions extends SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [PdfSaveOptions](pdfsaveoptions/#pdfsaveoptions)() | PDF options with the defaults. |

## Methods

| Name | Description |
| --- | --- |
| [getConformance](getconformance/#getconformance)() | The PDF profile asked for. Default Standard, the only one supported: PdfA2b and PdfUa1 fail with UnsupportedCapability before any output. |
| [setConformance](setconformance/#setconformance_pdfconformance)(PdfConformance) | The PDF profile asked for. Default Standard, the only one supported: PdfA2b and PdfUa1 fail with UnsupportedCapability before any output. |
| [getConfiguration](../saveoptions/getconfiguration/#getconfiguration)() | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. (Inherited from [SaveOptions](../saveoptions/).) |
| [getCss](../saveoptions/getcss/#getcss)() | Media type and viewport. Getter-only. (Inherited from [SaveOptions](../saveoptions/).) |
| [getPageSetup](../saveoptions/getpagesetup/#getpagesetup)() | Page geometry and pagination. Getter-only. (Inherited from [SaveOptions](../saveoptions/).) |
| [setConfiguration](../saveoptions/setconfiguration/#setconfiguration_configuration)(Configuration) | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. (Inherited from [SaveOptions](../saveoptions/).) |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
