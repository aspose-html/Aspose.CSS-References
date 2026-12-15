---
title: "ImageSaveOptions Class"
second_title: "Aspose.CSS for Java API Reference"
description: "Raster output. Media type defaults to Screen."
type: "docs"
weight: 220
url: "/java/com.aspose.css/imagesaveoptions/"
---
## ImageSaveOptions class

Raster output. Media type defaults to Screen.

```java
public final class ImageSaveOptions extends SaveOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [ImageSaveOptions](imagesaveoptions/#imagesaveoptions)() | Image options with the defaults. |

## Methods

| Name | Description |
| --- | --- |
| [getFormat](getformat/#getformat)() | The codec. Default Png. Jpeg has no alpha: transparent pixels are composited onto white; Png and Webp keep alpha. Page files are named .png, .jpg or .webp. |
| [getHorizontalResolution](gethorizontalresolution/#gethorizontalresolution)() | Horizontal pixel density, dots per inch. Default 96 (one pixel per CSS px). |
| [getMode](getmode/#getmode)() | Viewport (default) clips to the viewport; FullContent grows to the content; PrintPages writes one image per page, needs Print media and a stream provider. |
| [getQuality](getquality/#getquality)() | Lossy codec quality, 1 (smallest) to 100 (best). Default 100. Jpeg encodes at this quality; Webp is lossless at 100 and lossy below it; Png ignores it. |
| [getVerticalResolution](getverticalresolution/#getverticalresolution)() | Vertical pixel density, dots per inch. Default 96. |
| [setFormat](setformat/#setformat_imageformat)(ImageFormat) | The codec. Default Png. Jpeg has no alpha: transparent pixels are composited onto white; Png and Webp keep alpha. Page files are named .png, .jpg or .webp. |
| [setHorizontalResolution](sethorizontalresolution/#sethorizontalresolution_double)(double) | Horizontal pixel density, dots per inch. Default 96 (one pixel per CSS px). |
| [setMode](setmode/#setmode_imagemode)(ImageMode) | Viewport (default) clips to the viewport; FullContent grows to the content; PrintPages writes one image per page, needs Print media and a stream provider. |
| [setQuality](setquality/#setquality_int)(int) | Lossy codec quality, 1 (smallest) to 100 (best). Default 100. Jpeg encodes at this quality; Webp is lossless at 100 and lossy below it; Png ignores it. |
| [setVerticalResolution](setverticalresolution/#setverticalresolution_double)(double) | Vertical pixel density, dots per inch. Default 96. |
| [getConfiguration](../saveoptions/getconfiguration/#getconfiguration)() | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. (Inherited from [SaveOptions](../saveoptions/).) |
| [getCss](../saveoptions/getcss/#getcss)() | Media type and viewport. Getter-only. (Inherited from [SaveOptions](../saveoptions/).) |
| [getPageSetup](../saveoptions/getpagesetup/#getpagesetup)() | Page geometry and pagination. Getter-only. (Inherited from [SaveOptions](../saveoptions/).) |
| [setConfiguration](../saveoptions/setconfiguration/#setconfiguration_configuration)(Configuration) | The environment; null means defaults for a one-shot conversion. Must be null on [RenderDocument.save(SaveOptions, OutputStream)](../renderdocument/save/#save_saveoptions_outputstream), which uses the loaded one. (Inherited from [SaveOptions](../saveoptions/).) |

### See Also

* package [com.aspose.css](../)
* library [Aspose.CSS for Java](../../)
