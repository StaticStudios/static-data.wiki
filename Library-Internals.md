# How the library works

## Core concepts
- Address
- Top level table

## Metadata
This library makes heavy use of reflection. In order to achieve high performance, utilizing metadata about various data objects is critical. Metadata can be thought of as a tree-like structure. The root metadata object is of the type `UniqueDataMetadata`. This holds information about a specific type of `UniqueData`. From there, each `SharedValue` and `SharedCollection` of the specific `UniqueData` type has its own metadata.

### Metadata extraction
Metadata extraction begins whenever a new `DataProvider<T>` is registered via `DataManager#registerDataProvider(DataProvider<T>)`. Note that metadata about data providers doesn't exist as it isn't needed. `UniqueDataMetadata` is extracted for the `T` class. Note that `T extends UniqueData`.

In order to extract metadata about fields, a dummy instance of `T` is created. This is why an empty constructor is required. Using this dummy instance, metadata about `SharedValue`s and `SharedCollection`s is extracted recursively for each super class. Each super class has its `@Table` annotation taken into account so that the actual address of the `SharedValue`s and `SharedCollection`s can be later obtained.

`UniqueData` objects are not tied to a single table, but each one must have at least one table. This is called the *top level table*. The top level table is defined by the `@Table` annotation on the last level of inheritance for a `UniqueData` type. Consider the following example:
```java
@Table("public.c")
class C extends B {
    ...
}

class B extands A {
    ...
}
@Table("public.a")
class A extands UniqueData {
    ...
}
```

Any values defined in class B and C will reside in the top level table (`public.c`), whereas values in class A will reside in `public.a`. If an `@Table` annotation is missing, we reuse the child class's table.

## Messaging integration
