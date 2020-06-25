# Introduction
In this section we are covering the types defined in the library.

# Functions

## `Predicate<T>`
By its definition `Predicate<T>` is a function that accepts an element of type `T`, and returns a `boolean` value. It is used in cases, such as filtering, where the predicate function decides whether an element should be included to the result sequence.

## `BiPredicate<T, O>`
`BiPredicate<T, O>` is very similar to `Predicate<T>`, but it accepts 2 elements instead of one. The elements can be of different type. It is used mostly in joining conditions, where the element types of the sequences may differ.

## `Selector<T, R>`
By definition a `Selector<T, R>` is a function that accepts an element of type `T`, and returns an element of type `R`. It is used mostly when a mapping of elements is required. Also, `Predicate<T>` is just a special `Selector` that accepts an element of type `T`, and maps it to a `boolean`. 

## `BiSelector<T, O, R>`
`BiSelector<T, O, R>` is very similar to `Selector<T, R>`, but it accepts 2 elements instead of one. The elements can be of different type. It is used mostly in joining, where the element types of sequences may differ, and the elements are needed to be mapped tho a third type.

## `EqualityCheck<T>`
`EqualityCheck<T>` is a function that accepts 2 parameters of type `T` and decides whether the 2 parameters are equal.

## `Comparator<T>`
By definition a `Comaparator<T>` is a function that accepts 2 parameters os type `T` and decides whether the left parameter is less than, equal to, or greater than the right one.

The method returns a `number` symbolizing the relation between the values. If the left element is less than the right one, a negative value should be returned. If they are equal, 0 should be returned. If the right element is less than the left one, a positive value should be returned.

# Grouping

## `Grouping<K, V>`
A `Grouping<K, V>` represents a grouped sequence of elements by a key of type `K`. The `Grouping<K, V>` itself extends the `Iterable<V>` base class, which means it can be iterated. If you iterate over a `Grouping<K, V>` you will get the elements that belong to that group.

### Properties
 - `key: K` - The concrete value of the key by which the elements were grouped.

# Iterables

## `Iterable<T>`
Exposes an `IterableIterator<T>` which can be used to iterate over the elements of the `Iterable<T>`.

### Methods
 - `abstract [Symbol.iterator](): IterableIterator<T>` - Defines an abstract way to iterate over the elements of the implementer's elements