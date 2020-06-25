# Introduction
In this part we learn about how we can enumerate the elements of our Iterables and get them as a builtin collection. Enumeration is a process, where the elements of a sequence are evaluated. Iterating over a sequence causes its elements to be enumerated. Enumeration can be costly sometimes, so if you want to iterate over the elements of a sequence multiple times, it is recommended to use one of the methods below to convert the Iterable to a default collection. This way the elements of the sequence are only going to be enumerated once (when you call these methods).

# Methods for enumeration

## `Iterable<T>.toArray(): T[]`
The `toArray` method enumerates the elements of the sequence and returns them in an `Array`.

### Example
```typescript
const someIterable: Iterable<number>;
const array = someIterable.toArray(); // A number[] containing the elements of the source sequence
```

## `Iterable<T>.toMap<K, V>(keySelector: Selector<T, K>, valueSelector: Selector<T, V>): Map<K, V>`
The `toMap` method enumerates the elements of the sequence and returns them in a Map. The keys of the map will be the values selected by the `keySelector` function, and the values of the map will be the values selected by the `valueSelector`.

### Example
In this example we are going to put the elements of the people array into a map where the key is the name of the person, and the value is the count of the pets the person owns.
```typescript
export interface Person {
  name: string;
  pets: string[];
}

const people: Person[] = [...];

const result = people.toMap(person => person.name, person => pets.length); // Map<string, number>
```

## `Iterable<T>.toSet(): Set<T>`
The `toSet` method enumerates the elements of the sequence and returns them in a Set. Note that this is going to result in the filtering of the duplicate elements.

### Example
```typescript
const numbers = [1, 2, 3 4, 5, 5];
const result = numbers.toSet(); // A Set<number> containing the numbers but the last 5, since it is a duplicate
```