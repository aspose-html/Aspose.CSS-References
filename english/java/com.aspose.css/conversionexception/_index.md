---
title: "ConversionException Class"
second_title: "Aspose.CSS for Java API Reference"
description: "A fatal conversion failure. Match on getCode(): InvalidInput, RootLoadFailed, NoFonts, UnsupportedCapability, LimitExceeded, ReadinessNotReached, PaintRefused, LayoutAborted, EvaluationLimit, OutputFailed, InternalError (an engine fault). The message is plain text ending in a code CSS-<Code>-nnnn that Aspose support maps to its own notes."
type: "docs"
weight: 40
url: "/java/com.aspose.css/conversionexception/"
---
## ConversionException class

A fatal conversion failure. Match on [getCode()](getcode/#getcode): InvalidInput, RootLoadFailed, NoFonts, UnsupportedCapability, LimitExceeded, ReadinessNotReached, PaintRefused, LayoutAborted, EvaluationLimit, OutputFailed, InternalError (an engine fault). The message is plain text ending in a code CSS-&lt;Code&gt;-nnnn that Aspose support maps to its own notes.

```java
public class ConversionException extends RuntimeException
```

## Methods

| Name | Description |
| --- | --- |
| [getCode](getcode/#getcode)() | The stable failure code. |
| [getConfiguredLimit](getconfiguredlimit/#getconfiguredlimit)() | The configured limit, for LimitExceeded. |
| [getDiagnostics](getdiagnostics/#getdiagnostics)() | The diagnostics gathered before the failure. |
| [getLimitName](getlimitname/#getlimitname)() | The limit's property name, for LimitExceeded. |
| [getObservedValue](getobservedvalue/#getobservedvalue)() | The value observed, for LimitExceeded. |
| [getResources](getresources/#getresources)() | The resource outcomes up to the failure; null when it came before saving began. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
