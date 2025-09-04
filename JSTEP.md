#  Jackson STrategic Enhancement Proposals (JSTEP)

With Jackson 3, we want to start experimenting with something like "Jackson Big Ideas", maybe similar to Kafka [KIPs](https://cwiki.apache.org/confluence/display/KAFKA/Kafka+Improvement+Proposals).
Not unlike IETF RFCs, but bit smaller documents.

Name chosen (back in 2017) is "JSTEP" (Jackson STrategic Enhancement Proposal") and seems to work.

## Last update(s):

* 2025-02-25: Note that [JSTEP-3] fully complete
* 2025-02-05: Note that [JSTEP-2] is mostly complete

## Completed JSTEPs

* [JSTEP-1](JSTEP-1): Major Version 3.x High-level Upgrade Compatibility -- Maven, Java package renaming decided, implemented (Jackson 3.0) 
* [JSTEP-3](JSTEP-3): `JsonNode` improvements (for `3.0.0-rc2`)
* [JSTEP-4](JSTEP-4): Replace checked `JsonProcessingException` with unchecked `JacksonException` (Jackson 3.0)
* [JSTEP-6](JSTEP-6): Jackson 3 Big Renaming of Core Entities -- all planned renaming done
* [JSTEP-7](JSTEP-7): More modular on/off "Feature"s beyond existing mapper/ser/deser (Jackson 2.x)
* [JSTEP-8](JSTEP-8): Jackson 3 renaming of format-specific Read/Write features (Jackson 3.0)
* [JSTEP-9](JSTEP-9): Jackson 3.0 Removal of Deprecated 2.x Modules
* [JSTEP-10](JSTEP-10): Unifying testing structure/tools (JUnit 5)
    * All Jackson 3.x modules converted
* [JSTEP-11](JSTEP-11): Native JPMS `module-info.java` use
    * Missing Scala module: no current plans to complete (JPMS not supported by Scala community)
* [JSTEP-12](JSTEP-12): Head branch renaming: 2.19->2.x, master->3.x
* [JSTEP-14](JSTEP-14): Generate, publish SBOMs for Jackson components
    * Added to generate for 2.20, 3.0.0

## Mostly Completed JSTEPs

Some of JSTEPs are seemingly completed, but there is a small chance changes or follow-up work might be needed

* [JSTEP-2](JSTEP-2): Jackson 3 default setting, behavior changes -- a lot has been done, some work may remain (Jackson 3.0)

## JSTEPs started

* [JSTEP-5](JSTEP-5): Unify Date/Time handling, formats, defaults across JDK Classic, Joda and Java 8 date/time
    * Preliminary discussion on scope
* [JSTEP-13](JSTEP-13): Long-Term Support (LTS) branches, versions

## JSTEPs not yet worked on

## JSTEPs considered

* [JSTEP-15](JSTEP-15): Add JSpecify nullability annotations to Jackson 3
    * Postponed after 3.0, may be considered for 3.1 or later

### Processing Limits

Add some kind of processing limits for accepted input (max depth of nesting, number of keys per Object), to protected against DoS attacks. Similar to (for example), Woodstox' limits.

This was actually implemented without writing separate JSTEP entry; initial work for [Jackson 2.15](https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.15).
Relevant initial issues include:

* Main issue for streaming: [jackson-core#637](https://github.com/FasterXML/jackson-core/issues/637)
    * [jackson-core#815](https://github.com/FasterXML/jackson-core/issues/815): Maximum Number Token length for parsing
    * [jackson-core#863](https://github.com/FasterXML/jackson-core/issues/864): Maximum String Token length for parsing
    * [jackson-core#943](https://github.com/FasterXML/jackson-core/issues/943): Maximum Input nesting depth
* Related issue(s) for databind: [jackson-databind#2816](https://github.com/FasterXML/jackson-databind/issues/2816)

### Separate Tree Model for `jackson-dataformat-xml`

Add proper Tree Model for `jackson-dataformat-xml` (instead, minor improvements to existing `JsonNode`, like auto-conversion of `ObjectNode` to `ArrayNode`

* Made bit less necessary by 2.12 work to support implicit coercion of sequences into `ArrayNode` ([dataformat-xml#403](https://github.com/FasterXML/jackson-dataformat-xml/issues/403))
* Other reasons still exist so this may yet be added

## Sources for new JSTEPs

Although any improvement idea can become a JSTEP, one good source is [Major Design/Implementation Issues](Major-Design-Issues), which lists areas where current design limits implementation improvements.

Also, "most-wanted" labeled issues are a potential source:

* "Most Wanted" `jackson-databind` issues: https://github.com/FasterXML/jackson-databind/issues?q=is%3Aissue+is%3Aopen+label%3Amost-wanted
   * Previously implemented Most-Wanted: https://github.com/FasterXML/jackson-databind/issues?q=is%3Aissue+label%3Amost-wanted+is%3Aclosed

