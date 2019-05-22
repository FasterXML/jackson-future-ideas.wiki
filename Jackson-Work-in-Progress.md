# Jackson WIP

This page is a "living document" of on-going work, mostly by @cowtowncoder (Tatu), although other committers are welcome to update it as well.

Contents are divided in 3 sections, of actionable (*) things:

1. Urgent things -- security problems, correctness (corruption), reliability (threading/concurrency)
2. Simple things -- low(er) hanging fruits that are likely relatively easily fixable (and important enough to include here)
3. Important -- things that important strategically, or highly "voted", but that are more involved to fix/implement.

as well as one "Recently Completed" addendum. Plus, I try to give "safe harbor" style guestimate on timing of next minor (and in case of 3.0, major) releases.

Note that this page does NOT contain "Big Ideas" for Jackson 3.0: these are covered on separate [JSTEP](JSTEP) page.

(*) actionable meaning, in general, that progress is only/mostly limited by time available and not by inherent difficulty, or lack of design or ideas of how to tackle the need.

## Last updates

* 29-Mar-2019, tatu: Add guestimates for 2.10, 3.0 release timing
* 15-Dec-2018, tatu: With release `2.9.8`, trim down "recently completed"
* 29-Oct-2018, tatu: Create the initial version

## When will 2.10 and 3.0 be out?

While patch releases occur somewhat frequently -- after initial minor version, usually once per month for 2 or 3, then 2-3 months after that -- minor versions have gone from "every 3 months" (with 1.x) to "every 6 months" (later 2.x) to "I don't quite know". And with 2.x -> 3.0 work being ambitious, that is even less predictable.

But, currently I think that:

* 2.10 MAY be released by end of May 2019 but IS LIKELY to be released by end of June 2019. Release may well mean "the first release candidate"
* 3.0 is UNLIKELY to be released BEFORE end of 2019: work is mostly on hold until `2.10` is out, but should pick up after that gets released.

## To evaluate

### 2.10

* Java 8 date/time: https://github.com/FasterXML/jackson-modules-java8/issues/112 -- JDK 8 vs JDK 10, `Instant`
* Databind: https://github.com/FasterXML/jackson-databind/issues/2331 -- `TypeFactory` resolving complex self-referential `List` subtype

## Urgent things

### 3.0

### 2.10

* https://github.com/FasterXML/jackson-core/issues/479: rewrite `BufferRecycler` fix
* Java 9 Modules work:
    * https://github.com/FasterXML/jackson-modules-base/pull/81
* Class name validator, a MUST-HAVE for 2.10
    * https://github.com/FasterXML/jackson-databind/issues/2195: Add abstraction for `ClassNameValidator`, for default typing, `@JsonTypeInfo`

### 2.9


## Simple Things

### 3.0

* Annotations
    * https://github.com/FasterXML/jackson-annotations/pull/149: Use `@Repeated` on annotations like `JsonSubtypes.Type`
* Streaming
    * Remove mutability of `JsonGenerator`: NOTE, `CharacterEscapes` hard (due to JSONP); pretty-printer easier, max-non-escaped easy too? Features?
    * https://github.com/FasterXML/jackson-core/issues/507: Escape forward slash in Strings by default (but also allow change)
* Databind
    * https://github.com/FasterXML/jackson-databind/issues/1687: JsonView with JsonNode (convenience method)
* Formats

### 2.10

* Streaming
    * https://github.com/FasterXML/jackson-core/issues/517: add `JsonGenerator.writeStartObject(Object, int)`
    * https://github.com/FasterXML/jackson-core/issues/533: BOM unaccounted for wrt `Location`
        * (PR) https://github.com/FasterXML/jackson-core/pull/534
* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2253: support multiple properties with `@JsonRootName`, unwap;
    * https://github.com/FasterXML/jackson-databind/issues/1986: `Throwable`, self-reference (NOTE: probably not really simple to solve, but need to evaluate)
    * https://github.com/FasterXML/jackson-databind/issues/2283: problem with `READ_ONLY`, `List`s
        * PR: https://github.com/FasterXML/jackson-databind/pull/2284 -- sizable changes, not sure what to think
    * https://github.com/FasterXML/jackson-databind/issues/2323: BigDecimal As-plain + As-String combination not working.
   * https://github.com/FasterXML/jackson-databind/issues/2305: problem with `@JsonCreator`, single string argument
        * Due to "all implicit" vs "all explicit": not sure if should change
* Dataformats, binary
    * https://github.com/FasterXML/jackson-dataformats-binary/issues/73: (`protobuf`) References to nested types
