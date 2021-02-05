# Big Renaming of Core Entities for Jackson 3

## Author

Tatu Saloranta (@cowtowncoder)

## Version history

* 2021-02-05: create first version based on existing changes

## Overview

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

## Changed entity names (and related) by component

### Streaming

### Databind



