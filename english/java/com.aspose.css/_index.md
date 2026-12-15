---
title: "com.aspose.css"
second_title: "Aspose.CSS for Java API Reference"
description: "Converting HTML and CSS documents to PDF and images: the Converter entry points, results, options and settings."
type: "docs"
weight: 10
url: "/java/com.aspose.css/"
---
## Classes

| Class | Description |
| --- | --- |
| [Configuration](configuration/) | The environment of one conversion: fonts, resource policy, scripting, limits and cancellation. A conversion copies the data it holds at entry; callback objects stay borrowed. |
| [ConversionCanceledException](conversioncanceledexception/) | The conversion was cancelled through [Configuration.getCancellation()](configuration/getcancellation/#getcancellation) or a language adapter. |
| [ConversionException](conversionexception/) | A fatal conversion failure. Match on [getCode()](conversionexception/getcode/#getcode): InvalidInput, RootLoadFailed, NoFonts, UnsupportedCapability, LimitExceeded, ReadinessNotReached, PaintRefused, LayoutAborted, EvaluationLimit, OutputFailed, InternalError (an engine fault). The message is plain text ending in a code CSS-&lt;Code&gt;-nnnn that Aspose support maps to its own notes. |
| [ConversionLimits](conversionlimits/) | Work and size limits. Exhausting a global one fails the conversion with a [ConversionException](conversionexception/) naming it; a per-resource one fails that resource only. |
| [ConversionResult](conversionresult/) | What one conversion produced: a detached value that owns all its data. |
| [ConversionTimings](conversiontimings/) | Wall-clock phase timings, milliseconds. |
| [Converter](converter/) | One-shot HTML to PDF or PNG conversion. A lone string input is a file path; markup goes through the overloads that also take a base URI. Caller streams are read from their current position and never closed. A file output is written beside the target and moved over it when complete. |
| [ConverterAsync](converterasync/) | The .NET task adapter over [Converter](converter/), outside the portable surface. Arguments and options are refused and the configuration copied before the task is scheduled; the conversion runs on a pool thread. Token cancellation ends the task as canceled, at the next checkpoint; [Configuration.getCancellation()](configuration/getcancellation/#getcancellation) faults it with [ConversionCanceledException](conversioncanceledexception/), and a limit faults it with [ConversionException](conversionexception/). |
| [CssOptions](cssoptions/) | Media type and viewport, in CSS px. |
| [Diagnostic](diagnostic/) | One diagnostic. [getCode()](diagnostic/getcode/#getcode), [getPhase()](diagnostic/getphase/#getphase) and [getSeverity()](diagnostic/getseverity/#getseverity) are stable vocabularies to match on; [getMessage()](diagnostic/getmessage/#getmessage) is prose for people. |
| [DiagnosticReport](diagnosticreport/) | The diagnostics of a conversion, capped at [ConversionLimits.getMaxDiagnostics()](conversionlimits/getmaxdiagnostics/#getmaxdiagnostics); entries past the cap are counted in [getTruncatedCount()](diagnosticreport/gettruncatedcount/#gettruncatedcount), never silently hidden. |
| [EvaluationLimitException](evaluationlimitexception/) | Thrown in evaluation mode when the process passes the document cap or a document passes a size ceiling. The first line of the message is the sentence the README gives for the cap. |
| [FontData](fontdata/) | Font bytes supplied by [IFontProvider](ifontprovider/). |
| [FontSettings](fontsettings/) | Where faces come from. Configured faces come before the bundled fallback, and the machine's installed fonts, when [getUseSystemFonts()](fontsettings/getusesystemfonts/#getusesystemfonts), come last. |
| [HtmlSource](htmlsource/) | Where the HTML comes from. A path's directory becomes an allowed file root; string and stream bases are absolute http(s) or file URIs, or about:blank. |
| [ImageSaveOptions](imagesaveoptions/) | Raster output. Media type defaults to Screen. |
| [Length](length/) | An immutable absolute length. 96 CSS px = 72 pt = 25.4 mm. |
| [License](license/) | Applies a licence in the Aspose licence file format to this process. Without one the library runs in evaluation mode: full output, a per-process document cap, size ceilings and a metadata mark (see [EvaluationLimitException](evaluationlimitexception/)). A licence can also be given by the ASPOSE\_CSS\_LICENSE environment variable, a path or the base64 of the file. |
| [Margin](margin/) | Immutable page margins. |
| [Metered](metered/) | Applies a metered licence to this process: the public and private keys of a metered subscription, authenticated with the Aspose licensing service, make the library run without the evaluation limits and mark, as a licence file applied with [License](license/) does. The licence file is checked first; a metered key is used beside it. Nothing of the metered licensing runs, and no network request is sent, until [setMeteredKey(String, String)](metered/setmeteredkey/#setmeteredkey_string_string) is called. |
| [OperationCanceledException](operationcanceledexception/) | An operation was cancelled (.NET's System.OperationCanceledException). The base of `ConversionCanceledException`: catch it to take every cancellation the API reports. |
| [OutputPart](outputpart/) | One output part: the whole PDF, the one image, or one page image. |
| [Page](page/) | An immutable page: a sheet size and margins. Either may be null (unspecified). |
| [PageInfo](pageinfo/) | One page written. |
| [PageSetup](pagesetup/) | API page geometry. Fallback paper is A4 portrait with zero margins. Side-specific pages override [getAnyPage()](pagesetup/getanypage/#getanypage); [getFirstPage()](pagesetup/getfirstpage/#getfirstpage) wins on page one; the first page is a right page. |
| [PdfSaveOptions](pdfsaveoptions/) | PDF output. Media type defaults to Print. |
| [RenderDocument](renderdocument/) | A document loaded once and saved any number of times, each save with its own media and page options. Saves use the configuration captured at [load(HtmlSource, Configuration)](renderdocument/load/#load_htmlsource_configuration); a save whose options carry a configuration is rejected. Saves are serialised per document. |
| [ResourceFailure](resourcefailure/) | One failed or denied resource. |
| [ResourceHeader](resourceheader/) | A request header sent only to its exact origin. |
| [ResourceRequest](resourcerequest/) | One resource request handed to [IResourceLoader](iresourceloader/). |
| [ResourceResponse](resourceresponse/) | One hop's answer: a body with a status and media type, or a redirect. |
| [ResourceSettings](resourcesettings/) | Resource policy: network, a caller loader, allowed origins and file roots, headers. |
| [ResourceSummary](resourcesummary/) | Resource outcomes. Missing (Failed) and blocked (Denied) stay distinct. |
| [SaveOptions](saveoptions/) | The options every output takes. Closed: use [PdfSaveOptions](pdfsaveoptions/) or [ImageSaveOptions](imagesaveoptions/). |
| [ScriptingSettings](scriptingsettings/) | Script settings. Scripts run only when [getEnabled()](scriptingsettings/getenabled/#getenabled) is set; the default runs none. |
| [Size](size/) | An immutable page sheet size. |

## Interfaces

| Interface | Description |
| --- | --- |
| [ICancellationSignal](icancellationsignal/) | A cooperative cancellation request, polled by the conversion. |
| [ICreateStreamProvider](icreatestreamprovider/) | Creates one stream per output part. Each stream returned gets exactly one [complete(OutputPart, OutputStream, OutputOutcome)](icreatestreamprovider/complete/#complete_outputpart_outputstream_outputoutcome), failure included; the provider owns closing it. Calls are serial. |
| [IFontProvider](ifontprovider/) | Supplies font bytes, not host metrics. |
| [IResourceLoader](iresourceloader/) | A caller loader. When set it answers every http(s) request that passes policy, in place of the built-in loaders. It returns one hop: a body or a redirect, which re-enters the policy checks. Calls are serial and must honour cancellation. |

## Enumerations

| Enumeration | Description |
| --- | --- |
| [ConversionCompletion](conversioncompletion/) | How a returned conversion completed. |
| [ImageFormat](imageformat/) | The image codec. |
| [ImageMode](imagemode/) | What an image shows. |
| [LicenseState](licensestate/) | Whether this process runs under a verified licence or in evaluation mode. |
| [MediaType](mediatype/) | The media the document is laid out for. |
| [OutputOutcome](outputoutcome/) | How a part's output ended. |
| [PaginationMode](paginationmode/) | How print output is split into pages. |
| [PdfConformance](pdfconformance/) | The PDF profile asked for. |
| [ResourceKind](resourcekind/) | What a resource is for. |
