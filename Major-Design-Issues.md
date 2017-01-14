# Major Design Issues

This page contains an overview of bigger areas of Design that have problems big enough that require sizable rewriting to solve.

Document last updated: 14-Jan-2017

## Creator Method handling

NOTE: was planned to be worked on 2.9, but likely to be postponed

## Unwrapped Properties implementation

Implementation behind `@JsonUnwrapped` annotation does not work very well on deserializer side (typically serialization is easier; issues there, if any, are smaller). The main challenge is that enclosing deserializer (`BeanDeserializer`) does not have enough information to actually handle such embedded properties: it does know there are "unwrapped" entities, but has no means to detect properties they contain, potentially recursively (since multiple levels of unwrapping are actually supported).

To improve handling, it will be necessary to expose more information, but this alone is not enough to improve handling.

Specific problems include:

* Since "parent" deserializer literally knows nothing of unwrapped properties (aside from the fact there are some), it can not:
    * Detect which properties are unknown, if any, and hence properties within context of some unwrapped properties are always handled using "ignore all unknown" approach
    * Since it is not known _which_ of unwrapped entities handles which properties, calls are made for all; this causes (minor?) performance overhead.

## Any Properties (`@JsonAnyGetter`, `@JsonAnySetter`)




