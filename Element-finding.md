# Introduction
In this part we are going to cover the methods in the library for finding a specific element in the sequence. Let's start out with this test data, so the people array is an array of objects that implement the `Person` interface:

```typescript
export interface Person {
  name: string;
  age: number;
  pets: string[];
}

const people: Person[] = [...];
const empty: Person[] = [];
```

# Methods for finding elements
## `Iterable<T>.elementAt(index: number): T`
The `elementAt` method returns the element in the sequence in a specific position. It throws an `Error` if the `index` is negative, or is larger than the amount of elements in the sequence.

This method gets the element with a specific index by iterating over to the element from the beginning of the sequence **so it is not very efficient**. If you need to find one element at a specific index, it's good, but if you need to access multiple elements by index, use the `toArray()` method to convert your sequence into an `Array`.

### Example
```typescript
const result = people.elementAt(3); // The 4th person
```

## `Iterable<T>.first(predicate?: Predicate<T>): T`
The `first` method returns the first element that matches the given `predicate` in the sequence. If no `predicate` is specified, it returns the first element in the sequence. If there are no elements that match the given `predicate`, or no elements in the sequence, it throws an `Error`.

### Example
In this example we want to get the first person whose name starts with the letter S.
```typescript
const result = people.first(x => x.name.startsWith('S')); // Person

const result2 = empty.first(); // throws an Error because the sequence contains no elements
```

## `Iterable<T>.firstOrNull(predicate?: Predicate<T>): T | null`
The `firstOrNull` method does the same as the `first` method, but instead of throwing an error, when no elements match the predicate, or no elements are in the sequence, it returns `null`.

### Example
```typescript
const result = empty.firstOrNull(); // null
```

## `Iterable<T>.last(predicate?: Predicate<T>): T`
The `last` method returns the last element in the sequence that matches the given `predicate`. If no `predicate` is given, it returns the last element in the sequence. If no element matches the predicate or there are no elements in the sequence, it throws an `Error`.

### Example
In this example we want to get the last person who is younger than 30 years.
```typescript
const result = people.last(x => x.age < 30); // Person

const result2 = empty.last(); // throws an Error
```

## `Iterable<T>.lastOrNull(predicate?: Predicate<T>): T | null`
The `lastOrNull` method does the same as the `last` method, but instead of throwing an error, when no elements match the predicate or no elements are in the sequence, it returns `null`.

### Example
```typescript
const result = empty.lastOrNull(); // null
```

## `Iterable<T>.single(predicate?: Predicate<T>): T`
The `single` method returns the only element in the sequence that matches the given `predicate`. If no `predicate` is specified, it returns the only element in the sequence. If more than one elements match the predicate, or no elements match it, it throws an `Error`. If no predicate is given, and the sequence contains no elements, or contains more than one element, it also throws an `Error`.

### Example
We want to get the only person that has 5 pets.
```typescript
const result = people.single(x => x.pets.length === 5); // Person, or error is thrown if more than one matches

const result2 = empty.single(); // throws an Error, because no elements match
```

## `Iterable<T>.singleOrNull(predicate?: Predicate<T>): T | null`
The `singleOrNull` method does the same as the `single` method, but instead of throwing an error, when no elements match the predicate, or there are no elements, it returns `null`. It still throws an error if more than one elements match the `predicate`.

### Example
```typescript
const result = empty.single(); // null
```