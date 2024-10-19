# How the library works

## Metadata
This library makes heavy use of reflection. In order to achieve high performance, utilizing metadata about various data objects is critical. Metadata can be thought of as a tree-like structure. The root metadata object is of the type `UniqueDataMetadata`. This holds information about a specific type of `UniqueData`. From there, each `SharedValue` and `SharedCollection` of the specific `UniqueData` type has its own metadata.

### Metadata extraction
Metadata 

## Core concepts
- 