# Jackson & Friends W-I-P

This page is a "living document" of on-going work, mostly by `@cowtowncoder` (Tatu), although other committers are welcome to update it as well.

Note that there is also a complementary set of things core developers may eventually work on but that may be better tackled by other contributors:

[New Contributor Friendly Issues](https://github.com/FasterXML/jackson/wiki/Issues-For-New-Contributors)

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

* 11-Dec-2019, tatu: (regular daily update)
* 26-Sep-2019, tatu: `2.10.0` (final) released: clear up "recently completed" entries
* 16-May-2019, tatu: Move now obsolete "recently completed" after 2.9.9 release, to make room
* 29-Oct-2018, tatu: Create the initial version

## When will 2.11 and 3.0 be out?

While patch releases occur somewhat frequently -- after initial minor version, usually once per month for 2 or 3, then 2-3 months after that -- minor versions have gone from "every 3 months" (with 1.x) to "every 6 months" (later 2.x) to "I don't quite know". And with 2.x -> 3.0 work being ambitious, that is even less predictable.

But, currently I think that:

* Depending on scope of 2.11, first pre-release candidate could be out by end of 2019, with release in early 2020.
* 3.0 is UNLIKELY to be released BEFORE early 2020, but work on it will continue concurrently with 2.11 release.

## Urgent things

* Document process for verifying PGP keys used for signing

## Work-in-progress

* (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/70 -- `ReaderWriterModifier`
   * Needed for: (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/32: Support subset of Jackson annotations (`@JsonProperty` et al)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/283 -- `Either`, type resolution
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/281 -- Singleton, deserialization
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/374 -- DeserializationFeature.UNWRAP_ROOT_VALUE in XML
* (PR / 2.11) https://github.com/FasterXML/jackson-databind/pull/2533 -- prevent use of "unsafe" base class with PTV.
* (PR / 2.11 / rebase / CSV) https://github.com/FasterXML/jackson-dataformats-text/pull/97 -- nested values (old PR)
* (streaming/2.11) https://github.com/FasterXML/jackson-core/issues/572 -- configurable filtering
    * ^^^ PR https://github.com/FasterXML/jackson-core/pull/573

## To evaluate

* (streaming) https://github.com/FasterXML/jackson-core/issues/584 -- Type Ids, allow skipping `null`
* (databind) https://github.com/FasterXML/jackson-databind/issues/2536 -- Need a Feature like "READ_ENUM_KEYS_USING_INDEX" 0
* (woodstox) https://github.com/FasterXML/woodstox/issues/91 -- Location, external subsets (test added via PR 98)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2563 -- Turkish I, part 2
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/377 -- Base64Variant
* (databind / java8 datetime) https://github.com/FasterXML/jackson-databind/issues/1624 -- ISO-8601 formatting, colon in timezone

## To work on

### 3.0

### 2.11

* (XML) https://github.com/FasterXML/jackson-dataformat-xml/issues/324: use of `xsi:type` for writing
* (cbor) https://github.com/FasterXML/jackson-dataformats-binary/issues/186 -- Max lengths for things

## Waiting....

* (databind) https://github.com/FasterXML/jackson-databind/issues/2572: `JsonSetter`, no-default-ctor -- not sure if bug or not; 2.9 vs 2.10 behavior
* (databind) https://github.com/FasterXML/jackson-databind/issues/2509 -- `AnnotatedMethod.setValue()`, exception unwrapping (need Test)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2486 -- Builder Deserialization with JsonCreator Value vs Array (Need Test)
* (Smile) https://github.com/FasterXML/jackson-dataformats-binary/issues/158 -- `BigDecimal`, `NaN` (need test case)
* (CBOR) https://github.com/FasterXML/jackson-dataformats-binary/issues/166 -- feature to force use of length-prefix for all String values (waiting for possible PR)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2545 -- ClassCast via Spring, polymorphic typing -- need Test Case

## 2.10, next

* XML
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/318 -- "Empty" POJO from "blank" (all-ws)
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/360 -- write `xsi:nil` (`ToXmlGenerator.Feature.WRITE_NULLS_AS_XSI_NIL` added, implementation not yet)
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/356 -- Root name for Collection types 
        * https://github.com/FasterXML/jackson-dataformat-xml/pull/357 (PR)

## 2.10, later

### 2.10

* Avro
    * (PR) (avro): https://github.com/FasterXML/jackson-dataformats-binary/pull/133 -- Logical types
    * (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/165 -- missing default value for `Map`
* (CSV) https://github.com/FasterXML/jackson-dataformats-text/issues/10 -- missing `null` values
* XML
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/319: Empty List fail
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/358 -- XSI namespace in general
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/219 -- String-argument constructor 
* Lenient deserialization
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1852: Case-insensitive Booleans
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2113: Leniency vs scalars (Boolean)
* Databind
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2465 -- `@JacksonInject`, `@JsonCreator`
    * https://github.com/FasterXML/jackson-databind/issues/2438 -- Duplicate property value Creator vs field/setter
    * https://github.com/FasterXML/jackson-core/issues/500: allow "optional padding" for base64 (not just required/not-allowed choices)

### Other/Misc

* (UUID) https://github.com/cowtowncoder/java-uuid-generator/pull/33 -- switch to `slf4j` API

## Important Things

### 3.0

* https://github.com/FasterXML/jackson-databind/issues/2548: default `SubTypeValidator` in 3.0 for `@JsonTypeInfo`
    * and likely new annotation? (`@JsonSubTypeValidator`?)
* Finish partial rewrite of `JsonFormat.Shape` handling to support ALL changes (POJO to/from non-POJO), for types AND properties
* https://github.com/FasterXML/jackson-databind/issues/2550: Rewrite Enum introspection via `AnnotationIntrospector`
* https://github.com/FasterXML/jackson-databind/issues/2246: "Iterable" `JavaType` for `Stream`, `Iterator` etc
* https://github.com/FasterXML/jackson-core/issues/485: Add `vanilla` version for generators, to optimize handling
    * f.ex. one with no `PrettyPrinter`, using standard quoting
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/359 -- Test fail wrt String `null` vs ""
* (databind) Introspection callbacks ("json schema"): simplify String-type callbacks etc

### 2.11

Databind/annotations:

* https://github.com/FasterXML/jackson-databind/issues/1296 -- `@JsonIncludeProperties`

Other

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
    * https://github.com/FasterXML/jackson-databind/issues/2496: "null key" and "null value" serializers via `MapperBuilder`, not module?

### 2.11

* Jackson-jr
    * (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/64 -- error message, property names
    * (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/51 -- Dup detection for trees
* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2253: support multiple properties with `@JsonRootName`, unwap;
    * https://github.com/FasterXML/jackson-databind/issues/1850: Enum, `@JsonValue`, `int`/`long`
* Dataformats, binary
    * https://github.com/FasterXML/jackson-dataformats-binary/issues/73: (`protobuf`) References to nested types

## Deferred

These entries have been evaluated but not solved (either worked without full solution, or deemed unlikely to be solved and no attempt made)

### Deferred - hope to revisit (when time permits)

* Databind
    * https://github.com/FasterXML/jackson-databind/issues/1986: `Throwable`, self-reference (NOTE: probably not really simple to solve, but need to evaluate)
    * https://github.com/FasterXML/jackson-databind/issues/2382: Support `AutoClosable` (NOTE: not as trivial to implement as I thought)
    * https://github.com/FasterXML/jackson-databind/issues/2087: Performance improvement for `BigDecimal` (see the end of comment section)
    * https://github.com/FasterXML/jackson-databind/issues/1196: Collect multiple errors
* (Java 8 / datatypes) https://github.com/FasterXML/jackson-modules-java8/issues/86 -- `Optional`, polymorphic types -- bug it seems, but hard to reason about.
* (Java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/109: `Instant`, integer/nanoseconds -- probably NOT a bug, but need to verify
* (Kava 8 optional) https://github.com/FasterXML/jackson-modules-java8/issues/154: `Optional<JsonNode>` not working.
    * Not a bug per se, but could this be improved?
* Jackson-jr
    * https://github.com/FasterXML/jackson-jr/issues/62: Support `at` with `JsonPointer` (but what abstraction? `JSON` probably, otherwise too many overloads) - problem, no `ObjectWriter` equivalent for jackson-jr
* JSON Schema: https://github.com/FasterXML/jackson-module-jsonSchema/issues/136 -- `ClassDescription` not used?
* Formats:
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
* Jackson 2.10 release documentation: (PolymorphicTypeValidator, JsonNode impr done)
    1. Jackson-jr improvements: read value sequences, custom `ValueReader`s, `ValueWriter`s
* Write blog entries about:
    1. How does property introspection COMPLETELY work
    2. Simple "untyped" serialization with Guava ImmutableMap/ImmutableList
    3. Using "Config Overrides"
    4. How are `JsonSerializer`s located, initialized
    5. How are `JsonDeserializer`s located, initialized

-----

## Recently completed

Here are things since September 26, 2019 (time of 2.10.0 release)

### 2.9

* (databind) https://github.com/FasterXML/jackson-databind/issues/2478 -- CVE wrt `commons-dbcp` (28-Sep-2019)

### 2.10

* (afterburner) https://github.com/FasterXML/jackson-modules-base/issues/82 -- Java 12 problem
* (databind) https://github.com/FasterXML/jackson-databind/issues/2457 -- Enum subtypes as Map keys (29-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2475 -- `setCurrentValue()`, `StringCollectionSerializer` (29-Sep-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2473 -- error location reporting, custom String deserializer in `List` (29-Sep-2019)
* (streaming) https://github.com/FasterXML/jackson-core/issues/455 -- wrong location for EOF
* (joda) [#108](https://github.com/FasterXML/jackson-datatype-joda/issues/108) -- `JodaDateSerializer` Discards Shape Override Preference (05-Oct-2019)
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/127 -- ZonedDateTime in map keys ignores option to write Zone IDs (06-Oct-2019)
* (jax-rs) https://github.com/FasterXML/jackson-jaxrs-providers/issues/114 -- module-info `javax.ws.rs-api` (06-Oct-2019)
* (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/15 -- Add a `CsvParser.Feature.SKIP_EMPTY_LINES` to allow skipping empty rows (07-Oct-2019)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/176 -- Android compatibility (14-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2513 -- `BigDecimal`, "as string" (19-Oct-2019)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/pull/244 -- singleton handling (21-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2519 -- `BigDecimal` "as-string" in `List<Object>` (23-Oct-2019)
* (cbor) https://github.com/FasterXML/jackson-dataformats-binary/issues/185 -- possible DoS with nested tags (01-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2534 -- arrays, `PolymorphicTypeValidator` (06-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2535 -- `byte[]` to `String` coercion for String collection/array deserializers (07-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2556 -- TypeId caching, sync (30-Nov-2019)
* (streaming) https://github.com/FasterXML/jackson-core/issues/582 -- `writeStartArray()` delegation (02-Dec-2019)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/269 -- `Regex` deserializer (05-Dec-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2567 -- target type, Boolean vs List (09-Dec-2019)
* (databind/2.10) https://github.com/FasterXML/jackson-databind/issues/2566 -- `MissingNode` vs "null" (10-Dec-2019)
* (jaxrs/2.10) https://github.com/FasterXML/jackson-jaxrs-providers/pull/121 -- module-info wrt api/impl (10-Dec-2019)
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/163 -- `SequenceWriter` does not write multiple docs (11-Dec-2019)
* (ion) * (Ion) https://github.com/FasterXML/jackson-dataformats-binary/issues/189 -- writeValues() (17-Dec-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2573 -- Map inclusion rules (26-Dec-2019)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/pull/366 -- `xsi:nil` problem with nesting (04-Jan-2020)

### 2.11

* (streaming) https://github.com/FasterXML/jackson-core/issues/565 -- add missing `writeNumberField()` overloads (04-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2487 -- BeanDeserializerBuilder Protected Factory Method for Extension (04-Oct-2019)
* (joda) https://github.com/FasterXML/jackson-datatype-joda/pull/105 -- offset ignored for `Interval` (05-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2484 -- Test stability improvements (07-Oct-2019)
* (jax-rs) https://github.com/FasterXML/jackson-jaxrs-providers/pull/109 -- Security access for class load (07-Oct-2019)
* (Java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/58 -- Should not parse `LocalDate`s from number (timestamp) -- or at least should have an option preventing (08-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2503 -- Support `@JsonSerialize(keyUsing)` and `@JsonDeserialize(keyUsing)` on Key class itself (16-Oct-2019)
* (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/7: Support coercion of empty strings to null objects (21-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2049: TreeTraversingParser and UTF8StreamJsonParser create contexts differently (25-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2525: Incorrect `JsonStreamContext` for `TokenBuffer` and `TreeTraversingParser` (25-Oct-2019)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/80: Boolean property handling (25-Oct-2019)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/130 -- Default parameter handling (25-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2529 -- `@JsonSetter` tests for `EnumSet` / `EnumMap` (28-Oct-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2526 -- CVE wrt `ehcache`/JNDI (01-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2515 -- multiple type ids (05-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2480 -- Fix `JavaType.isEnumType()` to support sub-classes (13-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2352 -- Aliases for Enums (24-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2539 -- Add `Deserializer.hasDeserializerFor()` (26-Nov-2019)
* (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/179 -- `canWriteBinaryNatively()` (26-Nov-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2565 -- Optional with String (09-Dec-2019)
* (ion) https://github.com/FasterXML/jackson-dataformats-binary/pull/192 -- Allow `IonObjectMapper` with class name annotation introspector to deserialize generic subtypes (18-Dec-2019)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2527 -- Add `MapperFeature` to support Kotlin's "is-getters" (27-Dec-2019)

### 3.0

### Other

* ["Jackson 2.10 features"](https://medium.com/@cowtowncoder/jackson-2-10-features-cd880674d8a2) (28-Sep-2019)
* (woodstox) https://github.com/FasterXML/woodstox/issues/84 -- test fail on Windows (28-Sep-2019)
* (woodstox) https://github.com/FasterXML/woodstox/pull/88 -- missing trailing quote? (01-Nov-2019)
* (woodstox) https://github.com/FasterXML/woodstox/issues/97 -- ArrayIndexOutOfBounds with copyEvent
