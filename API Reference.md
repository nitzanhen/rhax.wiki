## filter.object
> source: [core/filter.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/filter.ts)

```ts
function filter.object<O extends object>(obj: O, predicate: ObjectPredicate<keyof O, ValueOf<O>>) => O
```

Filters a record by a given predicate.

The result is another record, whose entries are the key-value pairs for which the predicate returned `true`.

| Param | Description |
| --- | --- |
| obj | the object to filter. |
| predicate | the predicate to filter by. |

```ts
function filter.object<K extends ObjectKey, V>(predicate: ObjectPredicate<K, V>) => <O extends Record<K, V>>(obj: O) => O
```

Curried variant of `filter.object()`.


## map.object
> source: [core/map.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/map.ts)

```ts
function map.object<O extends object, W>(obj: O, mapper: ObjectMapper<keyof O, ValueOf<O>, W>) => Record<keyof O, W>
```

Maps an object's values using a given mapper.

The result is another record, with the same keys, whose values are determined by `mapper`.
That is, for a record `obj`, `map(obj, mappper)` is another record, and for each entry `k: v` in `obj`,
it will have an entry `k: w` with `w = mapper(v, k)`.

| Param | Description |
| --- | --- |
| obj | the object to transform. |
| mapper | the function to map with. |

```ts
function map.object<K extends ObjectKey, V, W>(mapper: ObjectMapper<K, V, W>) => <O extends Record<K, V>>(obj: O) => Record<keyof O, W>
```

Curried variant of `map.object()`.


## reduce.object
> source: [core/reduce.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/reduce.ts)

```ts
function reduce.object<O extends Object, A>(obj: O, reducer: ObjectReducer<keyof O, ValueOf<O>, A>, initialValue: A) => A
```

Aggregates a record using a given reducer, starting with a given initial value.

Similar to `Array.prototype.reduce`, this function initializes an accumulator `acc`, initialized to be
the passed `initialValue`. Then, it iterates over the fields of the given record `obj`, and for each entry `k: v`, it
"reduces" it into `acc` by setting `acc = reducer(acc, v, k)`.

Unlike `Array.prototype.reduce`, here the `initialValue` is a *required* argument, as its type is required
for `reduce.object`'s typing, and also to avoid the edge case of trying to reduce an empty collection with no initial value
(in `Array.prototype.reduce`, for example, this causes a TypeError to be thrown).

| Param | Description |
| --- | --- |
| obj | the record to aggregate. |
| reducer | the reducer to aggregate with. |
| initialValue | the value to start from. |

```ts
function reduce.object<K extends ObjectKey, V, A>(reducer: ObjectReducer<K, V, A>, initialValue: A) => <O extends Record<K, V>>(obj: O) => A
```

Curried variant of `reduce.object`.


## clamp
> source: [number/clamp.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/clamp.ts)

```ts
function clamp(x: number, interval: [min: number, max: number]) => number
```

Ensures that a number is within a given interval.

If a number `x` is not contained in a given interval `[min, max]`,
`clamp` returns the closest bound (`min` if `x` < `min`, `max` if `max` < `x`)

```ts
function clamp(interval: [min: number, max: number]) => (x: number) => number
```

Curried variant of `clamp`.


## entries
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function entries<O extends object>(obj: O) => EntryOf<O>[]
```

Typed wrapper for `Object.entries()`.

| Param | Description |
| --- | --- |
| obj | object to get the entries of. |


## filter
> source: [core/filter.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/filter.ts)

```ts
function filter<E>(arr: E[], predicate: ArrayPredicate<E>) => E[]
```

Filters an array using a given predicate.

Like `Array.prototype.filter()`, the result is another record, whose entries are the key-value pairs for which the predicate returned `true`.

| Param | Description |
| --- | --- |
| arr | the array to filter. |
| predicate | the predicate to filter by. |

```ts
function filter<E>(predicate: ArrayPredicate<E>) => (arr: E[]) => E[]
```

Curried variant of `filter`


## groupBy
> source: [core/groupBy.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/groupBy.ts)

```ts
function groupBy<E, T extends ObjectKey>(arr: E[], tagger: ArrayTagger<E, T>, initialGroups: Record<T, E[]>) => Record<T, E[]>
```

Groups the elements of an array.

`groupBy` aggregates a given array `arr` by assigning each of its elements a "tag", evaluated by a given `tagger`,
and grouping all elements by their tags. The result is a record whose keys are the tags produced by `tagger`, and for each tag,
the corresponding value is an array containing all elements that were assigned this tag.

| Param | Description |
| --- | --- |
| arr | the array to aggregate. |
| tagger | a function that evaluates, for each element, the group it belongs to. |
| initialGroups | an optional initial record of groups to start from. |

```ts
function groupBy<E, T extends ObjectKey>(tagger: ArrayTagger<E, T>, initialGroups: Record<T, E[]>) => (arr: E[]) => Record<T, E[]>
```

Curried variant of `groupBy`.


## isEmpty
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function isEmpty(obj: object) => boolean
```

