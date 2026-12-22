# ConvX conversion packages

[ConvX](https://github.com/Norin-Media/ConvX) installs only the file types you select. Files are converted locally. This repository hosts signed catalogs and versioned engine packages. The app verifies the catalog signature and each download before extraction.

## Windows x64 · revision 1

| Package | Version | Upstream source and notices |
| --- | --- | --- |
| LibreOffice | 26.8.4.1 | [Corresponding source archives](https://download.documentfoundation.org/libreoffice/src/26.8.4/) · [Source tree](https://github.com/LibreOffice/core/tree/5c56e20be6e87f32decd2f2b2a1193561a2fb49b) · MPL 2.0 and component licenses |
| FFmpeg | 9.0.2 | [Complete corresponding source, dependency sources and build scripts](sources/SOURCE.txt) · [Build provenance](sources/PROVENANCE.json) · GPL v3 or later |
| ImageMagick | 7.1.2-38 | [Source](https://github.com/ImageMagick/ImageMagick/tree/7.1.2-38) · [Notices](sources/NOTICE.txt) |
| Assimp | 6.0.6 | [Source](https://github.com/assimp/assimp/tree/v6.0.6) · [ConvX adapter](sources/model.cpp) · BSD 3-Clause |
| Dasel | 3.12.1 | [Source](https://github.com/TomWright/dasel/tree/v3.12.1) · MIT |
| VTracer | 1.0.0 | [Source](https://github.com/visioncortex/vtracer/tree/1.0.0) · MIT |
| Poppler | 26.09.0 | Direct download from [poppler-windows](https://github.com/oschwartz10612/poppler-windows/releases/tag/v26.09.0-0) |
| Pandoc | 3.15 | Direct download from [Pandoc](https://github.com/jgm/pandoc/releases/tag/3.15) |

The [license directory](licenses) contains project terms. Each third-party component retains its original license. The ConvX adapter and scripts use the [ConvX license](https://github.com/Norin-Media/ConvX/blob/main/LICENSE).

The Office archive uses an administrative extraction of the [official MSI](https://download.documentfoundation.org/libreoffice/stable/26.8.4/win/x86_64/LibreOffice_26.8.4_Win_x86-64.msi) with SHA-256 `ee44cbdb322e78eb730ccc4f6a3363443f71918b8ac7970dd3297a44da4588db`. The archive excludes the installer, help, system folders and optional dictionaries. No source files were modified. See [packaging script](sources/pack-windows.mjs).

## Optional vector package

ConvX 0.3.1 uses [catalog v2](catalog/v2) for Windows x64, Linux x64 and macOS on Intel and Apple Silicon. It downloads [Inkscape 1.4.4](https://inkscape.org/release/inkscape-1.4.4/) directly from the project on request. [Source](https://gitlab.com/inkscape/inkscape) · [License](licenses/Inkscape.txt). Earlier clients continue to use catalog v1.

## Linux x64 · revision 1

ConvX 0.3.2 installs the same nine optional converters on Linux x64 and Windows x64. [Linux downloads](https://github.com/Norin-Media/ConvX-Engines/releases/tag/linux-x64-r1) include Ubuntu 22.04 dependencies and copyright files. [Build scripts](sources) stage LibreOffice, ImageMagick, FFmpeg, Poppler and Assimp from [Ubuntu](https://launchpad.net/ubuntu/jammy/+sources), [Pandoc](https://github.com/jgm/pandoc/releases/tag/3.15) and [Dasel](https://github.com/TomWright/dasel/releases/tag/v3.12.1). [VTracer](https://github.com/visioncortex/vtracer/releases/tag/1.0.0) and Inkscape downloads come directly from upstream.
