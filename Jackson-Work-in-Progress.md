# Jackson & Friends W-I-P

This page is a "living document" of on-going work, mostly by `@cowtowncoder` (Tatu), although other committers are welcome to update it as well.

Note that there is also a complementary set of things core developers may eventually work on but that may be better tackled by other contributors:
https://github.com/FasterXML/jackson-dataformat-xml/issues/432
[New Contributor Friendly Issues](https://github.com/FasterXML/jackson/wiki/Issues-For-New-Contributors)

Contents are divided in multiple sections, first in a few kinds of actionable (*) things:

* Things to evaluate -- haven't yet had a chance to fully grok
* Next up -- items to start work on (or being worked on)
* Urgent to fix -- security problems, correctness (corruption), reliability (threading/concurrency)
* Simple to fix -- low(er) hanging fruits that are likely relatively easily fixable (and important enough to include here)
* Important to fix -- things that important strategically, or highly "voted", but that are more involved to fix/implement.
https://github.com/FasterXML/jackson-modules-base/issues/118
and then one other theoretically-actionable category:

* Things to contemplate (not easy to fix and not even sure if behavior should change and/or if attempting to fix is worth the hassle or even possible), divided into
    1. May revisit
    2. Unlikely to revisit

as finally the "Recently Completed" addendum. Plus, I try to give "safe harbor" style guesstimate on timing of next minor (and in case of 3.0, major) releases.

Note that this page does NOT contain "Big Ideas" for Jackson 3.0: these are covered on separate [JSTEP](JSTEP) page.

(*) actionable meaning, in general, that progress is only/mostly limited by time available and not by inherent difficulty, or lack of design or ideas of how to tackle the need.

## Last updates

* 26-Apr-2020, tatu: Clean up after `2.11.0` release
* 26-Sep-2019, tatu: `2.10.0` (final) released: clear up "recently completed" entries
* 16-May-2019, tatu: Move now obsolete "recently completed" after 2.9.9 release, to make room
* 29-Oct-2018, tatu: Create the initial version

## When will 2.12 and 3.0 be out?

While patch releases occur somewhat frequently -- after initial minor version, usually once per month for 2 or 3, then 2-3 months after that -- minor versions have gone from "every 3 months" (with 1.x) to "every 6 months" (later 2.x) to "hard to say" (with 2.10 taking 2 years!).
And with 2.x -> 3.0 work being ambitious, that is even less predictable.

But, currently I think that:

* 2.12 should be released during 2020, before end of November
* 3.0 could get close to release candidates during mid 2020 (Q2/Q3?)

## Urgent/in-flight things

* (scala / jackson-bom) https://github.com/FasterXML/jackson-module-scala/issues/480 -- Drop Scala 2.10 support / jackson-bom entry
* (databind) https://github.com/FasterXML/jackson-databind/issues/2953 -- Polymorphic, EXISTING_PROPERTY, `@JsonAnyGetter`
* (afterburner) https://github.com/FasterXML/jackson-modules-base/issues/118 -- `int` with `@JsonFormat(shape=String)` not working)
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/232 -- YAML: Typed object throws "Missing type id" when annotated with @JsonIdentityInfo

## To Evaluate for 2.12.0-rc2?

* (databind) https://github.com/FasterXML/jackson-databind/issues/2944 -- `@JsonIdentityInfo` and `@JsonCreator`
* (jackson-datatypes-misc) https://github.com/FasterXML/jackson-datatypes-misc/issues/5 -- Consider adding `jackson-datatype-money` on `jackson-datatypes-misc` for 2.12
    * (external) https://github.com/zalando/jackson-datatype-money/issues/224 -- original issue
    * Waiting for PR
* (external) https://github.com/infobip/infobip-jackson-extension -- multi-level type resolution

## Urgent/in-flight but waiting for something

* (streaming) https://github.com/FasterXML/jackson-core/issues/584 -- Type Ids, allow skipping `null`
    * State?
* (protobuf) https://github.com/FasterXML/jackson-dataformats-binary/pull/220 -- Schema generation
    * Need tests, questions about API compatibility
* (databind) https://github.com/FasterXML/jackson-databind/issues/2920 -- Release 2.10.5.1 (after 2.12.0)

## Work-in-progress

Misc non-Jackson:

* (woodstox) https://github.com/FasterXML/woodstox/issues/91 -- Location, external subsets (test added via PR 98)
* (woodstox) https://github.com/FasterXML/woodstox/issues/110 -- Felix vs OSGi core dep
* (classmate) https://github.com/FasterXML/java-classmate/issues/50 -- Add a convenience method for the full set of types for a type
    * ^^^ PR https://github.com/FasterXML/java-classmate/pull/56

## To evaluate

* (databind) https://github.com/FasterXML/jackson-databind/issues/2816 -- Deeply nested "untyped" value (`java.lang.Object`) deserialization
* (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/207 -- `CsvSchema` introspection not working with Builder

## To work on

### 2.13

#### 2.13 / streaming

* (streaming) https://github.com/FasterXML/jackson-core/issues/478 -- `ByteBuffer` for non-blocking
* (streaming) https://github.com/FasterXML/jackson-core/issues/652-- `JsonProcessingException` input source, `byte[]`, no offsets

#### 2.13 / databind

* Databind, important, "most wanted":
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2045 -- `@PreSerialize` / `@PostDeserialize` method annotations
    * (databind) `JsonNodeFeature`? [JSTEP-3](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-3)
* Databind, important, other:
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2803 -- `@JsonIgnoreProperties`, cyclic types
        * Nasty, but not easy to fix, may have to wait for 2.13+
    * (databind) `@JsonNaming` on value class not applied to use via Builder -- Builder, `@JsonNaming` on value class
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2722 -- Allow construction of "format-bending" `ObjectMapper.Builder`s?
* Databind, simple: (many marked as "good first issue")
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1281 -- `@JsonIgnoreProperties` for serialization via "any getter"
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2287 - Allow overriding `FAIL_ON_MISSING_CREATOR_PROPERTIES` with `required = false`
* Databind, other:
    * https://github.com/FasterXML/jackson-databind/issues/1850: Enum, `@JsonValue`, `int`/`long`
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1770 -- BigDecimalNode (NaN due to `Double`) 
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2438 -- Duplicate property value Creator vs field/setter
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1172 -- Json View not working with JsonCreator
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2678 -- `@JacksonInject`, overrides (skip `private` fields if constructor)
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2667 -- Enum naming strategy?
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2354 -- Builder, static builder creation method?
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2465 -- `@JacksonInject`, `@JsonCreator`
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2536 -- Need a Feature like "READ_ENUM_KEYS_USING_INDEX" 0
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2563 -- Turkish I, part 2
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2692 -- Should never call `set()` on setterless property during deserialization
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2724 -- No Polymorphic Type Id for Object Ids, even if Default Typing enabled
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2932 -- Name auto-detection for Creator, `@JsonDeserialize`

#### 2.13, XML

Next:

* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/247 -- Root name (local name) not validated
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/322 -- Should throw error for mismatched wrapper name
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/306 -- @JacksonXmlText, creator, "" does not map to creator argument
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/150 -- Add DOCTYPE element
    * similarly, different XML declaration (`standalone`) -- closure/function of "write document beginning"
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/426 -- Polymorphic List deser problems again

Important

* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/75 -- Support `CharacterEscapes` using Stax (Woodstox/Aalto) functionality
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/244 -- Map names invalid

Other

* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/114 -- XML, `JsonParser.Feature.STRICT_DUPLICATE_DETECTION` not implemented
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/324 -- use of `xsi:type` for writing
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/358 -- Skip `xsi` values
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/356 -- Root name for Collection types 
     * https://github.com/FasterXML/jackson-dataformat-xml/pull/357 (PR)

Deferred:

* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/289 -- BigDecimal, type info
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/299 -- `@JsonUnwrapped`, unwrapped List
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/330 -- Deser, List, Kotlin, BigXML -- waiting for test case

#### 2.13, other dataformats

* Avro
   * (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/164 -- reader/writer schema, union
* CBOR
    * (cbor) https://github.com/FasterXML/jackson-dataformats-binary/issues/186 -- Max lengths for things
* CSV
    * (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/198 -- Numbers as (quoted) Strings always
    * (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/176 -- Allow skipping first line of input file
    * (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/10 -- missing `null` values
    * (csv / PR) https://github.com/FasterXML/jackson-dataformats-text/pull/97 -- nested values (old PR)
    * (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/210 -- Quote surrounding space?
* Protobuf
    * https://github.com/FasterXML/jackson-dataformats-binary/issues/73: (`protobuf`) References to nested types
    * Consider changing Schema-reading to use `Wire-schema` library: https://github.com/square/wire/tree/master/wire-library/wire-schema
* YAML:
    * (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/215 -- Doc start marker being written via `ObjectWriter` (done in constructor)

#### 2.13, other datatypes

* (guava/collections) https://github.com/FasterXML/jackson-datatypes-collections/pull/69 -- Add support for Guava primitives during deserialization

### 2.x

* Databind
    * https://github.com/FasterXML/jackson-databind/issues/2253: support multiple properties with `@JsonRootName`, unwap;
* Avro
    * (PR) (avro): https://github.com/FasterXML/jackson-dataformats-binary/pull/133 -- Logical types
    * (avro) https://github.com/FasterXML/jackson-dataformats-binary/issues/165 -- missing default value for `Map`

## Waiting....

* (databind) https://github.com/FasterXML/jackson-databind/issues/2572: `JsonSetter`, no-default-ctor -- not sure if bug or not; 2.9 vs 2.10 behavior
* (CBOR) https://github.com/FasterXML/jackson-dataformats-binary/issues/166 -- feature to force use of length-prefix for all String values (waiting for possible PR)

### Other/Misc


## Important Things

### 3.0

* Finish partial rewrite of `JsonFormat.Shape` handling to support ALL changes (POJO to/from non-POJO), for types AND properties
* https://github.com/FasterXML/jackson-databind/issues/2550: Rewrite Enum introspection via `AnnotationIntrospector`
* https://github.com/FasterXML/jackson-databind/issues/2246: "Iterable" `JavaType` for `Stream`, `Iterator` etc
* https://github.com/FasterXML/jackson-core/issues/485: Add `vanilla` version for generators, to optimize handling
    * f.ex. one with no `PrettyPrinter`, using standard quoting
* (databind) Introspection callbacks ("json schema"): simplify String-type callbacks etc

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

## Deferred

These entries have been evaluated but not solved (either worked without full solution, or deemed unlikely to be solved and no attempt made)

### Deferred - hope to revisit (when time permits)

* Databind
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2624 -- Config override for "with"-prefix (builders).
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2787 -- Field mix-ins do not work for `Enum`s
        * Can be fixed but requires changes to `AnnotationIntrospector`
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2686 -- `@JsonBackReference`, Builder
    * https://github.com/FasterXML/jackson-databind/issues/1986: `Throwable`, self-reference (NOTE: probably not really simple to solve, but need to evaluate)
    * https://github.com/FasterXML/jackson-databind/issues/2382: Support `AutoClosable` (NOTE: not as trivial to implement as I thought)
    * https://github.com/FasterXML/jackson-databind/issues/2087: Performance improvement for `BigDecimal` (see the end of comment section)
    * (databind) https://github.com/FasterXML/jackson-databind/issues/2593 -- Java 9, `StackTraceElement`
* Java 8:
    * (datatypes) https://github.com/FasterXML/jackson-modules-java8/issues/86 -- `Optional`, polymorphic types -- bug it seems, but hard to reason about.
    * (date/time) https://github.com/FasterXML/jackson-modules-java8/issues/109: `Instant`, integer/nanoseconds -- probably NOT a bug, but need to verify
    * (Java 8 optional) https://github.com/FasterXML/jackson-modules-java8/issues/154: `Optional<JsonNode>` not working.
        * Not a bug per se, but could this be improved?
* JSON Schema: https://github.com/FasterXML/jackson-module-jsonSchema/issues/136 -- `ClassDescription` not used?
* Formats:
    * (CSV) https://github.com/FasterXML/jackson-dataformats-text/issues/45 -- trailing linefeed
        * (PR) ^^^ https://github.com/FasterXML/jackson-dataformats-text/pull/46 -- ideally rewrite

### Deferred - for now

* (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/62: Support `at` with `JsonPointer` (but what abstraction? `JSON` probably, otherwise too many overloads) - problem, no `ObjectWriter` equivalent for jackson-jr
* (databind) https://github.com/FasterXML/jackson-databind/issues/1196: Collect multiple errors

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
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/173 -- yaml doc from empty input
    * Not clear we should do anything different: empty content is not parsed as valid Document by SnakeYAML
    * But technically we probably could induce empty Object if that made sense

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
    6. Null handling with XML (esp. `String`, `List`/`Map`)

-----

## Recently completed

Here are things since April 26, 2020 (time of 2.11.0 release)

### 2.9

### 2.10

### 2.11 (since 2.11.3)

* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/428 -- WINDOWS-1252 encoding (16-Oct-2020)
* (annotations, at first) https://github.com/FasterXML/jackson-annotations/pull/178 -- Maven build, LICENSE (20-Oct-2020)
* (streaming) https://github.com/FasterXML/jackson-core/pull/647 -- fix an NPE (27-Oct-2020)

### 2.12 (since 2.12.0-rc1, 12-Oct-2020)

* (databind) https://github.com/FasterXML/jackson-databind/issues/2878 -- source-incompatible `ObjectMapper.treeToValue()` change (12-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2880 -- PropertyNamingStrategy constant deprecated in 2.7 (12-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2775 -- Disabling FAIL_ON_INVALID_SUBTYPE breaks enum deserialization with interfaces (13-Oct-2020)
* (jax-rs) https://github.com/FasterXML/jackson-jaxrs-providers/pull/127 -- Make JAX-RS impl optional for providers other than JSON too (14-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2804 -- Exception for "float to int" coercion fail (14-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/1458 -- `@JsonAnyGetter` should be allowed on a field (15-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2885 -- `JsonNode.canConvertToExactIntegral()` (20-Oct-2020)
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/184 -- `DurationDeserializer` ignores `@JsonFormat.pattern` on property
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/94 -- Deserialization of timestamps with UTC timezone to LocalDateTime doesn't yield correct time (21-Oct-2020)
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/188 -- TimeZone/offset for serialization (22-Oct-2020)
* (Afterburner) https://github.com/FasterXML/jackson-modules-base/pull/85 -- Blackbird! (22-Oct-2020)
* (databind) PR by @siy - https://github.com/FasterXML/jackson-databind/pull/2879 -- Strict property ordering for serialization (23-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2903 -- `CoercionConfig` for Enums (23-Oct-2020)
* (streaming) https://github.com/FasterXML/jackson-core/issues/500: allow "optional padding" for base64 (not just required/not-allowed choices) (26-Oct-2020)
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/175 -- YAMLGenerator.Feature.INDENT_ARRAYS only indents with 1 (26-Oct-2020)
* (cbor) https://github.com/FasterXML/jackson-dataformats-binary/pull/222 -- Feature to allow invalid surrogates (28-Oct-2020)
* (java 8 date/time) https://github.com/FasterXML/jackson-modules-java8/issues/189 -- `DurationSerializer` wrt Pattern (28-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2909 -- `@JsonValue` + Map + include non-empty (31-Oct-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2871 -- `@JsonKey` for Map key config (02-Nov-2020)
* (kotlin) https://github.com/FasterXML/jackson-module-kotlin/issues/385 -- Moditect module info for Kotlin (03-Nov-2020)
* (JAXB annotations) https://github.com/FasterXML/jackson-modules-base/issues/115 -- remove "java.bean.Introspector" dep
* (databind) https://github.com/FasterXML/jackson-databind/pull/2895 -- static factory methods, unbound `<T>` type variable (06-Nov-2020)
* (streaming) https://github.com/FasterXML/jackson-core/pull/573 -- configurable filtering (08-Nov-2020)
* (databind) https://github.com/FasterXML/jackson-databind/pull/2925 -- java.sql.Blob (08-Nov-2020)
* (guava) https://github.com/FasterXML/jackson-datatypes-collections/issues/79 -- NPE due to bad calls for `RangeSet` (09-Nov-2020)
* (jax-rs) https://github.com/FasterXML/jackson-jaxrs-providers/pull/128 -- Module info changes (10-Nov-2020)
* (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/360 -- write `xsi:nil` (`ToXmlGenerator.Feature.WRITE_NULLS_AS_XSI_NIL` added, implementation not yet) (10-Nov-2020)
* (yaml) https://github.com/FasterXML/jackson-dataformats-text/issues/231 -- Type and Object Id (11-Nov-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2811 -- Custom `TypeIdResolver`, generic types (11-Nov-2020)
* (databind) https://github.com/FasterXML/jackson-databind/issues/2932 -- `BasicDeserializerFactory._addImplicitConstructorCreators()` (16-Nov-2020)
* (afterburner) https://github.com/FasterXML/jackson-modules-base/issues/117 -- `int` vs `ToStringSerializer` (20-Nov-2020)

### 3.0

### Other

* (woodstox) https://github.com/FasterXML/woodstox/issues/112 -- MAX-ATTRIBUTES setting only loosely enforced (28-Aug-2020)
