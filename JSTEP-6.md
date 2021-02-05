# Big Renaming of Core Entities for Jackson 3

## Author

Tatu Saloranta (@cowtowncoder)

## Version history

* 2021-02-05: create first version based on existing changes

## Overview

Due to historical reasons, naming of entities, methods and fields in Jackson is in places inconsistent and/or misleading. For example: since the original Jackson 1.0 only worked on JSON, term "Json" is included in many entity names, and even if Databind package is completely format-agnostic, naming there would suggest that things are very Json-centric.

Similarly there are things that are referred using different terms in places. For example:

* Name used for key/value pairs of content Object Values (like JSON Objects in JSON input) are variously known as "properties" (mostly in databind) and "fields" (often in streaming core package).
* Term "Object" may refer to content Object Values (JSON Objects) and its in-memory representations (`ObjectNode` of Tree Model); but also to Java Objects. But Java Objects also also known as "POJOs" and "Beans" in other cases (in databind, mostly).
* For databind, there is `DeserializationContext` for deserialization (reading Java Values out of token streams): but serialization side has `SerializerProvider` for similar context object

## General Goals

### Remove use of "Json" in non-format-specific places

Due to historical reasons, many entities have "Json" as a prefix or included in names. It would be good to remove 
these in cases where handling is format-agnostic, and leave it for truly JSON-specific handlers.

NOTE: for practical reasons, we will NOT change names of `jackson-annotations`; there `@JsonXxx` usage will continue.

### Reduce use of "get"/"set" for metadata/handler-property access

* Retain "get"/"set" when needed by serialization (by Jackson itself)
    * For example, location object (currently `JsonLocation`)

### Unify, Clarify Terminology

* Object Values in token streams have "properties", not "fields" (not "entries" or "elements" or "values")
* Array Values in token streams have "elements"
* POJOs (Java Value types), Beans, have "properties" as well
* Core (streaming) concepts:
    * "Token Streams" are used for reading and writing sequences of tokens (`JsonToken`)
* Databinding concepts:
    * Value and Type Serializers/Deserializers are handlers read from/write to Token Streams to convert Java Values to/from content like JSON
* "Object" has been overloaded: with 3.x refers to values in Token Streams (like "JSON Object Values") and their representations in Tree Model -- but NOT to any Java values (like `java.lang.Object`)
    * Java Values are referred to as POJOs at core (streaming level), and as "Beans" at Databind level

## Github Issues filed by component

NOTE: includes both completed and in-progress ones.

Also note that some changes to naming have been introduced earlier (methods added in 2.10, 2.11, 2.12; older version removed from 3.0 branch as part of general "remove deprecated methods" work).

### Streaming

* [#411](../../jackson-core/issues/411): `JsonStreamContext` -> `TokenStreamContext`
* [#640](../../jackson-core/issues/640): Add `JacksonException` as replacement for `JsonProcessingException`
* [#663](../../jackson-core/issues/663): Rename `JsonEOFException` as `UnexpectedEndOfInputException`
* [#670](../../jackson-core/issues/670): Replace references to "field" with "property" in `JsonGenerator`, `JsonParser`, method names; `JsonToken` values (`JsonToken.FIELD_NAME` -> `JsonToken.PROPERTY_NAME`)
* [#671](../../jackson-core/issues/671): Replace `getCurrentLocation()`/`getTokenLocation()` with
  `currentLocation()`/`currentTokenLocation()` in `JsonParser
* [#673](../../jackson-core/issues/673): Replace `JsonGenerator.writeObject()` (and related) with `writePOJO()`
* [#674](../../jackson-core/issues/674): Replace `getCurrentValue()`/`setCurrentValue()` with
`currentValue()`/`assignCurrentValue()` in `JsonParser`/`JsonGenerator

### Databind

-----

## Changed/planned-to-change entity names (and related) by component

Here is a list of completed, planned, and decided-against renamings.

### Streaming

Entities (in `com.fasterxml.jackson.core` unless otherwise stated):

* `JsonFactory` -> `TokenStreamFactory` (base class; there is actual `JsonFactory` but now in `com.fasterxml.jackson.core.json`)
* `JsonStreamContext` -> `TokenStreamContext`

Exceptions

* `JsonProcessingException` -> `JacksonException` (ultimate base exception)
    * `JsonParseException` -> `StreamReadException`
        * `JsonEOFException` -> `UnexpectedEndOfInputException`
    * `JsonGenerationException` -> `StreamWriteException`

Entities considered for renaming:

* `JsonEncoding`: May want to change, but there are questions about whether it'd be necessary to extend choice of encodings
* `JsonLocation`: likely to get rename as `TokenStreamLocation`
* `JsonParser`: possibly want to rename as `TokenStreamReader` OR `Token[Stream]Parser`
    * Related: `JsonParserDelegate`, `FilteringParserDelegate`, `JsonParserSequence` -- get renamed if main class does
    * Also likely to rename: `ParserBase`, `ParserMinimalBase`
* `JsonGenerator`: possibly want to rename as `TokenStreamWriter` OR `Token[Stream]Generator`
    * Related: `JsonGeneratorDelegate`, `FilteringGeneratorDelegate` to be renamed if main class is
    * Also likely to rename: `GeneratorBase`

No plans to rename:

* `JsonPointer`: named after [JSON Pointer](https://tools.ietf.org/html/rfc6901) expressions, not content
* `JsonToken`/`JsonTokenId`: while it might make sense otherwise probably too intrusive at this point?
* `JsonpCharacterEscapes`: related to JSONP escaping, format-specific
* `JsonStringEncoder`: specific to escaping of characters for JSON String values

### Databind




