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
  ownerId: string;
}

const people: Person[] = [
  {
    id: 'p1',
    name: 'Bob',
    age: 35
  },
  {
    id: 'p2',
    name: 'Alice',
    age: 28
  }
];

const cars: Car[] = [
  {
    id: 'c1',
    licensePlate: 'ASD123',
    ownerId: 'p1'
  },
  {
    id: 'c3',
    licensePlate: 'ASD456',
    ownerId: 'p3'
  }
];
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
).toArray(); // [{ owner: 'Bob', licensePlate: 'ASD123' }]
```

## `Iterable<T>.intersect(otherIterable: Iterable<T>, equalityCheck?: EqualityCheck<T>): Iterable<T>`
The `intersect` method creates a sequence that contains the intersection of the elements of the source sequence and the other sequence, meaning that it only contains the elements that are present in both sequences. The result sequence doesn't contain duplicates. Optionally an equality checking function can be specified for comparing 2 elements.

### Example
```typescript
const array1 = [1, 2, 3, 4];
const array2 = [3, 4, 5, 6];
const result = array1.intersect(array2).toArray(); // [3, 4]
```

## `Iterable<T>.leftJoin<O, R>(otherIterable: Iterable<O>, condition: BiPredicate<T, O>, selector: BiSelector<T, O | null, R>): Iterable<R>`
The `leftJoin` method performs an operation like SQL's LEFT JOIN. It joins elements of 2 sequences that match the given join `condition`. If an element in the source sequence has no elements to be joined with, it will be joined with `null`, hence the join result `selector` must accept `null` as well as an element of type `O`.

### Example
```typescript
const result = people.leftJoin(
  cars,
  (person, car) => person.id === car.ownerId,
  (person, car) => ({ owner: person.name, licensePlate: car?.licensePlate })
).toArray(); // [{ owner: 'Bob', licensePlate: 'ASD123' }, { owner: 'Alice', licensePlate: undefined }]
```

## `Iterable<T>.outerJoin<O, R>(otherIterable: Iterable<O>, condition: BiPredicate<T, O>, selector: BiSelector<T | null, O | null, R>): Iterable<R>`
The `outerJoin` method performs a special kind of joining sequences. It joins elements if they match the join condition. It works like left join in a way that it joins `null` to the elements in the source sequence that have no elements to be joined with from the other sequence. It also works like right join, meaning that it will join `null` to the elements of the other sequence which have no element in the source sequence to be joined with.

### Example
```typescript
const result = people.outerJoin(
  cars,
  (person, car) => person.id === car.ownerId,
  (person, car) => ({ owner: person?.name, licensePlate: car?.licensePlate })
).toArray(); // [{ owner: 'Bob', licensePlate: 'ASD123' }, { owner: 'Alice', licensePlate: undefined }, { owner: undefined, licensePlate: 'ASD456' }]
```

## `Iterable<T>.prepend(element: T): Iterable<T>`
The `prepend` method creates a sequence that starts with the given `element` continued by the elements of the source sequence.

### Example
```typescript
const result = [1, 2, 3].prepend(0).toArray(); // [0, 1, 2, 3]
```

## `Iterable<T>.prependMany(iterable: Iterable<T>): Iterable<T>`
The `prepend` method creates a sequence that starts with the elements of the given `iterable` followed by the elements of the source sequence.

### Example
```typescript
const result = [3, 4].prepend([1, 2]).toArray(); // [1, 2, 3, 4]
```

## `Iterable<T>.rightJoin<O, R>(otherIterable: Iterable<O>, condition: BiPredicate<T, O>, selector: BiSelector<T | null, O, R>): Iterable<R>`
The `rightJoin` method performs an operation like SQL's RIGHT JOIN. It joins elements of 2 sequences that match the given join `condition`. If an element in the other sequence has no elements to be joined with, it will be joined with `null`, hence the join result `selector` must accept `null` as well as an element of type `T`.

### Example
```typescript
const result = people.rightJoin(
  cars,
  (person, car) => person.id === car.ownerId,
  (person, car) => ({ owner: person?.name, licensePlate: car.licensePlate })
).toArray(); // [{ owner: 'Bob', licensePlate: 'ASD123' }, { owner: undefined, licensePlate: 'ASD456' }]
```

## `Iterable<T>.union(otherIterable: Iterable<T>, equalityCheck?: EqualityCheck<T>): Iterable<T>`
The `union` method returns a sequence containing the union of the elements of the source sequence and the other sequence. The union contains each element once. Optionally an equality check function can be given as parameter for checking the uniqueness of an element.

### Example
```typescript
const result = [1, 2, 3].union([3, 4, 5]).toArray(); // [1, 2, 3, 4, 5]
```