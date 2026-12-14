---
title: "ConverterAsync Class"
second_title: "Aspose.CSS for Java API Reference"
description: "The .NET task adapter over Converter, outside the portable surface. Arguments and options are refused and the configuration copied before the task is scheduled; the conversion runs on a pool thread. Token cancellation ends the task as canceled, at the next checkpoint; Configuration.getCancellation() faults it with ConversionCanceledException, and a limit faults it with ConversionException."
type: "docs"
weight: 90
url: "/java/com.aspose.css/converterasync/"
---
## ConverterAsync class

The .NET task adapter over [Converter](../converter/), outside the portable surface. Arguments and options are refused and the configuration copied before the task is scheduled; the conversion runs on a pool thread. Token cancellation ends the task as canceled, at the next checkpoint; [Configuration.getCancellation()](../configuration/getcancellation/#getcancellation) faults it with [ConversionCanceledException](../conversioncanceledexception/), and a limit faults it with [ConversionException](../conversionexception/).

```java
public final class ConverterAsync
```

## Methods

| Name | Description |
| --- | --- |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_icreatestreamprovider)(HtmlSource, SaveOptions, ICreateStreamProvider) | Converts `source` to the streams `output` creates, one per part. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_outputstream)(HtmlSource, SaveOptions, OutputStream) | Converts `source` to `output`, left open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_string)(HtmlSource, SaveOptions, String) | Converts `source` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_saveoptions_string)(String, SaveOptions, String) | Converts the HTML file `inputPath` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_icreatestreamprovider_icancellationsignal)(HtmlSource, SaveOptions, ICreateStreamProvider, ICancellationSignal) | Converts `source` to the streams `output` creates, one per part. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_outputstream_icancellationsignal)(HtmlSource, SaveOptions, OutputStream, ICancellationSignal) | Converts `source` to `output`, left open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_htmlsource_saveoptions_string_icancellationsignal)(HtmlSource, SaveOptions, String, ICancellationSignal) | Converts `source` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_inputstream_string_saveoptions_outputstream)(InputStream, String, SaveOptions, OutputStream) | Converts the HTML bytes of `input` to `output`; both stay open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_inputstream_string_saveoptions_string)(InputStream, String, SaveOptions, String) | Converts the HTML bytes of `input` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_saveoptions_string_icancellationsignal)(String, SaveOptions, String, ICancellationSignal) | Converts the HTML file `inputPath` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_string_saveoptions_outputstream)(String, String, SaveOptions, OutputStream) | Converts the markup `html` to `output`, left open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_string_saveoptions_string)(String, String, SaveOptions, String) | Converts the markup `html` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_inputstream_string_saveoptions_outputstream_icancellationsignal)(InputStream, String, SaveOptions, OutputStream, ICancellationSignal) | Converts the HTML bytes of `input` to `output`; both stay open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_inputstream_string_saveoptions_string_icancellationsignal)(InputStream, String, SaveOptions, String, ICancellationSignal) | Converts the HTML bytes of `input` to the file `outputPath`. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_string_saveoptions_outputstream_icancellationsignal)(String, String, SaveOptions, OutputStream, ICancellationSignal) | Converts the markup `html` to `output`, left open. |
| static [convertHTMLAsync](converthtmlasync/#converthtmlasync_string_string_saveoptions_string_icancellationsignal)(String, String, SaveOptions, String, ICancellationSignal) | Converts the markup `html` to the file `outputPath`. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
