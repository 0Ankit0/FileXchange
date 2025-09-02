# FileExchange Project Documentation

## Overview

This project is a cross-platform .NET MAUI Blazor Hybrid application that enables users to convert files between a wide range of formats (e.g., PDF, DOCX, XLSX, CSV, JPG, PNG, etc.). It features a modern UI using MudBlazor and Tailwind CSS.

## Features

- Convert files between as many formats as possible: - PDF ↔ DOCX (PDFsharp/MigraDoc, DocX, Aspose.Total, Spire.Doc, GemBox.Document, GroupDocs.Conversion, Syncfusion, SautinSoft, IronPDF) - DOCX ↔ PDF (PDFsharp/MigraDoc, DocX, Aspose.Total, Spire.Doc, GemBox.Document, GroupDocs.Conversion, Syncfusion, SautinSoft, IronPDF) - XLSX ↔ CSV (ClosedXML, EPPlus, NPOI, GemBox.Spreadsheet, Aspose.Total, Spire.XLS, GroupDocs.Conversion, Syncfusion, SautinSoft) - XLSX ↔ XLS (ClosedXML, EPPlus, NPOI, GemBox.Spreadsheet, Aspose.Total, Spire.XLS, GroupDocs.Conversion, Syncfusion, SautinSoft) - XLSX ↔ ODS (GemBox.Spreadsheet, Aspose.Total, GroupDocs.Conversion, Syncfusion) - XLSX ↔ HTML (ClosedXML, EPPlus, NPOI, GemBox.Spreadsheet, Aspose.Total, Spire.XLS, GroupDocs.Conversion, Syncfusion) - PPTX ↔ PDF (Aspose.Total, GroupDocs.Conversion, Syncfusion, SautinSoft) - PPTX ↔ DOCX (Aspose.Total, GroupDocs.Conversion, Syncfusion) - ODT ↔ DOCX (Aspose.Total, GroupDocs.Conversion, Syncfusion) - RTF ↔ DOCX (Aspose.Total, GroupDocs.Conversion, Syncfusion, SautinSoft) - TXT ↔ PDF/DOCX/HTML (Aspose.Total, GroupDocs.Conversion, Syncfusion, SautinSoft, IronPDF, Markdig) - EPUB ↔ PDF/DOCX (Aspose.Total, GroupDocs.Conversion, Syncfusion) - HTML ↔ PDF/DOCX (Aspose.Total, GroupDocs.Conversion, Syncfusion, IronPDF, Markdig, HtmlToDocx) - CSV ↔ XLSX/ODS/JSON/XML (ClosedXML, EPPlus, NPOI, GemBox.Spreadsheet, Aspose.Total, Spire.XLS, CsvHelper, Newtonsoft.Json, System.Text.Json, System.Xml, YamlDotNet) - JPG ↔ PNG (ImageSharp, SkiaSharp, Magick.NET, FreeImage-dotnet-core, OpenCvSharp) - PNG ↔ BMP/GIF/TIFF/WebP (ImageSharp, SkiaSharp, Magick.NET, FreeImage-dotnet-core, OpenCvSharp) - GIF ↔ MP4/WebP (FFmpeg.AutoGen, Xabe.FFmpeg, Magick.NET) - TIFF ↔ PDF/JPG/PNG (ImageSharp, SkiaSharp, Magick.NET, FreeImage-dotnet-core, OpenCvSharp, Aspose.Total) - BMP ↔ JPG/PNG (ImageSharp, SkiaSharp, Magick.NET, FreeImage-dotnet-core, OpenCvSharp) - WebP ↔ JPG/PNG (ImageSharp, SkiaSharp, Magick.NET, FreeImage-dotnet-core, OpenCvSharp) - RAW ↔ JPG/PNG/TIFF (Magick.NET, FreeImage-dotnet-core, RawNet, LibRaw.NET) - SVG ↔ PDF/PNG/JPG (SVG2PDF, Magick.NET, Aspose.Total, GroupDocs.Conversion) - EPS ↔ PDF/PNG/JPG (Aspose.Total, GroupDocs.Conversion, Magick.NET) - PSD ↔ PNG/JPG (Magick.NET, FreeImage-dotnet-core, Aspose.Total) - ICO ↔ PNG/JPG (Magick.NET, FreeImage-dotnet-core) - DICOM ↔ PNG/JPG (fo-dicom, Magick.NET, FreeImage-dotnet-core) - DWG/DXF ↔ PDF/SVG/PNG (netDxf, Aspose.CAD, GroupDocs.Conversion, libopencad) - SHP/GeoJSON ↔ KML/GPX (NetTopologySuite, GDAL.NET, SharpMap) - FIT/GPX ↔ CSV/JSON (fit2gpx, GeoJSON.NET) - SRT ↔ VTT/ASS (Subby, Subtitle.js, Pyasstosrt, SRT VTT Parser) - MP3 ↔ WAV/AAC/OGG/FLAC/MIDI (NAudio, FFmpeg.AutoGen, Xabe.FFmpeg) - WAV ↔ MP3/AAC/OGG/FLAC/MIDI (NAudio, FFmpeg.AutoGen, Xabe.FFmpeg) - FLAC ↔ MP3/WAV (NAudio, FFmpeg.AutoGen, Xabe.FFmpeg) - MIDI ↔ WAV/MP3 (NAudio, FFmpeg.AutoGen) - MP4 ↔ AVI/MKV/WEBM (FFmpeg.AutoGen, Xabe.FFmpeg) - MOV ↔ MP4/AVI (FFmpeg.AutoGen, Xabe.FFmpeg) - ZIP ↔ 7z/RAR/TAR/GZIP (SharpZipLib, System.IO.Compression, SevenZipSharp, SharpCompress) - JSON ↔ CSV/XML/YAML (CsvHelper, Newtonsoft.Json, System.Text.Json, System.Xml, YamlDotNet) - XML ↔ CSV/JSON/YAML (CsvHelper, Newtonsoft.Json, System.Text.Json, System.Xml, YamlDotNet) - YAML ↔ JSON/XML (YamlDotNet, Newtonsoft.Json, System.Text.Json, System.Xml) - NetCDF/HDF5/FITS ↔ CSV/JSON (Microsoft.Research.Science.Data, HDF.PInvoke, asdf-dotnet) - FHIR ↔ HL7/CSV/JSON/XML (Microsoft.FHIR.Converter) - EPUB/MOBI/AZW3 ↔ PDF/HTML/TXT (EpubReader, Aspose.Total, GroupDocs.Conversion, Calibre CLI)
- User-friendly interface with MudBlazor components
- Responsive design with Tailwind CSS
- Drag-and-drop file upload
- Progress indicators and notifications
- Download converted files

