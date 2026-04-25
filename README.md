# Public-Tools-Downloads

Public release downloads for Windows tools related to Cellebrite workflows.

## Release `v1.0.0`

### Included ZIP files

| File | Purpose | ZIP size |
| --- | --- | ---: |
| `INSTALL_SP-eed_Calc_PA_KML.zip` | Evaluates KML files exported from Cellebrite Physical Analyzer, calculates distance / time / speed between GPS points, and creates HTML maps. | 48,488,039 bytes |
| `INSTALL_SP-UFDR-INFO.zip` | Reads Cellebrite UFDR files, extracts case and device information, and can optionally count pictures and videos in the archive. | 617,736 bytes |

### SHA-256

```text
INSTALL_SP-eed_Calc_PA_KML.zip  43b7a995c58c9c2ce67611f31b9f147f0c63ed07b22f92fa83530b76e98bb34c
INSTALL_SP-UFDR-INFO.zip        77a4d7349df81b5d9b16517339833e459fe932663505db4aba15c761f1414304
```

### Download links

- [INSTALL_SP-eed_Calc_PA_KML.zip](https://github.com/cybersecurity-packet/Public-Tools-Downloads/releases/download/v1.0.0/INSTALL_SP-eed_Calc_PA_KML.zip)
- [INSTALL_SP-UFDR-INFO.zip](https://github.com/cybersecurity-packet/Public-Tools-Downloads/releases/download/v1.0.0/INSTALL_SP-UFDR-INFO.zip)

## Archive contents

<h3><u><code>INSTALL_SP-eed_Calc_PA_KML.zip</code></u></h3>

<img src="images/INSTALL_SP-EED_CALC_PA_KML.png" alt="SP-eed_Calc_PA_KML screenshot" width="931">

Archive summary: 16 files, 5 directories, 54,717,392 bytes uncompressed.

```text
INSTALL_SP-eed_Calc_PA_KML.zip
`-- INSTALL_SP-eed_Calc_PA_KML/
    |-- README-DE.txt                                                5,895 B
    |-- README-EN.txt                                                5,366 B
    |-- bin/
    |   |-- SP-eed_Calc_PA_KML.exe                              48,489,338 B
    |   `-- sp_local_tileserver_assets/
    |       |-- bootstrap.bundle.min.js                              80,496 B
    |       |-- ...
    `-- Demo/
        |-- 15042026-103959___15042026-111359 Locations.kml         265,490 B
        |-- 15042026-103959___15042026-111359 Locations_map.html  2,560,712 B
        `-- 15042026-103959___15042026-111359 Locations_map-local-tileserver.html  [2,859,786 B]
```

Notes:

- Main payload is a single Windows executable plus local Leaflet / Bootstrap / jQuery assets.
- The ZIP also includes a demo KML and two generated HTML map examples.
- Based on the bundled readme, the tool is intended to process `*.kml` exports from Cellebrite Physical Analyzer and create route visualizations with calculated segment speeds.

<h3><u><code>INSTALL_SP-UFDR-INFO.zip</code></u></h3>

<img src="images/INSTALL_SP-UFDR-INFO.png" alt="SP-UFDR-INFO screenshot" width="931">

Archive summary: 10 files, 2 directories, 2,022,813 bytes uncompressed.

```text
INSTALL_SP-UFDR-INFO.zip
`-- INSTALL_SP-UFDR-INFO/
    |-- Hickman-ufdr-demo.png                                       20,935 B
    |-- README.md                                                    2,145 B
    `-- net8.0-windows/
        |-- SP-UFDR-INFO.dll                                       578,560 B
        |-- SP-UFDR-INFO.exe                                       422,400 B
        |-- SP-UFDR-INFO.pdb                                        21,128 B
        `-- ...
```

Notes:

- This package is a `.NET 8` Windows build
- The archive contains the application, runtime metadata, SharpZipLib dependencies, a screenshot, and a bundled README.
- Based on the bundled readme, the tool supports drag and drop as well as command-line usage and can optionally count pictures and videos inside a UFDR archive.

## Quick comparison

| ZIP file | Packaging style | Main executable path |
| --- | --- | --- |
| `INSTALL_SP-eed_Calc_PA_KML.zip` | Single EXE plus web-map assets and demo files | `INSTALL_SP-eed_Calc_PA_KML/bin/SP-eed_Calc_PA_KML.exe` |
| `INSTALL_SP-UFDR-INFO.zip` | .NET 8 Windows app with DLL/runtime files | `INSTALL_SP-UFDR-INFO/net8.0-windows/SP-UFDR-INFO.exe` |

## Downloads

| Scope | Badge |
| --- | --- |
| All | ![Total downloads](https://img.shields.io/github/downloads/cybersecurity-packet/Public-Tools-Downloads/total?label=) |
| `INSTALL_SP-eed_Calc_PA_KML.zip` | ![Downloads for INSTALL_SP-eed_Calc_PA_KML.zip](https://img.shields.io/github/downloads/cybersecurity-packet/Public-Tools-Downloads/latest/INSTALL_SP-eed_Calc_PA_KML.zip?label=&displayAssetName=false) |
| `INSTALL_SP-UFDR-INFO.zip` | ![Downloads for INSTALL_SP-UFDR-INFO.zip](https://img.shields.io/github/downloads/cybersecurity-packet/Public-Tools-Downloads/latest/INSTALL_SP-UFDR-INFO.zip?label=&displayAssetName=false) |
