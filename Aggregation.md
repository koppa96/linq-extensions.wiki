# Introduction
In this section we are going to cover the methods that are about calculating an aggregated value from the sequence. Let's start out with this test data, so the people array is an array of objects that implement the `Person` interface:
```typescript
export interface Person {
  name: string;
  age: number;
  pets: string[];
}

const people: Person[] = [...];
```

# Methods for aggregating
## `Iterable<T>.aggregate<A>(seed: A, accumulator: BiSelector<A, T, A>): A`
The `aggregate` method is used for calculating a basic aggregated value from the sequence. The aggregated value is first initialized with the `seed` value, then for each element in the sequence the `accumulator` function is called with the current value of the accumulated value, and the element. This function must return a new accumulated value based on those parameters. After the accumulator function has been invoked for each element of the sequence, the accumulated value is returned as a result.

It works basically like the `reduce` method of `Array` except it is evaluated lazily, right when you enumerate your sequence.

### Example
In this example we want to place the names of all people into one `string` separated by commas.
```typescript
const result = people.aggregate('', (accumulate, person) => accumulate + person.name + ',');
```

## `Iterable<T>.average(): number`
The `average` method returns the average of the numbers in the sequence if the sequence only consists of numbers. If there are elements in the sequence that are not numbers, a runtime error is thrown.

### Example
```typescript
const numbers = [1, 2, 3, 4, 5];
const result = numbers.average(); // 3
```

## `Iterable<T>.averageOf(selector: Selector<T, number>): number`
The `averageOf` method calculates the average of each value that is selected for each element by the given `selector` method.

### Example
In this example we want to get the average age of the people in the people array.
```typescript
const result = people.averageOf(person => person.age);
```

## `Iterable<T>.count(predicate?: Predicate<T>): number`
The `count` method calculates how many elements in the sequence match the given `predicate` function. If no `predicate` function is given, it returns the count of all the elements in the sequence.

### Example
In this example we want to check how many people are older than 30 years.
```typescript
const result = people.count(person => person.age > 30);
```

## `Iterable<T>.max(comparator?: Comparator<T>): T`
The `max` method gets the greatest element of the sequence. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method.

### Example
```typescript
const numbers = [1, 2, 3, 4, 5];
const result = numbers.max(); // 5
```

## `Iterable<T>.maxBy<P>(selector: Selector<T, P>, comparator?: Comparator<P>): T`
The `maxBy` method returns the element which has the maximum of the values selected by the `selector` function. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method.

### Example
In this example we want to get the oldest person.
```typescript
const result = people.maxBy(person => person.age);
```

## `Iterable<T>.maxOf<P>(selector: Selector<T, P>, comparator?: Comparator<P>): P`
The `maxOf` method returns the maximum of the values selected by the `selector` function. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method. The difference between `maxOf` and `maxBy` is that this method returns the value of the selected property, instead of the element that has it.

### Example
In this example we want to get the age of the oldest person.
```typescript
const result = people.maxOf(person => person.age);
```

## `Iterable<T>.min(comparator?: Comparator<T>): T`
The `min` method gets the smallest element of the sequence. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method.

### Example
```typescript
const numbers = [1, 2, 3, 4, 5];
const result = numbers.min(); // 1
```

## `Iterable<T>.minBy<P>(selector: Selector<T, P>, comparator?: Comparator<P>): T`
The `minBy` method returns the element which has the minimum of the values selected by the `selector` function. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method.

### Example
In this example we want to get the youngest person.
```typescript
const result = people.minBy(person => person.age);
```

## `Iterable<T>.minOf<P>(selector: Selector<T, P>, comparator?: Comparator<P>): P`
The `minOf` method returns the maximum of the values selected by the `selector` function. The comparison by default is done by the default comparator, but optionally you can specify a `comparator` function for the method. The difference between `minOf` and `minBy` is that this method returns the value of the selected property, instead of the element that has it.

### Example
In this example we want to get the age of the youngest person.
```typescript
const result = people.minOf(person => person.age);
```

## `Iterable<T>.sum(): number`
The `sum` method returns the sum of the numbers in the sequence if the sequence only consists of numbers. If there are elements in the sequence that are not numbers, a runtime error is thrown.

### Example
```typescript
const numbers = [1, 2, 3, 4, 5];
const result = numbers.sum(); // 15
```

## `Iterable<T>.sumOf(selector: Selector<T, number>): number`
The `sumOf` method calculates the sum of each value that is selected for each element by the given `selector` method.

### Example
In this example we want to calculate how many pets the people have.
```typescript
const result = people.sumOf(x => x.pets.length);
```