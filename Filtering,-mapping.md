# Introduction
In this section we are going to cover the methods that are about filtering and mapping one or more sequences. Let's start out with this test data, so the people array is an array of objects that implement the Person interface:

```typescript
export interface Person {
  id: string;
  name: string;
  age: number;
  pets: string[];
}

export interface Car {
  id: string;
  licensePlate: string;
  ownerId: string;
}

const people: Person[] = [...];
const cars: Car[] = [...];
```

# Methods for filtering and mapping
## `Iterable<T>.distinct(equalityCheck?: EqualityCheck<T>): Iterable<T>`
The `distinct` method returns a sequence that only contains the distinct elements of the source sequence. By default the filtering uses the `===` operator to compare if two elements are equal, but an optionally a custom equality checking function can be specified.

### Example
```typescript
const numbers = [1, 1, 2, 3, 5, 5];
const result = numbers.distinct().toArray(); // [1, 2, 3, 5]
```

## `Iterable<T>.distinctBy<P>(selector: Selector<T, P>, equalityCheck?: EqualityCheck<P>): Iterable<T>`
The `distinctBy` method retuns a sequence that only contains elements of the original sequence, where the value selected by the selector is distinct for each element. By default the filtering uses the `===` operator to compare if two selected values are equal, but an optionally a custom equality checking function can be specified.

### Example
In this example we filter out the duplicate persons in the people array by their id.
```typescript
const result = people.distinctBy(person => person.id);
```

## `Iterable<T>.groupBy<K>(keySelector: Selector<T, K>, equalityCheck?: EqualityCheck<K>): Iterable<Grouping<K, T>>`
The `groupBy` method groups the elements of the sequence into groups where the value selected by the `keySelector` function is equal for each element. By default the grouping uses the `===` operator to compare if two selected values are equal, but an optionally a custom equality checking function can be specified.

### Example
In this example we group the people by their age, and iterate over the result groups, and each element of the groups.
```typescript
for (const group of people.groupBy(person => person.age)) {
  console.log(`${group.key} olds:`);
  for (const person of group) {
    console.log(person.name);
  }
}
```

## `Iterable<T>.select<R>(selector: Selector<T, R>): Iterable<R>`
The `select` method is equivalent to the `Array.map` method in terms of results (but it is evaluated lazily). It returns a sequence that contains the mapped value by the `selector` for each element.

### Example
In this example we want to get the names of the people.
```typescript
const result = people.select(person => person.name); // Iterable<string>
```

## `Iterable<T>.selectMany<C, R = C>(collectionSelector: Selector<T, Iterable<C>>, selector?: BiSelector<T, C, R>): Iterable<R>`
The `selectMany` method is used to flatten deep object hierarchies. The `collectionSelector` selects a sequence for each element of the original sequence. By default the method retuns a sequence that contains the elements of the selected sequences. Optionally a result `selector` can be used to map the elements of the result sequence.

### Example
In the first example we want to get all the pets.
In the second example we want to get all the pets with their owner's names.
```typescript
const pets = people.selectMany(person => person.pets); // Iterable<string> containing all the pets of all the people

const ownerNamesWithPets = people.selectMany(
  person => person.pets,
  (person, pet) => ({ ownerName: person.name, pet })
); // Iterable<{ownerName: string; pet: string;}>
```

## `Iterable<T>.where(predicate: Predicate<T>): Iterable<T>`
The `where` method returns a sequenc that contains the elements of the source sequence that match the given predicate.

### Example
In this example we want to get the people who have at least 5 pets.
```typescript
const result = people.where(person => person.pets.length >= 5);
```