## Technology Stack

- .NET MAUI Blazor Hybrid
- MudBlazor (UI components)
- Tailwind CSS (styling)

### File Conversion Libraries (for as many file types as possible)

#### Document Conversion

- **PDFsharp/MigraDoc**: PDF creation and processing
- **DocX**: DOCX manipulation (Xceed.Words.NET)
- **Open XML SDK**: DOCX, XLSX, PPTX (Microsoft.Office.OpenXml)
- **ClosedXML**: XLSX, CSV (Excel file manipulation)
- **GemBox.Document**: DOCX, PDF, HTML, RTF, TXT, ODT, EPUB, XPS, image formats (commercial, free limited)
- **GemBox.Spreadsheet**: XLSX, XLS, CSV, ODS, HTML, PDF, XPS, image formats (commercial, free limited)
- **Aspose.Total**: DOC, DOCX, PDF, XLS, XLSX, PPT, PPTX, HTML, images, and more (commercial)
- **Spire.Doc/Spire.PDF/Spire.XLS**: DOC, DOCX, PDF, XLS, XLSX, HTML, images, and more (commercial, free limited)
- **PdfiumViewer**: PDF rendering and conversion
- **iTextSharp**: PDF creation and manipulation (AGPL/commercial)
- **PdfPig**: PDF reading and extraction
- **PdfToText**: PDF to text extraction
- **TikaOnDotNet**: Apache Tika wrapper for extracting text and metadata from many formats

#### Image Conversion

- **ImageSharp**: JPG, PNG, BMP, GIF, TIFF, WebP, and more
- **SkiaSharp**: Cross-platform 2D graphics (supports many image formats)
- **Magick.NET**: ImageMagick wrapper for .NET (hundreds of formats)
- **FreeImage-dotnet-core**: FreeImage wrapper for .NET
- **OpenCvSharp**: OpenCV wrapper for .NET (image and video processing)

#### Audio/Video Conversion

- **NAudio**: WAV, MP3, AAC, and more (audio manipulation)
- **FFmpeg.AutoGen**: FFmpeg bindings for .NET (audio/video conversion, requires FFmpeg binaries)
- **Xabe.FFmpeg**: High-level FFmpeg wrapper for .NET

#### Archive/Compression

- **SharpZipLib**: ZIP, GZIP, TAR, BZIP2
- **System.IO.Compression**: ZIP (built-in)
- **SevenZipSharp**: 7z, ZIP, RAR, TAR, GZIP, BZIP2

#### Other Useful Libraries

- **CsvHelper**: CSV parsing and writing
- **HtmlAgilityPack**: HTML parsing and manipulation
- **YamlDotNet**: YAML parsing and writing
- **Newtonsoft.Json / System.Text.Json**: JSON parsing and writing
- **XmlSerializer / System.Xml**: XML parsing and writing

> **Note:** Some libraries are commercial or have free limited versions. Choose based on your licensing needs and required formats.

## Getting Started

1. **Clone the repository**
2. **Install dependencies**
   - .NET 8 SDK or later
   - Node.js (for Tailwind CSS)
   - Restore NuGet and npm packages
3. **Build and run the project**
   - Use Visual Studio or `dotnet build`/`dotnet run`

## Usage

- Select or drag-and-drop a file
- Choose the target format
- Click 'Convert'
- Download the converted file

## Extending File Support

To add more file conversions:

- Add/extend service classes for new formats
- Register new converters in the DI container
- Update the UI to include new options

## Contributing

- Fork the repo and create a feature branch
- Submit pull requests with clear descriptions
- Follow code style and commit guidelines

## License

MIT License

---

_For more details, see the README.md and code comments._
