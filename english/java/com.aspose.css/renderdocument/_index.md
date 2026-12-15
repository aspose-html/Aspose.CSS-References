---
title: "RenderDocument Class"
second_title: "Aspose.CSS for Java API Reference"
description: "A document loaded once and saved any number of times, each save with its own media and page options. Saves use the configuration captured at load(HtmlSource, Configuration); a save whose options carry a configuration is rejected. Saves are serialised per document."
type: "docs"
weight: 390
url: "/java/com.aspose.css/renderdocument/"
---
## RenderDocument class

A document loaded once and saved any number of times, each save with its own media and page options. Saves use the configuration captured at [load(HtmlSource, Configuration)](load/#load_htmlsource_configuration); a save whose options carry a configuration is rejected. Saves are serialised per document.

```java
public final class RenderDocument implements AutoCloseable
```

## Methods

| Name | Description |
| --- | --- |
| [close](close/#close)() | Releases the loaded document; later calls throw `IllegalStateException`. |
| [getDiagnostics](getdiagnostics/#getdiagnostics)() | The preparation diagnostics; each save's result includes them. |
| static [load](load/#load_htmlsource_configuration)(HtmlSource, Configuration) | Reads and parses `source` under `configuration`, copied now. |
| [save](save/#save_saveoptions_icreatestreamprovider)(SaveOptions, ICreateStreamProvider) | Saves to the streams `output` creates, one per part. |
| [save](save/#save_saveoptions_outputstream)(SaveOptions, OutputStream) | Saves to `output`, left open. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
