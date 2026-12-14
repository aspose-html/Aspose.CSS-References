---
title: "Configuration Class"
second_title: "Aspose.CSS for Java API Reference"
description: "The environment of one conversion: fonts, resource policy, scripting, limits and cancellation. A conversion copies the data it holds at entry; callback objects stay borrowed."
type: "docs"
weight: 10
url: "/java/com.aspose.css/configuration/"
---
## Configuration class

The environment of one conversion: fonts, resource policy, scripting, limits and cancellation. A conversion copies the data it holds at entry; callback objects stay borrowed.

```java
public final class Configuration
```

## Constructors

| Name | Description |
| --- | --- |
| [Configuration](configuration/#configuration)() | Initializes a new instance of the Configuration class. |

## Methods

| Name | Description |
| --- | --- |
| [getCancellation](getcancellation/#getcancellation)() | Polled between resource operations, layout passes, pages and writes. Default null. |
| [getFonts](getfonts/#getfonts)() | Font sources. Getter-only; created with the configuration. |
| [getLimits](getlimits/#getlimits)() | Work and size limits. Getter-only; created with the configuration. |
| [getResources](getresources/#getresources)() | Resource loading policy. Getter-only; created with the configuration. |
| [getScripting](getscripting/#getscripting)() | Script settings. Getter-only; created with the configuration. |
| [getUserScripts](getuserscripts/#getuserscripts)() | Script texts to run once after the document's own scripts. Default empty. |
| [getUserStyleSheets](getuserstylesheets/#getuserstylesheets)() | Style sheet texts with CSS user origin, resolved against the document base. Default empty. |
| [setCancellation](setcancellation/#setcancellation_icancellationsignal)(ICancellationSignal) | Polled between resource operations, layout passes, pages and writes. Default null. |
| [setUserScripts](setuserscripts/#setuserscripts_string)(String\[\]) | Script texts to run once after the document's own scripts. Default empty. |
| [setUserStyleSheets](setuserstylesheets/#setuserstylesheets_string)(String\[\]) | Style sheet texts with CSS user origin, resolved against the document base. Default empty. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
