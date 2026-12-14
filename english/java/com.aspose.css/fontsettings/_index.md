---
title: "FontSettings Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Where faces come from. Configured faces come before the bundled fallback, and the machine's installed fonts, when getUseSystemFonts(), come last."
type: "docs"
weight: 150
url: "/java/com.aspose.css/fontsettings/"
---
## FontSettings class

Where faces come from. Configured faces come before the bundled fallback, and the machine's installed fonts, when [getUseSystemFonts()](getusesystemfonts/#getusesystemfonts), come last.

```java
public final class FontSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [FontSettings](fontsettings/#fontsettings)() | Initializes a new instance of the FontSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [addFont](addfont/#addfont_byte)(byte\[\]) | Adds one font from bytes; the bytes are copied. |
| [addFontFile](addfontfile/#addfontfile_string)(String) | Adds one font file (TrueType, OpenType or a collection). |
| [getFallbackFamilies](getfallbackfamilies/#getfallbackfamilies)() | Family names tried, in order, for the initial face. Default empty. |
| [getFontsLookupFolder](getfontslookupfolder/#getfontslookupfolder)() | The configured folder, or null. |
| [getProvider](getprovider/#getprovider)() | Supplies font bytes at conversion start. Default null. |
| [getUseBundledFonts](getusebundledfonts/#getusebundledfonts)() | Whether the bundled fallback corpus is used. Default true. |
| [getUseSystemFonts](getusesystemfonts/#getusesystemfonts)() | Whether the machine's installed fonts are the last fallback: a character no configured and no bundled face maps takes an installed face that maps it. Family names never resolve to an installed face. Default true; false reads no installed font. |
| [setFallbackFamilies](setfallbackfamilies/#setfallbackfamilies_string)(String\[\]) | Family names tried, in order, for the initial face. Default empty. |
| [setFontsLookupFolder](setfontslookupfolder/#setfontslookupfolder_string)(String) | Replaces the configured folder; every font file in it is a face source. |
| [setProvider](setprovider/#setprovider_ifontprovider)(IFontProvider) | Supplies font bytes at conversion start. Default null. |
| [setUseBundledFonts](setusebundledfonts/#setusebundledfonts_boolean)(boolean) | Whether the bundled fallback corpus is used. Default true. |
| [setUseSystemFonts](setusesystemfonts/#setusesystemfonts_boolean)(boolean) | Whether the machine's installed fonts are the last fallback: a character no configured and no bundled face maps takes an installed face that maps it. Family names never resolve to an installed face. Default true; false reads no installed font. |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
