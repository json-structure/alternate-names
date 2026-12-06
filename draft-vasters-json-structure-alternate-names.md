---

title: "JSON Structure: Alternate Names and Descriptions"
category: std

docname: draft-vasters-json-structure-alternate-names-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date: 2026-12-06
consensus: true
v: 3
area: Web and Internet Transport
workgroup: Building Blocks for HTTP APIs
keyword: Internet-Draft
venue:
  group: TBD
  type: Working Group
  mail: TBD
  arch: TBD
  github: "json-structure/alternate-names"
  latest: "https://json-structure.github.io/alternate-names/draft-vasters-json-structure-alternate-names.html"

author:
 -
    fullname: Clemens Vasters
    organization: Microsoft Corporation
    email: clemensv@microsoft.com

normative:
  RFC2119:
  RFC5646:
  RFC8174:
  JSTRUCT-CORE:
    title: "JSON Structure Core"
    author:
      - fullname: Clemens Vasters
    target: https://json-structure.github.io/core/draft-vasters-json-structure-core.html

informative:


--- abstract

This document is an extension to JSON Structure Core. It defines three
annotation keywords, `altnames`, `altenums`, and `descriptions`, which allow
schema authors to provide alternative identifiers, display names, and
multi-variant descriptions for types, properties, and enumeration values.


--- middle

# Introduction {#introduction}

This document is an extension to JSON Structure Core {{JSTRUCT-CORE}}. It
defines three annotation keywords, `altnames`, `altenums`, and `descriptions`,
which allow schema authors to provide alternative identifiers, display names,
and multi-variant descriptions for types, properties, and enumeration values.

These annotations facilitate mapping between internal schema identifiers and
external data representations (e.g., JSON keys that do not conform to identifier
rules) and support internationalization by enabling localized labels.

# Conventions {#conventions}

{::boilerplate bcp14}

# Keywords {#keywords}

This section defines the alternate names and symbols annotations.

## The `altnames` Keyword {#the-altnames-keyword}

The `altnames` keyword provides alternative names for a named type or property.
Alternate names are not subject to the identifier syntax restrictions imposed on
`name` and MAY be used to map internal schema names to external representations.

The value of `altnames` MUST be a map where each key is a purpose indicator and
each value is a string representing an alternate name.

- The key `"json"` is RESERVED. When used, it specifies the property key to use
  for a property when encoded in JSON. This allows for JSON keys that do not
  conform to identifier rules.
- Keys starting with the prefix `"lang:"` (e.g., `"lang:en"`, `"lang:fr"`) are
  RESERVED for localized display names. The suffix after the colon specifies the
  language code. The language code MUST conform to {{RFC5646}}.
- Other keys are allowed for custom usage, provided they do not conflict with
  the reserved keys or prefixes.

The `altnames` keyword MAY be included in any schema element that has an
explicit name (i.e., named types or properties). When present, the alternate
names provide additional mappings that schema processors MAY use for encoding,
decoding, or user interface display.

Example:

~~~json
{
  "Person": {
    "type": "object",
    "altnames": {
      "json": "person_data",
      "lang:en": "Person",
      "lang:de": "Person"
    },
    "properties": {
      "firstName": {
        "type": "string",
        "altnames": {
          "json": "first_name",
          "lang:en": "First Name",
          "lang:de": "Vorname"
        }
      },
      "lastName": {
        "type": "string",
        "altnames": {
          "json": "last_name",
          "lang:en": "Last Name",
          "lang:de": "Nachname"
        }
      }
    },
    "required": ["firstName", "lastName"]
  }
}
~~~

## The `altenums` Keyword {#the-altenums-keyword}

The `altenums` keyword provides alternative representations (symbols) for
enumeration values defined by a type using the `enum` keyword. Alternate symbols
allow schema authors to map internal enum values to external codes or localized
display symbols.

The value of `altenums` MUST be a JSON object (map) where each key is a purpose
indicator and each corresponding value is an object mapping each enumeration
value (as defined in the `enum` array) to its alternate symbol.

- The key `"json"` is RESERVED and MUST be used to specify alternate symbols for
  JSON encoding.
- Keys beginning with `"lang:"` (e.g., `"lang:en"`, `"lang:es"`) are RESERVED
  for providing localized alternate symbols.
- Additional keys are permitted for custom usage, subject to no conflicts with
  reserved keys or prefixes.

The purpose `description` is RESERVED for default per-value descriptions.
The prefix `description:lang:` is RESERVED for localized descriptions; its
suffix MUST be a language tag conforming to {{RFC5646}}. These mappings use the
same typed keys and partial-coverage rules as alternate symbols, but their
values are descriptive text and MUST NOT be used for encoding or decoding.

For example, `"description": { "RED": "The red component is selected." }`
describes one value without changing its symbol or constraining instances.

The `altenums` keyword MUST be used only with schemas that include an `enum`
keyword. When present, it provides alternative representations for each
enumeration value that schema processors MAY use for encoding or display
purposes.

Mapping keys identify values under the declared primitive type. String values
use their unquoted text; string-encoded numeric values use that type's lexical
form. Boolean and null values use `true`, `false`, and `null`. For JSON-number
types, a key is JSON numeric text interpreted under that type, without
lossy conversion through a host floating-point type.

