(Back to [JSTEP](JSTEP) page)

# New `DataTypeFeature` configuration options (Jackson 2.x)

Related change issues: [JSTEP-3](JSTEP-3) contains/-ed aspects of `JsonNodeFeature`

## Author

Tatu Saloranta (@cowtowncoder)

## Version history

* 2022-01-16: The first draft version

## Background

Over time, various `XxxFeature` on/off options have proven useful and popular with developers:

* `JsonParser.Feature` / `JsonGenerator.Feature` / `JsonFactory.Feature` (and newer `StreamReadFeature` / `StreamWriteFeature` as well as format-specific variants like `JsonReadFeature` / `JsonWriteFeature`) for Streaming API
* `MapperFeature` / `SerializationFeature` / `DeserializationFeature` for databind

They are, however, quite generic

