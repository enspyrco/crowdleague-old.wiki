# Things I keep having to look up 

#### How do I modify an existing item in a collection?

Using extension methods: 
https://github.com/google/built_collection.dart/issues/83


## Resources:

- [Dart’s built_value for Serialization - Dart - Medium](https://medium.com/dartlang/darts-built-value-for-serialization-f5db9d0f4159) 
- [Building a Chat App in Dart - Dart - Medium](https://medium.com/dartlang/building-a-chat-app-in-dart-815fcd0e5a31) 
- [Dart’s built_collection for Immutable Collections - Dart - Medium](https://medium.com/dartlang/darts-built-collection-for-immutable-collections-db662f705eff) 
- [Dart’s built_value for Immutable Object Models - Dart - Medium](https://medium.com/dartlang/darts-built-value-for-immutable-object-models-83e2497922d4) 
- Jun 2017 [Moving Fast with Dart Immutable Values - Dart - Medium](https://medium.com/dartlang/moving-fast-with-dart-immutable-values-1e717925fafb)

## Serialisation 

[Using StandardJsonPlugin with built_value for Flutter | Efthymis](https://efthymis.com/using-standardjsonplugin-with-built_value-for-flutter/)
- fixing '_InternalLinkedHashMap<String, dynamic>' is not a subtype of type 'Iterable<dynamic>' in type cast

### Questions 
- why do we have to add all classes to serializers.dart? 

### Resources 

- [Creating Custom built_value Serializers with BuiltValueSerializer](https://medium.com/flutter-community/creating-custom-built-value-serializers-with-builtvalueserializer-46a52c75d4c5)

## Enums 

Example Code: 

[built_value.dart/enums.dart at master · google/built_value.dart](https://github.com/google/built_value.dart/blob/master/example/lib/enums.dart) 

Enums currently don't support indexing, see:

[EnumClass should use List instead of Set. · Issue #693 · google/built_value.dart](https://github.com/google/built_value.dart/issues/693)

I have been adding a map and a getter myself, the main weakness of this approach is having to also add to the map any new enum item. 

## Collections 

[google/built_collection.dart: Immutable Dart collections via the builder pattern.](https://github.com/google/built_collection.dart)

## Updating a built_value object 

- how can we update an object from an action with some null fields? 

Each built_value object has a [rebuild](https://github.com/google/built_value.dart/blob/master/built_value/lib/built_value.dart#L19) method 
- takes a function `updates` (that takes a builder) and:
  - calls `toBuilder()` to get the builder equivalent of `this`
  - calls `update(updates)` on the builder
  - calls `build()` to get the built equivalent 
- the result is the same as this instance but with [updates] applied


Each builder has an [update](https://github.com/google/built_value.dart/blob/master/built_value/lib/built_value.dart#L44) method 
- takes a function `updates` (that takes a builder) 
- calls the function on itself: `if (updates != null) updates(this);`

Each builder has a [replace](https://github.com/google/built_value.dart/blob/master/built_value/lib/built_value.dart#L39) method 
- replaces the value in the builder with a new one