Each key MUST identify exactly one value in `enum`. Two keys MUST NOT identify
the same typed value, even when their spellings differ. A mapping MAY be
partial; an unmapped value retains its normal encoding or display. A `json`
mapping MUST be unambiguously decodable, including unmapped values, and
processors MUST reject colliding alternate symbols.

~~~json
{
  "Color": {
    "type": "string",
    "enum": ["RED", "GREEN", "BLUE"],
    "altenums": {
      "json": {
        "RED": "#FF0000",
        "GREEN": "#00FF00",
        "BLUE": "#0000FF"
      },
      "lang:en": {
        "RED": "Red",
        "GREEN": "Green",
        "BLUE": "Blue"
      },
      "lang:de": {
        "RED": "Rot",
        "GREEN": "Grün",
        "BLUE": "Blau"
      }
    }
  }
}
~~~

## Names for Documented Options {#option-names}

An entry in the Core `options` annotation MAY have `altnames`. Its `key`
remains the typed value identified by Core; `altnames` uses the purpose map
defined in {{the-altnames-keyword}}. Display names and localized descriptions
do not restrict the open value domain or replace `enum` or `const`.

A `json` option name is a wire alias, not a display hint. It MAY be used only
when it can be distinguished from every other alias and every ordinary encoding
in the type's domain. If an alias also ordinarily encodes another value, the
mapping is invalid; a processor MUST NOT guess which value was intended.

~~~json
{
  "type": "int32",
  "options": [
    { "key": 0, "description": "Automatic", "altnames": { "lang:en": "Auto" } }
  ]
}
~~~

## The `descriptions` Keyword {#the-descriptions-keyword}

The `descriptions` keyword provides multi-variant descriptions as an alternative
to the `description` keyword. It allows schema authors to provide localized or
context-specific descriptions for types, properties, or enumeration values.

The value of `descriptions` MUST be a map where each key is a purpose indicator
and each value is a string representing a description.

- Keys beginning with `"lang:"` (e.g., `"lang:en"`, `"lang:fr"`) are RESERVED
  for localized descriptions. The suffix after the colon specifies the language
  code. The language code MUST conform to {{RFC5646}}.
- Other keys are allowed for custom usage, provided they do not conflict with
  the reserved keys or prefixes.

The `descriptions` keyword MAY be included in any schema element that can have a
description. When present, the descriptions provide additional mappings that
schema processors MAY use for user interface display.

Example:

~~~json
{
  "Person": {
    "type": "object",
    "descriptions": {
      "lang:en": "A person object with first and last name",
      "lang:de": "Ein Person-Objekt mit Vor- und Nachnamen",
      "lang:fr": "Un objet personne avec prénom et nom de famille",
      "lang:cn": "一个带有名字和姓氏的人对象",
      "lang:jp": "名前と姓を持つ人物オブジェクト"
    },
    "properties": {
      "firstName": {
        "type": "string",
        "descriptions": {
          "lang:en": "The first name of the person",
          "lang:de": "Der Vorname der Person",
          "lang:fr": "Le prénom de la personne",
          "lang:cn": "人的名字",
          "lang:jp": "人の名前"
        }
      },
      "lastName": {
        "type": "string",
        "descriptions": {
          "lang:en": "The last name of the person",
          "lang:de": "Der Nachname der Person",
          "lang:fr": "Le nom de famille de la personne",
          "lang:cn": "人的姓氏",
          "lang:jp": "人の姓"
        }
      }
    },
    "required": ["firstName", "lastName"]
  }
}
~~~

# Enabling the Annotations {#enabling-the-annotations}

Alternate names and symbols annotations can be enabled in a schema or
meta-schema by adding the `JSONStructureAlternateNames` key to the `$uses` clause
when referencing the extended meta-schema:

~~~ json
{
  "$schema": "https://json-structure.org/meta/extended/v0/#",
  "$id": "myschema",
  "$uses": [
    "JSONStructureAlternateNames"
  ],
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "altnames": {
        "lang:fr": "Nom"
      }
    }
  }
}
~~~

The annotation are enabled by default in the validation meta-schema:

~~~ json
{
  "$schema": "https://json-structure.org/meta/validation/v0/#",
  "$id": "myschema",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "altnames": {
        "lang:fr": "Nom"
      }
    }
  }
}
~~~


# Security and Interoperability Considerations {#security-and-interoperability-considerations}

Alternate names and symbols annotations do not affect the validation of instance
data. They are purely metadata and MUST be ignored by validators that do not
support this extension. However, applications that rely on alternate names for
mapping or localization MUST implement appropriate safeguards to ensure that the
alternate identifiers are used consistently.

# IANA Considerations {#iana-considerations}

This document has no IANA actions.

--- back

# Changes from draft-vasters-json-structure-alternate-names-01
{:numbered="false"}

- Updated all RFC 4646 references to RFC 5646 (BCP 47) in the references
  block, `altnames` section, and `descriptions` section.

# Changes from draft-vasters-json-structure-alternate-names-00
{:numbered="false"}

- Fixed section heading levels throughout the document.

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
