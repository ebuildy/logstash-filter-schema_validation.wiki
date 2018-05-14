## Installation

    logstash-plugin install logstash-filter-schema_validation

## Pipeline configuration

```
    schema_validation
    {
      schema => "/usr/share/logstash/schemas/%{[product][name]}_%{[product][module]}_%{name}.json"
      report_field => "_validation_errors"
      strict => true
    }
```

## Schema example

```
{
  "$schema": "http://json-schema.org/draft-04/schema#",

  "definitions": {
    "product": {
      "type": "object",
      "properties": {
        "module": { "type": "string" },
        "version":           { "type": "string" },
        "name":          { "type": "string" }
      },
      "required": ["module", "version", "name"]
    },
    "data_search": {
      "type": "object",
      "properties": {
        "query": { "type": "string" },
        "domain": { "type": "string" },
        "tab": { "type": "string" }
      },
      "required": ["query", "domain", "tab"]
    }
  },

  "type" : "object",
  "properties" : {
    "name" : { "type" : "string" },
    "date" : { "type" : "integer" },
    "product" : { "$ref" : "#/definitions/product" },
    "data" : { "$ref" : "#/definitions/data_search" }
  }

}
```