* Dataformats, text
    * https://github.com/FasterXML/jackson-dataformats-text/issues/116: (YAML) handle "null" String by quoting
    * https://github.com/FasterXML/jackson-dataformat-xml/issues/311: (XML) namespace binding issue
    * https://github.com/FasterXML/jackson-dataformat-xml/issues/325: (XML) polymorphic ids
    * https://github.com/FasterXML/jackson-dataformats-text/issues/133: (YAML) Document multi-doc use case, differences
* Java 8 date/time:
    * https://github.com/FasterXML/jackson-modules-java8/issues/107: `MonthDaySerializer` serialization
    * (PR) https://github.com/FasterXML/jackson-modules-java8/pull/110: Java 8 date/time -- nanoseconds
    * https://github.com/FasterXML/jackson-modules-java8/issues/105: LocalTime should be `time`, not `datetime` in schema
         * (PR) https://github.com/FasterXML/jackson-modules-java8/pull/104
    * https://github.com/FasterXML/jackson-modules-java8/issues/111: Java8 module(s), serializability
        * Unfortunately, while fixed for 3.0, difficult to fix for `2.10` due to `java.time.format.DateTimeFormatter` NOT being `java.io.Serializable`. Failing test added.
* Other
    * (PR) https://github.com/FasterXML/jackson-datatypes-collections/pull/50: Guava, `RangeSet` handling

### 2.9

## Important Things

### 3.0

* Finish partial rewrite of `JsonFormat.Shape` handling to support ALL changes (POJO to/from non-POJO), for types AND properties
* https://github.com/FasterXML/jackson-databind/issues/2246: "Iterable" `JavaType` for `Stream`, `Iterator` etc
* https://github.com/FasterXML/jackson-core/issues/485: Add `vanilla` version for generators, to optimize handling

### 2.10

Databind - important

* https://github.com/FasterXML/jackson-databind/issues/18: Make `JsonNode` JDK Serializable
* https://github.com/FasterXML/jackson-core/issues/500: allow "optional padding" for base64 (not just required/not-allowed choices)
* https://github.com/FasterXML/jackson-databind/issues/2237: `JsonNode` improvements.
* https://github.com/FasterXML/jackson-databind/issues/1114: `@JsonFormat`, number formatting -- can use `JsonGenerator.canWriteFormattedNumbers()` (added in 2.8)
* https://github.com/FasterXML/jackson-databind/issues/2087: Performance improvement for `BigDecimal` (see the end of comment section)
* https://github.com/FasterXML/jackson-databind/issues/1196: Collect multiple errors

Other

* https://github.com/FasterXML/jackson-dataformats-text/issues/115: (CSV) `JsonProperty.index` is not honored by `CsvSchema` builder
* https://github.com/FasterXML/jackson-jr/issues/32: (Jackson-jr) Support subset of Jackson annotations (`@JsonProperty` et al)
* https://github.com/FasterXML/jackson-dataformats-text/issues/100: (Properties) -- allow support for Prefixes
   * PR: https://github.com/FasterXML/jackson-dataformats-text/pull/105

### 2.9

## Big Ideas

Note: many Big Ideas now included on [JSTEP](JSTEP) page.

But a scratchpad for stuff can be retained...

* Add new `JsonToken` type for "Native Object Id Reference", mostly for YAML?

## Documentation

(NOTE: need to include in some better way, but for now just need a place to add ideas)

Another dimension of things to work is... documentation.

* Rewrite `jackson-databind` `README` to make it plain that JSON is NOT the only supported format: add examples, links
* Write blog entries about:
    1. How does property introspection COMPLETELY work
    2. Simple "untyped" serialization with Guava ImmutableMap/ImmutableList

-----

## Recently completed

Here are things since December 2018, after release of `2.9.8` (except for 3.0 some earlier too)

### 2.9

