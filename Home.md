## Open Data Registration Tool JSON API
The Open Data Registration Tool accepts a single query parameter *representations* that has to contain an encoded JSON array of the following format:

    [{
        "name": "name",
        "description": "description",
        "contentlocation": "http://127.0.0.1/",
        "contenttype": "contenttype",
        "type": "type",
        "function": "function",
        "protocol": "protocol"
    }]

A JSON array *representations* array submitted to the Open Data Registration Tool must contain at least one element. Only the values of *contentlocation*, *contenttype* and *function* of the first array element are shown in the Open Data Registration Tool. 

### Specification
The *representation* JSON object is a description of the “physical” representation of a dataset. This is in line with the specification of SWITCH-ON's [Standard Information Model for Meta-Data](https://switchonproject.github.io/cids-custom-switchon-server/assets/D2_6_FINAL_270614.pdf) (SIM): A resource (dataset) may have different representations. For example, a dataset may be available in different formats (WMS, WSF, downloadable SHP File) or an aggregated representation of the data for enabling preview and search functionality may exist.

The *representation* JSON object defines the following properties:

- **name** name of the representation (mandatory)
- **description** description of the representation (optional)
- **contentlocation** URI (link) of the representation (mandatory)
- **contenttype** content type of the representation (mandatory)
- **type** type of the representation (mandatory)
- **function** function of the contentlocation link (mandatory)
- **protocol** protocol of the contentlocation link (mandatory)

Apart from *name*, *description* and *contentlocation*, the value of the properties must comply to predefined "*tags*" defined in the SIM. The allowed values for *contenttype*, *type*, *function* and *protocol* are listed below.

#### contentype
MIME Type of the representation (open group which several predefined tags).

| **name**                             | **description**                              |
|--------------------------------------|----------------------------------------------|
| application/adrg                     | ADRG (Digitilized Raster Graphics)           |
| application/agr                      | AGR (ESRI ArcGIS Ascii Grid)                 |
| application/aib                      | AIB (ARC/INFO Coverages)                     |
| application/dem                      | DEM (Digital Elevation Model)                |
| application/dlg                      | DLF (Digital Line Graph)                     |
| application/drg                      | DRG (Digital raster graphic)                 |
| application/gml+xml                  | GML (Geography Markup Language)              |
| application/grb                      | GRIB (GRIdded Binary)                        |
| application/gzip                     | TAR.GZ (Compressed tar file)                 |
| application/json                     | JSON (Java Script Object Notation)           |
| application/ntf                      | NTF (National Imagery Transmission Format)   |
| application/octet-stream             | unknown or multiple formats                  |
| application/pdf                      | PDF (Portable Document Format)               |
| application/sdf                      | SDF (Spatial Data File)                      |
| application/shp                      | SHP (ESRI Shapefile)                         |
| application/vnd.geo+json             | GEOJSON (Geo JavaScript Object Notation)     |
| application/vnd.google-earth.kml+xml | KML (Keyhole Markup Language)                |
| application/vnd.ms-access            | MDB (MS Access File)                         |
| application/vnd.ms-excel             | XLS (MS Excel File)                          |
| application/wkb                      | WKB (Well-known binary)                      |
| application/wkt                      | WKT (Well-known text)                        |
| application/x-hdf5                   | HDF5 (hierachical data format)               |
| application/xhtml+xml                | XHTML (Extensible HyperText Markup Language) |
| application/xml                      | XML (eXtensible Markup Language)             |
| application/x-netcdf                 | NETCDF (Network Common Data Form)            |
| application/x-rar-compressed         | RAR (Compredded Roshal ARchive)              |
| application/x-tar                    | TAR (Composite tar file)                     |
| application/zip                      | ZIP (zip archive file format)                |
| image/ecw                            | ECW (Enhanced Compressed Wavelet)            |
| image/geotiff                        | GEOTIFF (Tagged Image File Format)           |
| image/gif                            | GIF (Graphigs Interchange Format)            |
| image/jp2                            | JP2 (JPEG2000)                               |
| image/jpeg                           | JPEG (Joint Photographic Experts Group)      |
| image/png                            | PNG (Portable Network Graphics)              |
| image/tiff                           | TIFF (Tagged Image File Format)              |
| image/vnd.dwg                        | DWG (AutoCAD DWG)                            |
| image/vnd.dxf                        | DXF (AutoCAD DXF)                            |
| image/x-mrsid                        | MRSID (Multi-Resolution raster format)       |
| text/csv                             | CSV (Comma Separated Values)                 |
| text/html                            | HTML (Hypertext Markup Language)             |
| text/plain                           | TXT (raw, ascii text)                        |
| text/rtf                             | RTF (Rich Text Format)                       |
| text/tab-separated-values            | TAB (Tab Separated Values)                   |

#### type
SIP internal type of the representation of the resource (fixed group).

| **name**        | **description**                                                                    |
|-----------------|------------------------------------------------------------------------------------|
| aggregated data | The representation holds aggregated data of the resource, e.g. average mean values |
| original data   | The representation holds the original data of the resource                         |
| preview data    | The representation holds preview data of the resource, e.g. an image  or a specific WMS layer             |

####function
Function that can be performed following the contentLocation link to the resource representation (fixed group, ISO standard codelist).

| **name**            | **description**                                                                                                                        |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| application        | link points to an application (e.g. downloadable exe or Java Webstart rich internet application) which can be used to get the resource |
| download           | The link will get the dataset. The function of the link is to download a file.                                                         |
| information        | link provides information about resource                                                                                               |
| link to order data | The link value is the URL of a web application requiring user interaction to order/request access to the dataset.                      |                          |
| service            | link is service endpoint                                                                                                               |                                                                                            |