# Introduction
In this part we are going to cover the methods that are about ordering the elements in our sequence. Let's start out with this test data, so the `people` array is an array of objects that implement the `Person` interface:

```typescript
export interface Person {
  name: string;
  age: number;
  pets: string[];
}

const people: Person[] = [...];
```

# Methods for ordering
## `Iterable<T>.backwards(): Iterable<T>`
The `reverse` method returns a sequence that contain the elements of the source sequence in a reverse order.

### Example
```typescript
const result = [1, 2, 3, 4].backwards().toArray(); // [4, 3, 2, 1]
```

## `Iterable<T>.orderBy<P>(selector: Selector<T, P>, comparator?: Comparator<P>): OrderedIterable<T>`
The `orderBy` method orders the elements of the source sequence by the selected values ascending. Optionally a comparator can be passed as an argument that implements the comparison logic. The method returns an `OrderedIterable<T>`, which lets you define additional orderings for your ordered sequence.

The ordering does not execute immediately. The `OrderedIterable<T>` is ordered every time its values are enumerated. The ordering uses the QuickSort method as an implementation, to provide fast and stable sorting mechanism.

### Example
```typescript
const result = [3, 2, 4, 1].orderBy(x => x).toArray(); // [1, 2, 3, 4]
const result2 = people.orderBy(person => person.age); // OrderedIterable<Person>, containing the people ordered by their ages
```

## `Iterable<T>.orderByDescending<P>(selector: Selector<T, P>, comparator?: Comparator<P>): OrderedIterable<T>`
The `orderByDescending` method orders the elements of the source sequence by the selected values descending. Optionally a comparator can be passed as an argument that implements the comparison logic. The method returns an `OrderedIterable<T>`, which lets you define additional orderings for your ordered sequence.

The ordering does not execute immediately. The `OrderedIterable<T>` is ordered every time its values are enumerated. The ordering uses the QuickSort method as an implementation, to provide fast and stable sorting mechanism.

### Example
```typescript
const result = [3, 2, 4, 1].orderByDescending(x => x).toArray(); // [4, 3, 2, 1]
const result2 = people.orderByDescending(person => person.name); // OrderedIterable<Person>, containing the people ordered by their names descending
```

## `OrderedIterable<T>.thenBy<P>(selector: Selector<T, P>, comparator?: Comparator<P>): OrderedIterable<T>`
The `thenBy` method adds an ascending ordering by selected values to an `OrderedIterable<T>`. Each ordering added by `thenBy` will keep up the order created by the previously defined `orderBy` and `thenBy` calls. Optionally a comparator can be passed as an argument that implements the comparison logic. The method returns an `OrderedIterable<T>`, which lets you define additional orderings for your ordered sequence.

The ordering does not execute immediately. The `OrderedIterable<T>` is ordered every time its values are enumerated. The ordering uses the QuickSort method as an implementation, to provide fast and stable sorting mechanism.

### Example
In the following example, we want to order the people in the sequence first by their age. Then for each age group, we want the people to be ordered by their names. If there are multiple people with the same name and age, they should be ordered by the amount of pets they have.
```typescript
const result = people.orderBy(person => person.age)
  .thenBy(person => person.name)
  .thenBy(person => person.pets.length); // OrderedIterable<Person>, the ordering triggers on enumeration
```

## `OrderedIterable<T>.thenByDescending<P>(selector: Selector<T, P>, comparator?: Comparator<P>): OrderedIterable<T>`
The `thenByDescening` method adds a descending ordering by selected values to an `OrderedIterable<T>`. Each ordering added by `thenByDescending` will keep up the order created by the previously defined `orderBy` and `thenBy` calls. Optionally a comparator can be passed as an argument that implements the comparison logic. The method returns an `OrderedIterable<T>`, which lets you define additional orderings for your ordered sequence.

The ordering does not execute immediately. The `OrderedIterable<T>` is ordered every time its values are enumerated. The ordering uses the QuickSort method as an implementation, to provide fast and stable sorting mechanism.

### Example
In the following example, we want to order the people by their ages ascending, then for the people who have equal age, we want to order them by their names descending.
```typescript
const result = people.orderBy(person => person.age)
  .thenByDescending(person => person.name); // OrderedIterable<Person>, the ordering triggers on enumeration
```