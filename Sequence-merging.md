# Introduction
In this part we are going to cover the methods in the library for merging 2 sequences with each other. Let's start out with this test data, so the `people` array is an array of objects that implement the `Person` interface, and the `cars` array is an array of objects that implement the `Car` interface. They can be viewed as 2 data sets returned from a database query.

```typescript
export interface Person {
  id: string;
  name: string;
  age: number;
}

export interface Car {
  id: string;
  licensePlate: string;
  power: number;
  ownerId: string;
}

const people: Person[] = [...];
const cars: Car[] = [...];
```

# Methods for sequence merging

## `Iterable<T>.append(element: T): Iterable<T>`
The `append` method returns a sequence that contains the elements of the source sequence and the `element` appended to the end.

### Example
```typescript
const result = [1, 2, 3].append(4).toArray(); // [1, 2, 3, 4]
```

## `Iterable<T>.appendMany(iterable: Iterable<T>): Iterable<T>`
The `appendMany` method returns a sequence that contains the elements of the source sequence, and after that the elements of the sequence given as a parameter.

### Example
```typescript
const result = [1, 2, 3].appendMany([4, 5, 6]).toArray(); // [1, 2, 3, 4, 5, 6]
```

## `Iterable<T>.innerJoin<O, R>(otherIterable: Iterable<O>, condition: BiPredicate<T, O>, selector: BiSelector<T, O, R>): Iterable<R>`
The `innerJoin` method performs an operation like SQL's INNER JOIN. It joins elements of 2 sequences that match the given join `condition`, into an element defined by the `selector`.

### Example
In this example we want to get the owner names and their car's license plates.
```typescript
const result = people.innerJoin(
  cars,
  (person, car) => person.id === car.ownerId,
  (person, car) => ({ owner: person.name, licensePlate: car.licensePlate })
); // Iterable<{ owner: string; licensePlate: string; }>
```

## `Iterable<T>.intersect(otherIterable: Iterable<T>, equalityCheck?: EqualityCheck<T>): Iterable<T>`
The `intersect` method creates a sequence that contains the intersection of the elements of the source sequence and the other sequence.

### Example
```typescript
const array1 = [1, 2, 3, 4];
const array2 = [3, 4, 5, 6];
const result = array1.intersect(array2).toArray(); // [1, 2, 3, 4, 5, 6]
```