Checks is an object is empty, i.e. equal to {}.

An object `o` is considered *empty*, in this context, if (and only if) it has no enumerable keys,
that is if `Object.keys(o)` is an empty array.

| Param | Description |
| --- | --- |
| obj | the object to test for emptiness. |


## keys
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function keys<O extends object>(obj: O) => (keyof O)[]
```

Typed wrapper for `Object.keys()`.

| Param | Description |
| --- | --- |
| obj | object to get the keys of. |


## makeArray
> source: [core/makeArray.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/makeArray.ts)

```ts
function makeArray<T>(len: number, factory: (index: number) => T) => T[]
```

Creates an array with a given length, with elements from a factory function.

| Param | Description |
| --- | --- |
| len | new array's length. |
| factory | array element factory. |


## map
> source: [core/map.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/map.ts)

```ts
function map<E, W>(arr: E[], mapper: ArrayMapper<E, W>) => W[]
```

Maps an array using a given mapper.

Like `Array.prototype.map()`, the result is another array of the same length, whose elements are determined by `mapper`.
That is, for an array `arr`, `map(arr, mappper)` is another array, and its i-th elements
is evaluated as `mapper(arr[i], i)`.

| Param | Description |
| --- | --- |
| arr | the array to transform. |
| mapper | the function to map with. |

```ts
function map<E, W>(mapper: ArrayMapper<E, W>) => (arr: E[]) => W[]
```

Curried variant of `map()`.


## max
> source: [number/max.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/max.ts)

```ts
function max(numbers: number[]) => number
```

Returns the largest number in a given list.

| Param | Description |
| --- | --- |
| numbers | the numbers to get the maximum of. Can be either a variable number of number arguments,
or an array of numbers. If no arguments or an empty array are passed, `max` returns `-Infinity`. |

```ts
function max(numbers: number[]) => number
```


## maxItem
> source: [number/max.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/max.ts)

```ts
function maxItem<T>(items: T[], toNumber: (it: T) => number) => T
```

Finds, for a given list of items, the item for which the *maximal* value is achieved, as evaluated by a given `toNumber` transformer.

`toNumber` assigns, to each item in a list `items`, a number; this number can be used to compare between two items in the list.
`maxItem` returns the item in the list for which is assined number is the greatest. If multiple items share the maximal value, the first is returned.

| Param | Description |
| --- | --- |
| items | the items to aggregate. |
| toNumber | a function that transforms each item to a number. |

```ts
function maxItem<T>(toNumber: (it: T) => number) => (items: T[]) => T
```

Curried version of `maxItem`.


## min
> source: [number/min.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/min.ts)

```ts
function min(numbers: number[]) => number
```

Returns the smallest number in a given list.

| Param | Description |
| --- | --- |
| numbers | the numbers to get the minimum of. Can be either a variable number of number arguments,
or an array of numbers. If no arguments or an empty array are passed, `min` returns `Infinity`. |

```ts
function min(numbers: number[]) => number
```


## minItem
> source: [number/min.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/min.ts)

```ts
function minItem<T>(items: T[], toNumber: (it: T) => number) => T
```

Finds, for a given list of items, the item for which the *minimal* value is achieved, as evaluated by a given `toNumber` transformer.

`toNumber` assigns, to each item in a list `items`, a number; this number can be used to compare between two items in the list.
`minItem` returns the item in the list for which is assined number is the greatest. If multiple items share the minimal value, the first is returned.

| Param | Description |
| --- | --- |
| items | the items to aggregate. |
| toNumber | a function that transforms each item to a number. |

```ts
function minItem<T>(toNumber: (it: T) => number) => (items: T[]) => T
```

Curried version of `minItem`.


## omit
> source: [core/omit.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/omit.ts)

```ts
function omit<O extends object, K extends string | number | symbol>(obj: O, keys: K[]) => Omit<O, K>
```

Omits fields from an object by their keys.

The result is a *new* object, whose fields are identical to the original object's fields, except for the fields
whose keys are passed to `omit` (which are omitted).

| Param | Description |
| --- | --- |
| obj | the object to omit from. |
| keys | keys to omit. |

```ts
function omit<K extends ObjectKey>(keys: K[]) => <O extends Record<K, any>>(obj: O) => Omit<O, K>
```

Curried variant of `omit`.


## pick
> source: [core/pick.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/pick.ts)

```ts
function pick<O extends object, K extends string | number | symbol>(obj: O, keys: K[]) => Pick<O, K>
```

Picks fields from an object by their keys, into a new object.

The result is a *new* object, whose fields are exactly those fields of the original object
whose keys were passed to `pick`.

| Param | Description |
| --- | --- |
| obj | the object to pick from. |
| keys | the keys to pick. |

```ts
function pick<K extends ObjectKey>(keys: K[]) => <O extends Record<K, any>>(obj: O) => Pick<O, K>
```

Curried variant of `pick`.


## pipe
> source: [pipe.ts](https://github.com/NitzanHen/rhax/tree/main/src/pipe.ts)

```ts
function pipe() => Pipe<void>
```

Pipes a value through a chain of functions in succession.

To end the pipeline and get the final result, use `.go()`.

```ts
function pipe<T>(x: T) => Pipe<T>
```

Pipes a value through a chain of functions in succession.

To end the pipeline and get the final result, use `.go()`.


## reduce
> source: [core/reduce.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/reduce.ts)

```ts
function reduce<E, A>(arr: E[], reducer: ArrayReducer<E, A>, initialValue: A) => A
```

Aggregates an array using a given reducer, starting with a given initial value.

Like `Array.prototype.reduce`, this function initializes an accumulator `acc`, initialized to be
the passed `initialValue`. Then, it iterates over the given array `arr`, and for each element `e` (at index `i`), it
"reduces" `e` into `acc` by setting `acc = reducer(acc, e, i)`.

Unlike `Array.prototype.reduce`, here the `initialValue` is a *required* argument, as its type is required
for `reduce`'s typing, and also to avoid the edge case of trying to reduce an empty array with no initial value
(in `Array.prototype.reduce`, for example, this causes a TypeError to be thrown).

| Param | Description |
| --- | --- |
| arr | the array to aggregate. |
| reducer | the reducer to aggregate with. |
| initialValue | the value to start from. |

```ts
function reduce<E, A>(reducer: ArrayReducer<E, A>, initialValue: A) => (arr: E[]) => A
```

Curried variant of `reduce`.


## sum
> source: [number/sum.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/sum.ts)

```ts
function sum(numbers: number[]) => number
```

Sums the elements of a given list of numbers.

| Param | Description |
| --- | --- |
| numbers | the numbers to sum up. Can be either a variable number of number arguments,
or an array of numbers. If no arguments or an empty array are passed, `sum` returns `0`. |

```ts
function sum(numbers: number[]) => number
```


## sumItems
> source: [number/sum.ts](https://github.com/NitzanHen/rhax/tree/main/src/number/sum.ts)

```ts
function sumItems<T>(items: T[], toNumber: (it: T) => number) => number
```

Converts a list of items to a list of numbers by a given transformation (`toNumber`), and sums those numbers.

`toNumber` assigns, to each item in a list `items`, a number; these numbers are then summed up, and the result is returned.

| Param | Description |
| --- | --- |
| items | the list of items to aggregate. |
| toNumber | the function by which to turn items into numbers. |

```ts
function sumItems<T>(toNumber: (it: T) => number) => (items: T[]) => number
```

Curried variant of `sumItems`.


## toObject
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function toObject<K extends ObjectKey, V>(entries: [K, V][]) => Record<K, V>
```

Typed wrapper for `Object.fromEntries()`.

| Param | Description |
| --- | --- |
| entries | entries to form the object from. |


## tuple
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function tuple<A extends any[]>(args: A) => A
```

Creates a tuple containing the given args.

At runtime a "tuple" is simply an array; `tuple()`'s purpose is
to have Typescript treat the data as a tuple type, not an array type.

In some cases, `tuple()` could be used to make the programmer's intent clearer.


## values
> source: [core/helpers.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/helpers.ts)

```ts
function values<O extends object>(obj: O) => ValueOf<O>[]
```

Typed wrapper for `Object.values()`.

| Param | Description |
| --- | --- |
| obj | object to get the values of. |


## zip
> source: [core/zip.ts](https://github.com/NitzanHen/rhax/tree/main/src/core/zip.ts)

```ts
function zip<Arrs extends any[][]>(arrs: Arrs) => Zipped<Arrs>[]
```

| Param | Description |
| --- | --- |
| arrs | arrays to zip. |