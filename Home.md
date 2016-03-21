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
