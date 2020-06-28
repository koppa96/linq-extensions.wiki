# Introduction
In this part we are going to cover the methods of the library that are about skipping some elements in the sequence, or taking some.

# Methods for skipping and taking

## `Iterable<T>.skip(count: number): Iterable<T>`
The `skip` method returns a sequence without the first `count` elements of the source sequence. If the `count` is more than the amount of elements in the source sequence, it returns an empty sequence.

### Example
```typescript
const result = [1, 2, 3, 4].skip(2).toArray(); // [3, 4]
```

## `Iterable<T>.skipLast(count: number): Iterable<T>`
The `skipLast` method returns a sequence without the last `count` elements of the source sequence. If the `count` is more than the amount of elements in the source sequence, it returns an empty sequence.

### Example
```typescript
const result = [1, 2, 3, 4].skipLast(2).toArray(); // [1, 2]
```

## `Iterable<T>.skipWhile(predicate: Predicate<T>): Iterable<T>`
The `skipWhile` method returns a sequence, where the elements of the source sequence are missed out until one element is found that doesn't satisfy the given `predicate`.

### Example
```typescript
const result = [1, 2, 3, 1, 2].skipWhile(x => x < 3).toArray(); // [3, 1, 2]
```

## `Iterable<T>.take(count: number): Iterable<T>`
The `take` method returns a sequence with the first `count` elements of the source sequence. If the `count` is larger than the amount of elements in the sequence, it returns all elements in the sequence.

### Example
```typescript
const result = [1, 2, 3, 4].take(3).toArray(); // [1, 2, 3]
```

## `Iterable<T>.takeLast(count: number): Iterable<T>`
The `takeLast` method returns a sequence with the last `count` elements of the source sequence. If the `count` is larger than the amount of elements in the sequence, it returns all elements in the sequence.

### Example
```typescript
const result = [1, 2, 3, 4].takeLast(2).toArray(); // [3, 4]
```

## `Iterable<T>.takeWhile(predicate: Predicate<T>): Iterable<T>`
The `takeWhile` method returns a sequence that contains all the elements from the source sequence until the first element that doesn't match the given `predicate`.

### Example
```typescript
const result = [1, 2, 3, 1, 2].takeWhile(x => x < 3).toArray(); // [1, 2]
```