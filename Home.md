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
