---
title: "Diagnostic Class"
second_title: "Aspose.CSS for Java API Reference"
description: "One diagnostic. getCode(), getPhase() and getSeverity() are stable vocabularies to match on; getMessage() is prose for people."
type: "docs"
weight: 110
url: "/java/com.aspose.css/diagnostic/"
---
## Diagnostic class

One diagnostic. [getCode()](getcode/#getcode), [getPhase()](getphase/#getphase) and [getSeverity()](getseverity/#getseverity) are stable vocabularies to match on; [getMessage()](getmessage/#getmessage) is prose for people.

```java
public final class Diagnostic
```

## Methods

| Name | Description |
| --- | --- |
| [getCode](getcode/#getcode)() | The stable code, e.g. Drop, ResourceMissing, ResourceDenied, ScriptsDisabled, ScriptError, ScriptLimitExceeded, PageClipped, PageScaled, PageOversize, FontFallback, TempCleanupFailed. |
| [getColumn](getcolumn/#getcolumn)() | The column, when known. Not filled in this version. |
| [getElementId](getelementid/#getelementid)() | The element id, when known. Not filled in this version. |
| [getLine](getline/#getline)() | The line, when known. Not filled in this version. |
| [getMessage](getmessage/#getmessage)() | A human-readable message. |
| [getName](getname/#getname)() | The thing it names: a property, feature, resource kind or limit. |
| [getPageIndex](getpageindex/#getpageindex)() | The zero-based page, when one applies. |
| [getPhase](getphase/#getphase)() | Where it arose: Load, Preparation, Layout, Paint or Output. |
| [getSeverity](getseverity/#getseverity)() | Information, Warning or Error. |
| [getSourceUrl](getsourceurl/#getsourceurl)() | The source URL, query removed, when one applies. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
