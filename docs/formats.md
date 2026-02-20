# Supported Formats — VRScan3D

VRScan3D supports **13 export formats** and **9 import formats**, ensuring compatibility with all major point cloud processing software.

---

## Export Formats

### LiDAR Industry Standards

| Format | Extension | Description | Compatible Software |
|--------|-----------|-------------|-------------------|
| **E57** | `.e57` | ASTM E2807 standard for 3D imaging data. The most widely accepted format for interoperability between scanning software. Supports metadata, color, intensity, and scanner position. | CloudCompare, Autodesk ReCap, FARO SCENE, Leica Cyclone, Trimble RealWorks |
| **LAS** | `.las` | ASPRS LiDAR Data Exchange Format. The industry standard for airborne and terrestrial LiDAR data. Supports classification, color, intensity, and GPS time. | CloudCompare, LAStools, QGIS, ArcGIS, Global Mapper, TerraScan |
| **LAZ** | `.laz` | Compressed LAS format. Typically 7-15x smaller than LAS with no data loss. Essential for archiving and sharing large datasets. | CloudCompare, LAStools, QGIS, ArcGIS, PDAL |
| **PTX** | `.ptx` | Leica exchange format. Grid-organized point cloud with scanner position matrix. Maintains the original scan structure (rows and columns). | Leica Cyclone, CloudCompare, Autodesk ReCap |

### Point Cloud Formats

| Format | Extension | Description | Compatible Software |
|--------|-----------|-------------|-------------------|
| **PLY** | `.ply` | Stanford Polygon File Format. Supports ASCII and binary encoding. Widely used in research, 3D printing, and mesh processing. Includes normals and colors. | MeshLab, CloudCompare, Blender, Open3D, PCL |
| **PTS** | `.pts` | Leica point cloud format. Simple ASCII format with XYZ, intensity, and RGB. Easy to parse and widely supported. | Leica Cyclone, CloudCompare, most point cloud software |
| **XYZ** | `.xyz` | Simple coordinate format. Minimal overhead — just X, Y, Z coordinates with optional intensity and RGB. Universal compatibility. | Any text editor, CloudCompare, MATLAB, Python, virtually any software |

### Text & Data Formats

| Format | Extension | Description | Compatible Software |
|--------|-----------|-------------|-------------------|
| **CSV** | `.csv` | Comma-separated values with headers. Includes all point attributes (position, color, intensity, normals). Ideal for spreadsheet analysis and custom processing. | Excel, Google Sheets, Python (pandas), MATLAB, R |
| **JSON** | `.json` | Structured data format with full metadata. Supports pretty-printing for readability. Includes scan statistics and configuration. | Custom web applications, Python, Node.js, any JSON parser |
| **XML** | `.xml` | Tagged data format with optional XSD schema. Suitable for enterprise systems and structured data pipelines. | Enterprise systems, XSLT processors, custom workflows |
| **TXT** | `.txt` | Custom template format. Define your own output format using placeholders ({X}, {Y}, {Z}, {R}, {G}, {B}, etc.). Maximum flexibility for specialized workflows. | Any text editor, custom parsers |

### Binary Format

| Format | Extension | Description | Compatible Software |
|--------|-----------|-------------|-------------------|
| **Binary** | `.bin` | Compressed binary format for maximum performance. Smallest file size with fastest read/write speed. Optional compression. | VRScan3D, custom binary readers |

---

## Import Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| **LAS** | `.las` | Full LAS 1.2-1.4 support with all point record formats |
| **LAZ** | `.laz` | Compressed LAS — decompressed automatically on import |
| **E57** | `.e57` | ASTM E2807 with metadata extraction |
| **PTX** | `.ptx` | Grid-organized Leica format with scanner matrix |
| **PLY** | `.ply` | Both ASCII and binary variants |
| **PTS** | `.pts` | Leica point format |
| **XYZ** | `.xyz` | Auto-detection of column layout |
| **CSV** | `.csv` | Automatic header detection and column mapping |
| **JSON** | `.json` | VRScan3D JSON format with metadata |

---

## Format Recommendations

### For archiving and sharing
**E57** — Maximum interoperability, includes metadata, widely supported by all major software.

### For GIS workflows
**LAS/LAZ** — ASPRS standard, supported by all GIS platforms. Use LAZ for storage savings.

### For mesh processing
**PLY** — Includes normals, supported by MeshLab, Blender, and research tools.

### For quick inspection
**XYZ** or **PTS** — Simple, fast, open in any text editor or point cloud viewer.

### For data analysis
**CSV** or **JSON** — Import directly into Python, MATLAB, R, or spreadsheet software.

### For maximum performance
**Binary** — Fastest I/O, smallest files. Best for real-time applications.

### For Leica workflows
**PTX** — Maintains grid structure, compatible with Cyclone and ReCap.

---

## File Size Estimates

Approximate file sizes for a 1-million-point cloud with RGB and intensity:

| Format | Approximate Size | Notes |
|--------|-----------------|-------|
| E57 | ~25 MB | Compressed, includes metadata |
| LAS | ~28 MB | Uncompressed binary |
| LAZ | ~4 MB | Compressed (~7x smaller than LAS) |
| PTX | ~40 MB | ASCII with grid header |
| PLY (ASCII) | ~45 MB | Human-readable |
| PLY (Binary) | ~20 MB | Compact binary |
| PTS | ~35 MB | ASCII with intensity |
| XYZ | ~25 MB | Minimal ASCII |
| CSV | ~50 MB | Full attributes with headers |
| JSON | ~80 MB | Structured with metadata |
| Binary | ~16 MB | Compressed VRScan3D format |

*Actual sizes vary based on point attributes, precision, and coordinate range.*

---

*VRScan3D exports are compatible with industry-standard software. For specific compatibility questions, please contact us at [www.platanogames.es](https://www.platanogames.es).*
