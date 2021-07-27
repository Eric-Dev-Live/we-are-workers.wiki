{
    "$schema": "http://json-schema.org/draft-06/schema#",
    "$ref": "#/definitions/Contact",
    "definitions": {
        "Contact": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "recordID": {
                    "type": "string"
                },
                "backTitle": {
                    "type": "string"
                },
                "company": {
                    "type": "string"
                },
                "emailAddresses": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/EmailAddress"
                    }
                },
                "familyName": {
                    "type": "string"
                },
                "givenName": {
                    "type": "string"
                },
                "middleName": {
                    "type": "string"
                },
                "jobTitle": {
                    "type": "string"
                },
                "phoneNumbers": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/PhoneNumber"
                    }
                },
                "hasThumbnail": {
                    "type": "boolean"
                },
                "thumbnailPath": {
                    "type": "string"
                },
                "postalAddresses": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/PostalAddress"
                    }
                },
                "prefix": {
                    "type": "string"
                },
                "suffix": {
                    "type": "string"
                },
                "department": {
                    "type": "string"
                },
                "birthday": {
                    "$ref": "#/definitions/Birthday"
                },
                "imAddresses": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/IMAddress"
                    }
                }
            },
            "required": [
                "backTitle",
                "birthday",
                "company",
                "department",
                "emailAddresses",
                "familyName",
                "givenName",
                "hasThumbnail",
                "imAddresses",
                "jobTitle",
                "middleName",
                "phoneNumbers",
                "postalAddresses",
                "prefix",
                "recordID",
                "suffix",
                "thumbnailPath"
            ],
            "title": "Contact"
        },
        "Birthday": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "year": {
                    "type": "integer"
                },
                "month": {
                    "type": "integer"
                },
                "day": {
                    "type": "integer"
                }
            },
            "required": [
                "day",
                "month",
                "year"
            ],
            "title": "Birthday"
        },
        "EmailAddress": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "label": {
                    "type": "string"
                },
                "email": {
                    "type": "string"
                }
            },
            "required": [
                "email",
                "label"
            ],
            "title": "EmailAddress"
        },
        "IMAddress": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "username": {
                    "type": "string"
                },
                "service": {
                    "type": "string"
                }
            },
            "required": [
                "service",
                "username"
            ],
            "title": "IMAddress"
        },
        "PhoneNumber": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "label": {
                    "type": "string"
                },
                "number": {
                    "type": "string"
                }
            },
            "required": [
                "label",
                "number"
            ],
            "title": "PhoneNumber"
        },
        "PostalAddress": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "label": {
                    "type": "string"
                },
                "formattedAddress": {
                    "type": "string"
                },
                "street": {
                    "type": "string"
                },
                "pobox": {
                    "type": "string"
                },
                "neighborhood": {
                    "type": "string"
                },
                "city": {
                    "type": "string"
                },
                "region": {
                    "type": "string"
                },
                "state": {
                    "type": "string"
                },
                "postCode": {
                    "type": "string",
                    "format": "integer"
                },
                "country": {
                    "type": "string"
                }
            },
            "required": [
                "city",
                "country",
                "formattedAddress",
                "label",
                "neighborhood",
                "pobox",
                "postCode",
                "region",
                "state",
                "street"
            ],
            "title": "PostalAddress"
        }
    }
}
