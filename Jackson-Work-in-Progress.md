# Jackson & Friends W-I-P

This page is a "living document" of on-going work, mostly by `@cowtowncoder` (Tatu), although other committers are welcome to update it as well.

Contents are divided in multiple sections, first in a few kinds of actionable (*) things:

* Things to evaluate -- haven't yet had a chance to fully grok
* Next up -- items to start work on (or being worked on)
* Urgent to fix -- security problems, correctness (corruption), reliability (threading/concurrency)
* Simple to fix -- low(er) hanging fruits that are likely relatively easily fixable (and important enough to include here)
* Important to fix -- things that important strategically, or highly "voted", but that are more involved to fix/implement.

and then one other theoretically-actionable category:

* Things to contemplate (not easy to fix and not even sure if behavior should change and/or if attempting to fix is worth the hassle or even possible), divided into
    1. May revisit
    2. Unlikely to revisit

as finally the "Recently Completed" addendum. Plus, I try to give "safe harbor" style guesstimate on timing of next minor (and in case of 3.0, major) releases.

Note that this page does NOT contain "Big Ideas" for Jackson 3.0: these are covered on separate [JSTEP](JSTEP) page.

(*) actionable meaning, in general, that progress is only/mostly limited by time available and not by inherent difficulty, or lack of design or ideas of how to tackle the need.

## Last updates

* 17-Sep-2019, tatu: `2.10.0.pr3` released: the last pre-release version. 2.10.0 release planned for Sep 25th now
* 31-Aug-2019, tatu: `2.10.0.pr2` released
* 19-Jul-2019, tatu: `2.10.0.pr1` released, work towards 2.10.0 continues
* 30-May-2019, tatu: Reorder "important" before "simple" (because, yeah...)
* 16-May-2019, tatu: Move now obsolete "recently completed" after 2.9.9 release, to make room
* 29-Oct-2018, tatu: Create the initial version

## When will 2.11 and 3.0 be out?

While patch releases occur somewhat frequently -- after initial minor version, usually once per month for 2 or 3, then 2-3 months after that -- minor versions have gone from "every 3 months" (with 1.x) to "every 6 months" (later 2.x) to "I don't quite know". And with 2.x -> 3.0 work being ambitious, that is even less predictable.

But, currently I think that:

* 2.10.0 was released on September 26, 2019
* Depending on scope of 2.11, first pre-release candidate could be out by end of 2019, with release in early 2020.
* 3.0 is UNLIKELY to be released BEFORE end of 2019, but work on it will continue after 2.10 release.

## Urgent things

    None

## To evaluate

### 3.0?

* (afterburner) https://github.com/FasterXML/jackson-modules-base/issues/82 -- Java 12 problem (also, Java 8 date/time)
* (streaming) https://github.com/FasterXML/jackson-core/issues/565 -- add missing `writeNumberField()` overloads

### 2.10

* (databind) https://github.com/FasterXML/jackson-databind/issues/2353 -- multiple `@JsonCreator`s
* Dataformats
    * (PR) (avro): https://github.com/FasterXML/jackson-dataformats-binary/pull/133 -- Logical types
* (databind) https://github.com/FasterXML/jackson-databind/issues/2457 -- Enum subtypes as Map keys
* (databind) https://github.com/FasterXML/jackson-databind/issues/2465 -- `@JacksonInject`, `@JsonCreator`
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/145 -- `ON` as `true`, `Enum` values
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/146 -- Long number deserialization
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/219 -- String-argument constructor 
* (databind) https://github.com/FasterXML/jackson-databind/issues/2473 -- error location reporting, custom String deserializer in `List`
* (databind) https://github.com/FasterXML/jackson-databind/issues/2475 -- `setCurrentValue()`, `StringCollectionSerializer`

### Other/Misc

* (UUID) https://github.com/cowtowncoder/java-uuid-generator/pull/33 -- switch to `slf4j` API
* (Woodstox) https://github.com/FasterXML/woodstox/issues/84 -- test fail on Windows

## Next up: working

## Next up: for 2.10 patches

* (databind) https://github.com/FasterXML/jackson-databind/issues/2464 -- JDK 12, `setCause()`
* (CSV) https://github.com/FasterXML/jackson-dataformats-text/issues/10 -- missing `null` values
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/356 -- Root name for Collection types 
    * https://github.com/FasterXML/jackson-dataformat-xml/pull/357 (PR)
* (streaming) https://github.com/FasterXML/jackson-core/issues/455 -- wrong location for EOF -- waiting for CLA
    * https://github.com/FasterXML/jackson-core/pull/557 (PR)
* Lenient deserialization
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1852: Case-insensitive Booleans
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2113: Leniency vs scalars (Boolean)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/360 -- write `xsi:nil` (`ToXmlGenerator.Feature.WRITE_NULLS_AS_XSI_NIL` added, implementation not yet)
* (joda) https://github.com/FasterXML/jackson-datatype-joda/issues/108 -- shape overridden (need test case)

## Next up: not necessarily 2.10 (but would be nice)

* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2438 -- Duplicate property value Creator vs field/setter
    * https://github.com/FasterXML/jackson-core/issues/500: allow "optional padding" for base64 (not just required/not-allowed choices)
    * https://github.com/FasterXML/jackson-databind/issues/1983: `MapperFeature.ACCEPT_CASE_INSENSITIVE_PROPERTIES`, type id case
    * https://github.com/FasterXML/jackson-databind/issues/1114: `@JsonFormat`, number formatting -- can use `JsonGenerator.canWriteFormattedNumbers()` (added in 2.8)
    * https://github.com/FasterXML/jackson-databind/issues/2306 -- `@JsonValue` for key serializers?
* Jackson-jr
    * https://github.com/FasterXML/jackson-jr/issues/32: Support subset of Jackson annotations (`@JsonProperty` et al)
* Formats
    * (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/165 -- missing default value for `Map`
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/358 -- XSI namespace in general

## Important Things

### 3.0

* (streaming) https://github.com/FasterXML/jackson-core/issues/559: Replace `JsonReadContext` with `SimpleTokenReadContext` for non-JSON backends.
* Finish partial rewrite of `JsonFormat.Shape` handling to support ALL changes (POJO to/from non-POJO), for types AND properties
* https://github.com/FasterXML/jackson-databind/issues/2246: "Iterable" `JavaType` for `Stream`, `Iterator` etc
* https://github.com/FasterXML/jackson-core/issues/485: Add `vanilla` version for generators, to optimize handling
    * f.ex. one with no `PrettyPrinter`, using standard quoting
* https://github.com/FasterXML/jackson-databind/issues/2418: Offer `BeanDescription` via `Supplier` (or something)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/359 -- Test fail wrt String `null` vs ""
* (databind) Introspection callbacks ("json schema"): simplify String-type callbacks etc

### 2.10

Other

* https://github.com/FasterXML/jackson-dataformats-text/issues/115: (CSV) `JsonProperty.index` is not honored by `CsvSchema` builder
* (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/164 -- reader/writer schema, union

## Simple Things

### 3.0

* Annotations
    * https://github.com/FasterXML/jackson-annotations/pull/149: Use `@Repeated` on annotations like `JsonSubtypes.Type`
* Streaming
    * Remove mutability of `JsonGenerator`: NOTE, `CharacterEscapes` hard (due to JSONP), max-non-escaped easy too? Features?
    * Remove `JsonParser.setSchema()`
    * https://github.com/FasterXML/jackson-core/issues/507: Escape forward slash in Strings by default (but also allow change)
* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2405: SQL date, default timezone
    * https://github.com/FasterXML/jackson-databind/issues/1687: JsonView with JsonNode (convenience method)

### 2.10

* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2253: support multiple properties with `@JsonRootName`, unwap;
* Dataformats, binary
    * https://github.com/FasterXML/jackson-dataformats-binary/issues/73: (`protobuf`) References to nested types
* Collections
    * https://github.com/FasterXML/jackson-datatypes-collections/issues/38: Support fastutil
        * https://github.com/FasterXML/jackson-datatypes-collections/pull/51 (PR)

## Deferred

These entries have been evaluated but not solved (either worked without full solution, or deemed unlikely to be solved and no attempt made)

### Deferred - waiting for test-case/CLA/more information

* (Smile) https://github.com/FasterXML/jackson-dataformats-binary/issues/158 -- `BigDecimal`, `NaN` (need test case)
* (CBOR) https://github.com/FasterXML/jackson-dataformats-binary/issues/166 -- feature to force use of length-prefix for all String values (waiting for possible PR)

### Deferred - hope to revisit (when time permits)

* Databind
    * https://github.com/FasterXML/jackson-databind/issues/1986: `Throwable`, self-reference (NOTE: probably not really simple to solve, but need to evaluate)
    * https://github.com/FasterXML/jackson-databind/issues/2382: Support `AutoClosable` (NOTE: not as trivial to implement as I thought)
    * https://github.com/FasterXML/jackson-databind/issues/2087: Performance improvement for `BigDecimal` (see the end of comment section)
    * https://github.com/FasterXML/jackson-databind/issues/1196: Collect multiple errors
* (Java 8 / datatypes) https://github.com/FasterXML/jackson-modules-java8/issues/86 -- `Optional`, polymorphic types -- bug it seems, but hard to reason about.
* (Java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/109: `Instant`, integer/nanoseconds -- probably NOT a bug, but need to verify
* Jackson-jr
    * https://github.com/FasterXML/jackson-jr/issues/62: Support `at` with `JsonPointer` (but what abstraction? `JSON` probably, otherwise too many overloads) - problem, no `ObjectWriter` equivalent for jackson-jr
* JSON Schema: https://github.com/FasterXML/jackson-module-jsonSchema/issues/136 -- `ClassDescription` not used?
* Formats:
    * (CSV) https://github.com/FasterXML/jackson-dataformats-text/issues/7 -- Support coercion of empty strings to null objects
    * (CSV) https://github.com/FasterXML/jackson-dataformats-text/issues/45 -- trailing linefeed
        * (PR) ^^^ https://github.com/FasterXML/jackson-dataformats-text/pull/46 -- ideally rewrite

### Deferred - for now

* (databind) https://github.com/FasterXML/jackson-databind/issues/2283: problem with `READ_ONLY`, `List`s
    * PR: https://github.com/FasterXML/jackson-databind/pull/2284 -- sizable changes, not sure what to think
* (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/167 -- Apache Avro lib 1.8/1.9 problem

### Deferred - unlikely to revisit

* Databind
    * https://github.com/FasterXML/jackson-databind/pull/2180 -- order of Constructor / Factory method lookup for KEY deserializers (change order from current)
    * https://github.com/FasterXML/jackson-databind/issues/2305: problem with `@JsonCreator`, single string argument
        * Due to "all implicit" vs "all explicit": not sure if should change
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2461 -- `@JsonUnwrapped`, serializer caching
        * Would be good to fully understand, but may be fundamental problem with multi-level nesting
* (Java8) https://github.com/FasterXML/jackson-modules-java8/issues/111: Java8 module(s), serializability 
    * `java.time.format.DateTimeFormatter` NOT being `java.io.Serializable`. Failing test added.
    * Unfortunately, while fixed for 3.0, difficult to fix for `2.10` due to 
## Big Ideas

Note: many Big Ideas now included on [JSTEP](JSTEP) page.

But a scratchpad for stuff can be retained...

* Add new `JsonToken` type for "Native Object Id Reference", mostly for YAML?

## Documentation

(NOTE: need to include in some better way, but for now just need a place to add ideas)

Another dimension of things to work is... documentation.

* https://github.com/FasterXML/jackson-dataformats-text/issues/133: (YAML) Document multi-doc use case, differences
* Rewrite `jackson-databind` `README` to make it plain that JSON is NOT the only supported format: add examples, links
* Write blog entries about:
    1. How does property introspection COMPLETELY work
    2. Simple "untyped" serialization with Guava ImmutableMap/ImmutableList
    3. Using "Config Overrides"
    4. 2.10 features pre-sneak
    5. Jackson-jr custom `ValueReader`s, `ValueWriter`s (2.10)
    6. How are `JsonSerializer`s located, initialized
    7. How are `JsonDeserializer`s located, initialized

-----

## Recently completed

Here are things since August 31, 2019 (after 2.10.0.pr2)

### 2.9

### 2.10

* (guava) https://github.com/FasterXML/jackson-datatypes-collections/issues/56: Property naming for `Range` (04-Sep-2019)
* (guava) https://github.com/FasterXML/jackson-datatypes-collections/issues/58: Drop support for pre-v14 Guava (04-Sep-2019)
* (date/time): https://github.com/FasterXML/jackson-modules-java8/issues/51 -- Year key deserializer (04-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2378 -- `@JsonCreator`, alias (05-Sep-2019)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/242 -- Attribute order (05-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2442 -- `null`s via `ArrayNode.addAll()` (06-Sep-2019)
* (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/66 -- add `Json.mapOfFrom()`? (09-Sep-2019)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/326 -- force Repairing Mode for output (09-Sep-2019)
* (protobuf) https://github.com/FasterXML/jackson-dataformats-binary/issues/148 -- add an overload for schema generation (09-Sep-2019)
* (cbor) https://github.com/FasterXML/jackson-dataformats-binary/pull/178 -- fix a problem with offsets (09-Sep-2019)
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/83 -- Context/location incorrect (09-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2446 -- Java 7 support vs JDK 11 (module info) (09-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2309 -- Enum, `null`s (09-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2432: Module Bundles (10-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2357: Better error reporting (11-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2453: Add `DeserializationContext.readTree(JsonParser)` convenience method (11-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2164: `FactoryBasedEnumDeserializer` does not respect `DeserializationFeature.WRAP_EXCEPTIONS` (11-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2449 -- another polymorphic CV (12-Sep-2019)
* (streaming) https://github.com/FasterXML/jackson-core/issues/561 -- Improve parsing error message for unquoted token (13-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2129 -- Enum-as-index for Map keys (14-Sep-2019)
* (java8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/114 -- empty String "" as `null` Date/Time (or not) (15-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2133 -- Improved Error handling (PR) (15-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/1093 -- ObjectWriter, base type for generics? (15-Sep-2019)
* (core) https://github.com/FasterXML/jackson-core/issues/563 -- Async parser, array, location (18-Sep-2019)
* (datatypes-collections) https://github.com/FasterXML/jackson-datatypes-collections/pull/50: Guava, `RangeSet` handling (18-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2466 -- JDK7 `java.nio.file.Path`, Android, issue (19-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2460 -- another serialization gadget (CVE), wrt `ehcache` (19-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2467 -- Accept `JsonTypeInfo.As.WRAPPER_ARRAY` with no second argument to deserialize as "null value"
* (databind) https://github.com/FasterXML/jackson-databind/issues/2077 -- Odd Shape vs empty POJO/array for root value (20-Sep-2019)
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/80 -- case-insensitive values; annotation, java 8 date/time (22-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2458 -- `@JsonCreator`, null replacement (22-Sep-2019)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/325: XML polymorphic ids (23-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2472 -- polymorphic, default typing, NPE (2.10.0.pr3) (24-Sep-2019)

### 3.0
