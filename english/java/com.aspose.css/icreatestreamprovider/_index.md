---
title: "ICreateStreamProvider Interface"
second_title: "Aspose.CSS for Java API Reference"
description: "Creates one stream per output part. Each stream returned gets exactly one complete(OutputPart, OutputStream, OutputOutcome), failure included; the provider owns closing it. Calls are serial."
type: "docs"
weight: 180
url: "/java/com.aspose.css/icreatestreamprovider/"
---
## ICreateStreamProvider interface

Creates one stream per output part. Each stream returned gets exactly one [complete(OutputPart, OutputStream, OutputOutcome)](complete/#complete_outputpart_outputstream_outputoutcome), failure included; the provider owns closing it. Calls are serial.

```java
public interface ICreateStreamProvider
```

## Methods

| Name | Description |
| --- | --- |
| [complete](complete/#complete_outputpart_outputstream_outputoutcome)(OutputPart, OutputStream, OutputOutcome) | The part's stream is finished with `outcome`. |
| [getStream](getstream/#getstream_outputpart)(OutputPart) | The stream for `part`. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
