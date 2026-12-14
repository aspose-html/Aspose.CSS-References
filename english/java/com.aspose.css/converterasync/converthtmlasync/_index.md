---
title: "ConverterAsync.convertHTMLAsync"
second_title: "Aspose.CSS for Java API Reference"
description: "Converts source to the streams output creates, one per part."
type: "docs"
weight: 10
url: "/java/com.aspose.css/converterasync/converthtmlasync/"
---
## ConverterAsync.convertHTMLAsync method

## convertHTMLAsync(HtmlSource, SaveOptions, ICreateStreamProvider) {#converthtmlasync_htmlsource_saveoptions_icreatestreamprovider}

Converts `source` to the streams `output` creates, one per part.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, ICreateStreamProvider output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | [ICreateStreamProvider](../../icreatestreamprovider/) | The stream provider. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(HtmlSource, SaveOptions, ICreateStreamProvider, ICancellationSignal)](./#converthtmlasync_htmlsource_saveoptions_icreatestreamprovider_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(HtmlSource, SaveOptions, OutputStream) {#converthtmlasync_htmlsource_saveoptions_outputstream}

Converts `source` to `output`, left open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(HtmlSource, SaveOptions, OutputStream, ICancellationSignal)](./#converthtmlasync_htmlsource_saveoptions_outputstream_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(HtmlSource, SaveOptions, String) {#converthtmlasync_htmlsource_saveoptions_string}

Converts `source` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file; replaced only when the conversion succeeds. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(HtmlSource, SaveOptions, String, ICancellationSignal)](./#converthtmlasync_htmlsource_saveoptions_string_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, SaveOptions, String) {#converthtmlasync_string_saveoptions_string}

Converts the HTML file `inputPath` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String inputPath, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| inputPath | String | The input file; its directory is an allowed file root. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(String, SaveOptions, String, ICancellationSignal)](./#converthtmlasync_string_saveoptions_string_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(HtmlSource, SaveOptions, ICreateStreamProvider, ICancellationSignal) {#converthtmlasync_htmlsource_saveoptions_icreatestreamprovider_icancellationsignal}

Converts `source` to the streams `output` creates, one per part.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, ICreateStreamProvider output, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | [ICreateStreamProvider](../../icreatestreamprovider/) | The stream provider. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(HtmlSource, SaveOptions, OutputStream, ICancellationSignal) {#converthtmlasync_htmlsource_saveoptions_outputstream_icancellationsignal}

Converts `source` to `output`, left open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, OutputStream output, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(HtmlSource, SaveOptions, String, ICancellationSignal) {#converthtmlasync_htmlsource_saveoptions_string_icancellationsignal}

Converts `source` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(HtmlSource source, SaveOptions options, String outputPath, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file; replaced only when the conversion succeeds. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(InputStream, String, SaveOptions, OutputStream) {#converthtmlasync_inputstream_string_saveoptions_outputstream}

Converts the HTML bytes of `input` to `output`; both stay open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(InputStream input, String baseUri, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read on the pool thread from its current position. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(InputStream, String, SaveOptions, OutputStream, ICancellationSignal)](./#converthtmlasync_inputstream_string_saveoptions_outputstream_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(InputStream, String, SaveOptions, String) {#converthtmlasync_inputstream_string_saveoptions_string}

Converts the HTML bytes of `input` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(InputStream input, String baseUri, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read on the pool thread from its current position and left open. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(InputStream, String, SaveOptions, String, ICancellationSignal)](./#converthtmlasync_inputstream_string_saveoptions_string_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, SaveOptions, String, ICancellationSignal) {#converthtmlasync_string_saveoptions_string_icancellationsignal}

Converts the HTML file `inputPath` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String inputPath, SaveOptions options, String outputPath, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| inputPath | String | The input file; its directory is an allowed file root. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, String, SaveOptions, OutputStream) {#converthtmlasync_string_string_saveoptions_outputstream}

Converts the markup `html` to `output`, left open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String html, String baseUri, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(String, String, SaveOptions, OutputStream, ICancellationSignal)](./#converthtmlasync_string_string_saveoptions_outputstream_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, String, SaveOptions, String) {#converthtmlasync_string_string_saveoptions_string}

Converts the markup `html` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String html, String baseUri, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### Remarks

Calls [convertHTMLAsync(String, String, SaveOptions, String, ICancellationSignal)](./#converthtmlasync_string_string_saveoptions_string_icancellationsignal) with `cancellationToken` = `null`.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(InputStream, String, SaveOptions, OutputStream, ICancellationSignal) {#converthtmlasync_inputstream_string_saveoptions_outputstream_icancellationsignal}

Converts the HTML bytes of `input` to `output`; both stay open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(InputStream input, String baseUri, SaveOptions options, OutputStream output, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read on the pool thread from its current position. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(InputStream, String, SaveOptions, String, ICancellationSignal) {#converthtmlasync_inputstream_string_saveoptions_string_icancellationsignal}

Converts the HTML bytes of `input` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(InputStream input, String baseUri, SaveOptions options, String outputPath, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read on the pool thread from its current position and left open. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, String, SaveOptions, OutputStream, ICancellationSignal) {#converthtmlasync_string_string_saveoptions_outputstream_icancellationsignal}

Converts the markup `html` to `output`, left open.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String html, String baseUri, SaveOptions options, OutputStream output, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTMLAsync(String, String, SaveOptions, String, ICancellationSignal) {#converthtmlasync_string_string_saveoptions_string_icancellationsignal}

Converts the markup `html` to the file `outputPath`.

```java
public static CompletableFuture<ConversionResult> convertHTMLAsync(String html, String baseUri, SaveOptions options, String outputPath, ICancellationSignal cancellationToken)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |
| cancellationToken | [ICancellationSignal](../../icancellationsignal/) | Cancels the conversion at its next checkpoint. |

### Return Value

CompletableFuture&lt;[ConversionResult](../../conversionresult/)&gt;: The conversion result.

### See Also

* class [ConverterAsync](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
