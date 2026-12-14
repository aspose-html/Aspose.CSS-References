---
title: "Converter Class"
second_title: "Aspose.CSS for Java API Reference"
description: "One-shot HTML to PDF or PNG conversion. A lone string input is a file path; markup goes through the overloads that also take a base URI. Caller streams are read from their current position and never closed. A file output is written beside the target and moved over it when complete."
type: "docs"
weight: 80
url: "/java/com.aspose.css/converter/"
---
## Converter class

One-shot HTML to PDF or PNG conversion. A lone string input is a file path; markup goes through the overloads that also take a base URI. Caller streams are read from their current position and never closed. A file output is written beside the target and moved over it when complete.

```java
public final class Converter
```

## Methods

| Name | Description |
| --- | --- |
| static [convertHTML](converthtml/#converthtml_htmlsource_saveoptions_icreatestreamprovider)(HtmlSource, SaveOptions, ICreateStreamProvider) | Converts `source` to the streams `output` creates, one per part. |
| static [convertHTML](converthtml/#converthtml_htmlsource_saveoptions_outputstream)(HtmlSource, SaveOptions, OutputStream) | Converts `source` to `output`, left open. |
| static [convertHTML](converthtml/#converthtml_htmlsource_saveoptions_string)(HtmlSource, SaveOptions, String) | Converts `source` to the file `outputPath`. |
| static [convertHTML](converthtml/#converthtml_string_saveoptions_string)(String, SaveOptions, String) | Converts the HTML file `inputPath` to the file `outputPath`. |
| static [convertHTML](converthtml/#converthtml_inputstream_string_saveoptions_outputstream)(InputStream, String, SaveOptions, OutputStream) | Converts the HTML bytes of `input` to `output`; both stay open. |
| static [convertHTML](converthtml/#converthtml_inputstream_string_saveoptions_string)(InputStream, String, SaveOptions, String) | Converts the HTML bytes of `input` to the file `outputPath`. |
| static [convertHTML](converthtml/#converthtml_string_string_saveoptions_outputstream)(String, String, SaveOptions, OutputStream) | Converts the markup `html` to `output`, left open. |
| static [convertHTML](converthtml/#converthtml_string_string_saveoptions_string)(String, String, SaveOptions, String) | Converts the markup `html` to the file `outputPath`. |
| static [isSupported](issupported/#issupported_pdfconformance)(PdfConformance) | True when this version writes `conformance`; only Standard in this version. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
