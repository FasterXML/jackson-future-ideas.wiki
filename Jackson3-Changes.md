# Proposed Jackson 3.0 API changes

## API Entities to deprecate/remove/embed

* `ContextualSerializer` / `ContextualDeserializer, `ResolvableSerializer` / `ResolvableDeserializer`
    * just embed as part of `JsonSerializer` / `JsonDeserializer`, with no-op implementation

## Features to Remove

### Jackson-core: Format Auto-Detection

