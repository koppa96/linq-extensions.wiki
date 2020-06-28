# Introduction
In this part we are covering methods that are about checking a specific condition on all the elements of the sequence.

# Methods for condition checking
## `Iterable<T>.any(predicate: Predicate<T>): boolean`
The `any` method checks whether there are any elements in the sequence that match the given predicate.

### Example
```typescript
const result = [1, 2, 3, 4].any(x => x < 1); // false
```

## `Iterable<T>.all(predicate: Predicate<T>): boolean`
The `all` method checks whether all the elements in the sequence match the given predicate.

### Example
```typescript
const result = [1, 2, 3, 4].all(x => x < 5); // true
```

## `Iterable<T>.sequenceEqual(sequence: Iterable<T>, equalityCheck?: EqualityCheck<T>): boolean`
The `sequenceEqual` method checks if the source sequence is equal to the `sequence` given as a parameter by checking each elements of the sequences. The elements of the sequences must be in the same order, in order to be considered equal. Optionally an equality check method can be specified for that purpose.

### Example
```typescript
const result = [1, 2, 3].sequenceEqual([1, 2, 3]); // true
const result = [1, 2, 3].sequenceEqual([3, 2, 1]); // false
```