* https://github.com/FasterXML/jackson-datatype-json-org/issues/15 (org.json): Misleading exception when trying to deserialize JSON String as `org.json.JSONArray` value (07-Jan-2019)
* https://github.com/FasterXML/jackson-databind/issues/1408: Sync on `getBounds()` (15-Jan-2019)
* https://github.com/FasterXML/jackson-core/pull/510: `ArrayIndexOutOfBounds` for unquoted names, reader-parser. (16-Jan-2019)
* https://github.com/FasterXML/jackson-databind/issues/2221: `DeserializationProblemHandler`, type `Void.class` (17-Jan-2019)
* https://github.com/FasterXML/jackson-databind/pull/2227: Enum exception typo (18-Jan-2019)
* https://github.com/FasterXML/jackson-modules-base/pull/70: Afterburner, `MapperFeature.ALLOW_COERCION_OF_SCALARS` (28-Jan-2019)
* https://github.com/FasterXML/jackson-dataformats-text/issues/63 (yaml): Null Object Ids written.
* https://github.com/FasterXML/jackson-core/issues/516: `_inputPtr` OBO (13-Feb-2019)
* https://github.com/FasterXML/jackson-dataformats-text/issues/122: CSV. `readValues(null)`, infinite loop (18-Feb-2019)
* https://github.com/FasterXML/jackson-modules-base/issues/49: (afterburner) Locking of class loading (16-Feb-2019)
* https://github.com/FasterXML/jackson-dataformats-text/issues/123: (YAML) Problem with ObjectId (20-Feb-2019)
* https://github.com/FasterXML/jackson-dataformat-xml/issues/333: (XML) no Decorator applied
* https://github.com/FasterXML/jackson-dataformats-text/issues/90: (YAML) base64 encoding problem (26-Feb-2019)
* https://github.com/FasterXML/jackson-dataformats-text/issues/68: (YAML) escaping of reserved names (27-Feb-2019)
* https://github.com/FasterXML/jackson-databind/issues/2265 -- Unmodifiable List, polymorphic (02-Mar-2019)
* https://github.com/FasterXML/jackson-dataformats-text/issues/91: (textformat/Properties) Should not escape when writing `Properties` object
* https://github.com/FasterXML/jackson-datatypes-collections/issues/45 (Guava): `HostAndPort` (05-Apr-2019)
* https://github.com/FasterXML/jackson-core/issues/531: incorrect location offset for async parser (05-Apr-2019)
* https://github.com/FasterXML/jackson-dataformats-binary/issues/159: (`cbor`) Use of longer-than-optimal encoding for String lengths (06-May-2019)
* https://github.com/FasterXML/jackson-databind/issues/2303: Reference type deserializer, null values (07-May-2019)
* https://github.com/FasterXML/jackson-databind/issues/2324: problem with `StringCollection`, custom deser (10-May-2019)
* CVE: https://github.com/FasterXML/jackson-databind/issues/2326 (14-MAy-2019)
* (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/161 -- problem with Unions, schema evolution

### 2.10

* https://github.com/FasterXML/jackson-databind/issues/2223: Add `missingNode()` method in `JsonNodeFactory` (11-Jan-2019)
* https://github.com/FasterXML/jackson-dataformats-binary/issues/155: Only flush outputs when FLUSH_PASSED_TO_STREAM is allowed (14-Jan-2019)
* https://github.com/FasterXML/jackson-core/issues/464: Add "maximum unescaped char" limit option in `JsonFactory.builder()` (14-Jan-2019)
* https://github.com/FasterXML/jackson-databind/issues/2189: Bounds checks (`int`, `long`) for `TreeTraversingParser` (and verify `TokenBuffer`'s too) (16-Jan-2019)
* https://github.com/FasterXML/jackson-databind/issues/2211: change in `ObjectMapper.readTree()` for "no content" return value in 2.9 (24-Jan-2019)
* (hibernate) https://github.com/FasterXML/jackson-datatype-hibernate/issues/125: Ignore missing entities when lazy loading is enabled, if (newly added) `Feature.WRITE_MISSING_ENTITIES_AS_NULL` is enabled (24-Jan-2019)
* https://github.com/FasterXML/jackson-databind/issues/2220: avoid short-circuit for `ObjectMapper.convertValue()` (25-Jan-2019)
* https://github.com/FasterXML/jackson-databind/pull/2241: Add `PropertyNamingStrategy.LOWER_DOT_CASE` (04-Feb-2019)
* https://github.com/FasterXML/jackson-databind/issues/1675: Remove `IOException` from String/`byte[]` sourced parse methods (04-Feb-2019)
* https://github.com/FasterXML/jackson-databind/issues/2236: `Double.NaN`, polymorphic type info due to serialization as String (08-Feb-2019)
* https://github.com/FasterXML/jackson-core/pull/518: Perf improvement for `int`/`long` decoding from `char-backed sources
* JAX-RS: https://github.com/FasterXML/jackson-jaxrs-providers/issues/111 -- annotation equality can not be assumed (05-May-2019)
* https://github.com/FasterXML/jackson-databind/issues/2311: Unnecessary multi-view check creation
 (06-May-2019)

### 3.0

* https://github.com/FasterXML/jackson-databind/issues/2176: add `JsonMapper.shared()` (and ditto for other mappers)  (10-Dec-2018)
* https://github.com/FasterXML/jackson-databind/pull/2196: Type safety wrt `TypeReference`, `ObjectMapper.readValue()` (10-Jan-2019)
* https://github.com/FasterXML/jackson-dataformats-text/pull/106 (YAML): update to `SnakeYAML` engine (27-Feb-2019)
* https://github.com/FasterXML/jackson-modules-base/pull/52 (MrBean): allow overrides (04-Apr-2019)
* https://github.com/FasterXML/jackson-databind/pull/2297 -- NPE for unknown properties (11-Apr-2019)

