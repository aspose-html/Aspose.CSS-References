---
title: "ConversionLimits Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Work and size limits. Exhausting a global one fails the conversion with a ConversionException naming it; a per-resource one fails that resource only."
type: "docs"
weight: 50
url: "/java/com.aspose.css/conversionlimits/"
---
## ConversionLimits class

Work and size limits. Exhausting a global one fails the conversion with a [ConversionException](../conversionexception/) naming it; a per-resource one fails that resource only.

```java
public final class ConversionLimits
```

## Constructors

| Name | Description |
| --- | --- |
| [ConversionLimits](conversionlimits/#conversionlimits)() | Initializes a new instance of the ConversionLimits class. |

## Methods

| Name | Description |
| --- | --- |
| [getConnectMilliseconds](getconnectmilliseconds/#getconnectmilliseconds)() | Connecting, ms. Default 10,000. |
| [getFontLoadMilliseconds](getfontloadmilliseconds/#getfontloadmilliseconds)() | One font load, ms. Default 10,000. |
| [getHopMilliseconds](gethopmilliseconds/#gethopmilliseconds)() | One request hop, ms. Default 10,000. |
| [getMaxAggregateResourceBytes](getmaxaggregateresourcebytes/#getmaxaggregateresourcebytes)() | All resource bytes together. Default 256 MiB. |
| [getMaxConcurrentRequests](getmaxconcurrentrequests/#getmaxconcurrentrequests)() | Network image requests sent at once when the network is on and no loader is set. Default 6. |
| [getMaxDecodedResourceBytes](getmaxdecodedresourcebytes/#getmaxdecodedresourcebytes)() | Decoded bytes of one resource. Default 32 MiB. |
| [getMaxDiagnostics](getmaxdiagnostics/#getmaxdiagnostics)() | Diagnostics kept; more are counted as truncated. Default 10,000. |
| [getMaxEncodedResourceBytes](getmaxencodedresourcebytes/#getmaxencodedresourcebytes)() | Encoded bytes of one resource. Default 16 MiB. |
| [getMaxFonts](getmaxfonts/#getmaxfonts)() | Distinct faces a conversion opens to measure or draw text; configured font files that are never opened do not count. Default 256. |
| [getMaxImagePixels](getmaximagepixels/#getmaximagepixels)() | Pixels of one image or one output raster. Default 64,000,000: an ImageMode.FullContent PNG at a 1280 px viewport stops at about 50,000 px tall. Past it the save fails with LimitExceeded; raise this value, or save with ImageMode.PrintPages for one image per page. |
| [getMaxImportDepth](getmaximportdepth/#getmaximportdepth)() | Nested @import depth. Default 32. |
| [getMaxInputBytes](getmaxinputbytes/#getmaxinputbytes)() | Input bytes (string input counted as UTF-8). Default 16 MiB. |
| [getMaxLayoutDepth](getmaxlayoutdepth/#getmaxlayoutdepth)() | Layout nesting depth. Default 480. |
| [getMaxLayoutVisits](getmaxlayoutvisits/#getmaxlayoutvisits)() | Layout visits per pass. Default 2,000,000. |
| [getMaxNodes](getmaxnodes/#getmaxnodes)() | Document nodes. Default 1,000,000. |
| [getMaxOutputBytes](getmaxoutputbytes/#getmaxoutputbytes)() | All output bytes. Default 256 MiB. |
| [getMaxPages](getmaxpages/#getmaxpages)() | Pages. Default 10,000. |
| [getMaxPreparationPasses](getmaxpreparationpasses/#getmaxpreparationpasses)() | Preparation passes. Default 16. |
| [getMaxRedirects](getmaxredirects/#getmaxredirects)() | Redirects followed per resource. Default 20. |
| [getMaxResourceTasks](getmaxresourcetasks/#getmaxresourcetasks)() | Resource requests per conversion. Default 1000. |
| [getPreparationMilliseconds](getpreparationmilliseconds/#getpreparationmilliseconds)() | Time spent fetching resources, ms. Default 30,000. Styling and layout count only toward [getTotalMilliseconds()](gettotalmilliseconds/#gettotalmilliseconds). |
| [getReadIdleMilliseconds](getreadidlemilliseconds/#getreadidlemilliseconds)() | Idle read, ms. Default 10,000. |
| [getTotalMilliseconds](gettotalmilliseconds/#gettotalmilliseconds)() | Whole conversion, ms. Default 600,000. |
| [setConnectMilliseconds](setconnectmilliseconds/#setconnectmilliseconds_int)(int) | Connecting, ms. Default 10,000. |
| [setFontLoadMilliseconds](setfontloadmilliseconds/#setfontloadmilliseconds_int)(int) | One font load, ms. Default 10,000. |
| [setHopMilliseconds](sethopmilliseconds/#sethopmilliseconds_int)(int) | One request hop, ms. Default 10,000. |
| [setMaxAggregateResourceBytes](setmaxaggregateresourcebytes/#setmaxaggregateresourcebytes_long)(long) | All resource bytes together. Default 256 MiB. |
| [setMaxConcurrentRequests](setmaxconcurrentrequests/#setmaxconcurrentrequests_int)(int) | Network image requests sent at once when the network is on and no loader is set. Default 6. |
| [setMaxDecodedResourceBytes](setmaxdecodedresourcebytes/#setmaxdecodedresourcebytes_long)(long) | Decoded bytes of one resource. Default 32 MiB. |
| [setMaxDiagnostics](setmaxdiagnostics/#setmaxdiagnostics_int)(int) | Diagnostics kept; more are counted as truncated. Default 10,000. |
| [setMaxEncodedResourceBytes](setmaxencodedresourcebytes/#setmaxencodedresourcebytes_long)(long) | Encoded bytes of one resource. Default 16 MiB. |
| [setMaxFonts](setmaxfonts/#setmaxfonts_int)(int) | Distinct faces a conversion opens to measure or draw text; configured font files that are never opened do not count. Default 256. |
| [setMaxImagePixels](setmaximagepixels/#setmaximagepixels_long)(long) | Pixels of one image or one output raster. Default 64,000,000: an ImageMode.FullContent PNG at a 1280 px viewport stops at about 50,000 px tall. Past it the save fails with LimitExceeded; raise this value, or save with ImageMode.PrintPages for one image per page. |
| [setMaxImportDepth](setmaximportdepth/#setmaximportdepth_int)(int) | Nested @import depth. Default 32. |
| [setMaxInputBytes](setmaxinputbytes/#setmaxinputbytes_long)(long) | Input bytes (string input counted as UTF-8). Default 16 MiB. |
| [setMaxLayoutDepth](setmaxlayoutdepth/#setmaxlayoutdepth_int)(int) | Layout nesting depth. Default 480. |
| [setMaxLayoutVisits](setmaxlayoutvisits/#setmaxlayoutvisits_long)(long) | Layout visits per pass. Default 2,000,000. |
| [setMaxNodes](setmaxnodes/#setmaxnodes_long)(long) | Document nodes. Default 1,000,000. |
| [setMaxOutputBytes](setmaxoutputbytes/#setmaxoutputbytes_long)(long) | All output bytes. Default 256 MiB. |
| [setMaxPages](setmaxpages/#setmaxpages_int)(int) | Pages. Default 10,000. |
| [setMaxPreparationPasses](setmaxpreparationpasses/#setmaxpreparationpasses_int)(int) | Preparation passes. Default 16. |
| [setMaxRedirects](setmaxredirects/#setmaxredirects_int)(int) | Redirects followed per resource. Default 20. |
| [setMaxResourceTasks](setmaxresourcetasks/#setmaxresourcetasks_int)(int) | Resource requests per conversion. Default 1000. |
| [setPreparationMilliseconds](setpreparationmilliseconds/#setpreparationmilliseconds_int)(int) | Time spent fetching resources, ms. Default 30,000. Styling and layout count only toward [getTotalMilliseconds()](gettotalmilliseconds/#gettotalmilliseconds). |
| [setReadIdleMilliseconds](setreadidlemilliseconds/#setreadidlemilliseconds_int)(int) | Idle read, ms. Default 10,000. |
| [setTotalMilliseconds](settotalmilliseconds/#settotalmilliseconds_int)(int) | Whole conversion, ms. Default 600,000. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
