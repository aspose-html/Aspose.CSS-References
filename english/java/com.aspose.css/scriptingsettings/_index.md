---
title: "ScriptingSettings Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Script settings. Scripts run only when getEnabled() is set; the default runs none."
type: "docs"
weight: 480
url: "/java/com.aspose.css/scriptingsettings/"
---
## ScriptingSettings class

Script settings. Scripts run only when [getEnabled()](getenabled/#getenabled) is set; the default runs none.

```java
public final class ScriptingSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [ScriptingSettings](scriptingsettings/#scriptingsettings)() | Initializes a new instance of the ScriptingSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [getClockUnixMilliseconds](getclockunixmilliseconds/#getclockunixmilliseconds)() | The document clock's start, Unix ms. Default 0. |
| [getEnabled](getenabled/#getenabled)() | Whether document and user scripts run. Default false: scripts are not run and their count is reported as an Information diagnostic ScriptsDisabled. When set, the document's scripts run in document order, then [Configuration.getUserScripts()](../configuration/getuserscripts/#getuserscripts), and the mutated document is laid out. Scripts reach no .NET type, make no network or file request except through [ResourceSettings](../resourcesettings/), and stop at the budgets below. A script's error is reported as ScriptError and a budget reached as ScriptLimitExceeded; neither stops the conversion. |
| [getMaxMemoryBytes](getmaxmemorybytes/#getmaxmemorybytes)() | Script memory budget, bytes. Default 64 MiB. |
| [getMaxStatements](getmaxstatements/#getmaxstatements)() | Script statement budget. Default 1,000,000. |
| [getMaxTimerCallbacks](getmaxtimercallbacks/#getmaxtimercallbacks)() | Timer callbacks run at most. Default 1000. |
| [getRandomSeed](getrandomseed/#getrandomseed)() | The random seed. Default 0. |
| [getReadyFunction](getreadyfunction/#getreadyfunction)() | A document function that must return true before rendering. Default null. A value that is not reached within the budget fails with ReadinessNotReached. |
| [getTimeoutMilliseconds](gettimeoutmilliseconds/#gettimeoutmilliseconds)() | Script wall-clock budget, ms. Default 2000. |
| [getTimerHorizonMilliseconds](gettimerhorizonmilliseconds/#gettimerhorizonmilliseconds)() | Virtual time horizon for timers, ms. Default 1000. |
| [setClockUnixMilliseconds](setclockunixmilliseconds/#setclockunixmilliseconds_long)(long) | The document clock's start, Unix ms. Default 0. |
| [setEnabled](setenabled/#setenabled_boolean)(boolean) | Whether document and user scripts run. Default false: scripts are not run and their count is reported as an Information diagnostic ScriptsDisabled. When set, the document's scripts run in document order, then [Configuration.getUserScripts()](../configuration/getuserscripts/#getuserscripts), and the mutated document is laid out. Scripts reach no .NET type, make no network or file request except through [ResourceSettings](../resourcesettings/), and stop at the budgets below. A script's error is reported as ScriptError and a budget reached as ScriptLimitExceeded; neither stops the conversion. |
| [setMaxMemoryBytes](setmaxmemorybytes/#setmaxmemorybytes_long)(long) | Script memory budget, bytes. Default 64 MiB. |
| [setMaxStatements](setmaxstatements/#setmaxstatements_long)(long) | Script statement budget. Default 1,000,000. |
| [setMaxTimerCallbacks](setmaxtimercallbacks/#setmaxtimercallbacks_int)(int) | Timer callbacks run at most. Default 1000. |
| [setRandomSeed](setrandomseed/#setrandomseed_long)(long) | The random seed. Default 0. |
| [setReadyFunction](setreadyfunction/#setreadyfunction_string)(String) | A document function that must return true before rendering. Default null. A value that is not reached within the budget fails with ReadinessNotReached. |
| [setTimeoutMilliseconds](settimeoutmilliseconds/#settimeoutmilliseconds_int)(int) | Script wall-clock budget, ms. Default 2000. |
| [setTimerHorizonMilliseconds](settimerhorizonmilliseconds/#settimerhorizonmilliseconds_int)(int) | Virtual time horizon for timers, ms. Default 1000. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
