# Example

### JSON schema example for documents

```
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "$id": "//schema/document/payload.json",
    "type": "object",
    "title": "JSON schema for JSONField:data",
    "description": "Basic schema for a data field",
    "required": [
        "type",
        "end_date",
        "start_date",
        "year",
        "download",
        "title",
        "description"
    ],
    "properties": {
        "archive_id": {
            "$id": "#/properties/archive_id",
            "type": "string",
            "title": "The Archive_id Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "maxLength": 127,
            "examples": [
                ""
            ]
        },
        "copyright": {
            "$id": "#/properties/copyright",
            "type": "string",
            "title": "The Copyright Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "examples": [
                ""
            ]
        },
        "provenance": {
            "$id": "#/properties/provenance",
            "type": "string",
            "title": "The Provenance Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "maxLength": 127,
            "examples": [
                "Archiv(es) POST Luxembourg"
            ]
        },
        "type": {
            "$id": "#/properties/type",
            "type": "string",
            "title": "The Type Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "enum": [
              "Photo",
              "Image",
              "Cartoon",
              "Other"
            ],
            "examples": [
                "other"
            ]
        },
        "reference": {
            "$id": "#/properties/reference",
            "type": "string",
            "title": "The Reference Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "maxLength": 127,
            "examples": [
                ""
            ]
        },
        "end_date": {
            "$id": "#/properties/end_date",
            "type": "string",
            "title": "The End_date Schema",
            "description": "The format is YYYY-MM-DD",
            "default": "",
            "format": "date",
            "pattern": "^(19|20)\\d\\d-(0[1-9]|1[012])-(0[1-9]|[12][0-9]|3[01])$",
            "minLength": 1,
            "maxLength": 10,
            "examples": [
                "2001-07-03"
            ]
        },
        "start_date": {
            "$id": "#/properties/start_date",
            "type": "string",
            "title": "The Start_date Schema",
            "description": "The format is YYYY-MM-DD",
            "default": "",
            "format": "date",
            "pattern": "^(19|20)\\d\\d-(0[1-9]|1[012])-(0[1-9]|[12][0-9]|3[01])$",
            "minLength": 1,
            "maxLength": 10,
            "examples": [
                "2001-07-03"
            ]
        },
        "year": {
            "$id": "#/properties/year",
            "type": "integer",
            "title": "The Year Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": 0,
            "minLength": 1,
            "maxLength": 20,
            "examples": [
                2001
            ]
        },
        "download": {
            "$id": "#/properties/download",
            "type": "boolean",
            "title": "The Download Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": false,
            "examples": [
                false
            ]
        },
        "creator": {
            "$id": "#/properties/creator",
            "type": "string",
            "title": "The Creator Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": "",
            "examples": [
                "Gaston Bohnenberger et Guy Modert"
            ]
        },
        "title": {
            "$id": "#/properties/title",
            "type": "object",
            "title": "The Title Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": {},
            "examples": [
                {
                    "de_DE": "Finaler Bericht von Gaston Bohnenberger und Guy Modert zur Restrukturierung von EUTELSAT.",
                    "fr_FR": "EUTELSAT - Rapport final de Guy Modert et Gaston Bohnenberger sur la restructuration"
                }
            ],
            "required": [
                "de_DE",
                "fr_FR"
            ],
            "properties": {
                "de_DE": {
                    "$id": "#/properties/title/properties/de_DE",
                    "type": "string",
                    "title": "The De_de Schema",
                    "description": "An explanation about the purpose of this instance.",
                    "minLength": 1,
                    "maxLength": 256,
                    "default": "",
                    "examples": [
                        "Finaler Bericht von Gaston Bohnenberger und Guy Modert zur Restrukturierung von EUTELSAT."
                    ]
                },
                "fr_FR": {
                    "$id": "#/properties/title/properties/fr_FR",
                    "type": "string",
                    "title": "The Fr_fr Schema",
                    "description": "An explanation about the purpose of this instance.",
                    "minLength": 1,
                    "maxLength": 256,
                    "default": "",
                    "examples": [
                        "EUTELSAT - Rapport final de Guy Modert et Gaston Bohnenberger sur la restructuration"
                    ]
                }
            }
        },
        "description": {
            "$id": "#/properties/description",
            "type": "object",
            "title": "The Description Schema",
            "description": "An explanation about the purpose of this instance.",
            "default": {},
            "examples": [
                {
                    "de_DE": "blablalb",
                    "fr_FR": "blibli"
                }
            ],
            "required": [
                "de_DE",
                "fr_FR"
            ],
            "properties": {
                "de_DE": {
                    "$id": "#/properties/description/properties/de_DE",
                    "type": "string",
                    "title": "The De_de Schema",
                    "description": "An explanation about the purpose of this instance.",
                    "minLength": 1,
                    "default": "",
                    "examples": [
                        "blablalb"
                    ]
                },
                "fr_FR": {
                    "$id": "#/properties/description/properties/fr_FR",
                    "type": "string",
                    "title": "The Fr_fr Schema",
                    "description": "An explanation about the purpose of this instance.",
                    "minLength": 1,
                    "default": "",
                    "examples": [
                        "blibli"
                    ]
                }
            }
        }
    }
}
```

# Validation

There is a validation at 2 levels:

* On the server: the JSON schema is loaded by python into Miller. There is a validation process which checks that the content of the data JSON field matches the JSON schema when the document form is submitted. If there is an error, the document is not saved and the browser go back to the edition of the form.
* On the client:
  * The JSON schema is loaded into the client by javascript. If there is a validation error from the server, each properties making up the JSON content is checked to display the error message directly on the form above the matching field.
  * There is also a validation on the onChange event of each field. This is only valid for custom fields added by javascript and can be disabled by setup the validateOnChange configuration property on false in the initialization of the module.

### Required fields
Properties: _required _and _minLength_

With the required properties, the JSON validation process on the server checks that the property exists in the JSON content but doesn't check if the property contains an empty string. To fix that, the required property must be combined with the _minLength _property defined on 1.

### Pattern
Property: _pattern _which contains a regular expression

The validation process checks that the content matches the pattern 

If the pattern doesn't allow an empty string, the field is automatically required

The pattern validation can be used for date field. By example, for a date in the format yyyy-mm-dd from 1900 to 2099, the pattern is `^(19|20)\\d\\d-(0[1-9]|1[012])-(0[1-9]|[12][0-9]|3[01])$`

### Option list
Property: _enum _contains an array of values

The validation process checks that the content matches on the the values defined in the enum property.

If the enum property doesn't contain an empty string, the field is automatically required

### Maximum length
Property: _maxLength_

The JSON validation process on the server checks that the size of the content does not exceed the maxLength property

On the client, the size is limited in the input tag by the maxlength attribute.

# Type of fields
### String
In the form, the field is represented by

* an input tag if the maxLength property is defined
* a textarea tag if the maxLength property is not defined
* a select tag if the enum property is defined

### Integer
In the form, the field is represented by an input field

The validation process checks that the value matches an integer

### Boolean
In the form, the field is represented by a select tag with false and true as options

The validation process checks that the value matches false or true

The field is required

### Object
Allow to group child fields. It's used for multilingual fields

