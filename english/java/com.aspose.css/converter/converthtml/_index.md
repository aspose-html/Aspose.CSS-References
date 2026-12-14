---
title: "Converter.convertHTML"
second_title: "Aspose.CSS for Java API Reference"
description: "Converts source to the streams output creates, one per part."
type: "docs"
weight: 10
url: "/java/com.aspose.css/converter/converthtml/"
---
## Converter.convertHTML method

## convertHTML(HtmlSource, SaveOptions, ICreateStreamProvider) {#converthtml_htmlsource_saveoptions_icreatestreamprovider}

Converts `source` to the streams `output` creates, one per part.

```java
public static ConversionResult convertHTML(HtmlSource source, SaveOptions options, ICreateStreamProvider output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | [ICreateStreamProvider](../../icreatestreamprovider/) | The stream provider. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(HtmlSource, SaveOptions, OutputStream) {#converthtml_htmlsource_saveoptions_outputstream}

Converts `source` to `output`, left open.

```java
public static ConversionResult convertHTML(HtmlSource source, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(HtmlSource, SaveOptions, String) {#converthtml_htmlsource_saveoptions_string}

Converts `source` to the file `outputPath`.

```java
public static ConversionResult convertHTML(HtmlSource source, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| source | [HtmlSource](../../htmlsource/) | The HTML source. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file; replaced only when the conversion succeeds. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(String, SaveOptions, String) {#converthtml_string_saveoptions_string}

Converts the HTML file `inputPath` to the file `outputPath`.

```java
public static ConversionResult convertHTML(String inputPath, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| inputPath | String | The input file; its directory is an allowed file root. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(InputStream, String, SaveOptions, OutputStream) {#converthtml_inputstream_string_saveoptions_outputstream}

Converts the HTML bytes of `input` to `output`; both stay open.

```java
public static ConversionResult convertHTML(InputStream input, String baseUri, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read from its current position. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(InputStream, String, SaveOptions, String) {#converthtml_inputstream_string_saveoptions_string}

Converts the HTML bytes of `input` to the file `outputPath`.

```java
public static ConversionResult convertHTML(InputStream input, String baseUri, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| input | InputStream | The input, read from its current position and left open. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(String, String, SaveOptions, OutputStream) {#converthtml_string_string_saveoptions_outputstream}

Converts the markup `html` to `output`, left open.

```java
public static ConversionResult convertHTML(String html, String baseUri, SaveOptions options, OutputStream output)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| output | OutputStream | A writable stream. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)

---

## convertHTML(String, String, SaveOptions, String) {#converthtml_string_string_saveoptions_string}

Converts the markup `html` to the file `outputPath`.

```java
public static ConversionResult convertHTML(String html, String baseUri, SaveOptions options, String outputPath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| html | String | The markup. |
| baseUri | String | An absolute http(s) or file URI, or about:blank. |
| options | [SaveOptions](../../saveoptions/) | PDF or image options. |
| outputPath | String | The output file. |

### Return Value

[ConversionResult](../../conversionresult/): The conversion result.

### See Also

* class [Converter](../)
* package [com.aspose.css](../../)
* library [Aspose.CSS for Java](../../../)
