(Back to [JSTEP](JSTEP) page)

-----

# JSTEP-10: Unify testing structure/tools

Main discussion : https://github.com/FasterXML/jackson/discussions/249

Related change issues
- https://github.com/FasterXML/jackson/discussions/249
- https://github.com/FasterXML/jackson-databind/discussions/4190
- https://github.com/FasterXML/jackson-databind/pulls?q=is:pr+migrate+junit+

## Author

Joo Hyuk Kim (@joohyukkim)

## Version History

* 2025-01-30 : (tatu) Updates; only 2 providers (JAX-RS, Jakarta-RS) missing!
* 2025-01-22 : (tatu) Update wrt completed `jackson-datatypes-collections` conversion
* 2024-12-28 : Initial set-up --skeletal, contents, issues etc...

## Background

Currently in Jackson 2.x (up to 2.18), most of modules including core and extensions have test suite shaped in following way.

1. Co-existence of `JUnit 4` and `JUnit 5`
2. Exclude `/failing` tests using `maven-surefire-plugin` except `jackson-databind` module where we have ["New failing test management using Jupiter extension"](https://github.com/FasterXML/jackson-databind/pull/4696) since 2.18 version.

## Scope

### Scope : changes to make

To keep up with Jackson 3 changes such as baseline version of JDK 17, it would be effective for consistency to implement following **in order** ....

- Change 1 : Replace `JUnit 4` with `JUnit 5` usage
    - also, make use of something like [DatabindTestUtil](https://github.com/FasterXML/jackson-databind/blob/2.19/src/test/java/com/fasterxml/jackson/databind/testutil/DatabindTestUtil.java) where needed (name to use maybe `JacksonTestUtil` or `ModuleTestUtil`
- Change 2 : Replace use of `src/test/java/.../failing` package with Jackson's new failing test management and moving tests to new `src/test/java/.../tofix` package

### Scope: target modules to apply

Note that modules to remove --or merge to other modules-- starting Jackson 3 will not be included.

## Status

### Completed

#### Completed, core

- [jackson-annotations](../../jackson-annotations)
   - Change 1 : https://github.com/FasterXML/jackson-annotations/issues/247
   - Change 2 : There are no failing tests
- [jackson-core](../../jackson-core)
   - Change 1 : https://github.com/FasterXML/jackson-core/pulls?q=is:pr+migrate+junit+
   - Change 2 : https://github.com/FasterXML/jackson-core/pull/1372
- [jackson-databind](../../jackson-databind)
   - Change 1 : https://github.com/FasterXML/jackson-databind/pulls?q=is:pr+migrate+junit+ search query), unfortunately didn't make umbrella issue
   - Change 2 : https://github.com/FasterXML/jackson-databind/pull/4696

#### Completed, data format modules

- [jackson-dataformats-binary](../../jackson-dataformats-binary): https://github.com/FasterXML/jackson-dataformats-binary/issues/547
- [jackson-dataformats-text](../../jackson-dataformats-text): https://github.com/FasterXML/jackson-dataformats-text/issues/523
- [jackson-dataformat-xml](../../jackson-dataformat-xml): https://github.com/FasterXML/jackson-dataformat-xml/issues/700

#### Completed, base modules

- [jackson-modules-base](../../jackson-modules-base): https://github.com/FasterXML/jackson-modules-base/issues/268
- [jackson-modules-java8](../../jackson-modules-java8): https://github.com/FasterXML/jackson-modules-java8/issues/339

#### Completed, data type modules

- [jackson-datatypes-collections](../../jackson-datatypes-collections): https://github.com/FasterXML/jackson-datatypes-collections/issues/174
- [jackson-datatypes-misc](../../jackson-datatypes-misc): https://github.com/FasterXML/jackson-datatypes-misc/issues/51
- [jackson-datatype-joda](../../jackson-datatype-joda): https://github.com/FasterXML/jackson-datatype-joda/issues/152

#### Completed, Providers

- [jackson-jaxrs-providers](https://github.com/FasterXML/jackson-jaxrs-providers/issues/208)

#### Completed, JVM Languages

- `jackson-module-kotlin`: converted earlier
- `jackson-module-scala` uses different testing framework, not applicable.

#### Completed, misc

- [jackson-jr](https://github.com/FasterXML/jackson-jr/pull/186)

### In-progress

#### In-progress, Providers
- [jackson-jakarta-rs-providers](https://github.com/FasterXML/jackson-jakarta-rs-providers/issues/45)
