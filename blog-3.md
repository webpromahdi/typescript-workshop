# How Do Generics Enable Reusable, Strictly Typed Code?

Generics are one of the most powerful features of strongly typed languages because they let you write flexible, reusable code without sacrificing type safety. If you've ever struggled to write a function that can accept an array of numbers, an array of strings, or an array of custom objects while still knowing exactly what type it returns, generics are the solution.

## What Are Generics?

Generics are placeholders for types. Instead of specifying a fixed type, developers use a type parameter.

### Example

```ts
function getValue<T>(value: T): T {
  return value;
}
```

In this example, `T` is a generic type parameter. The function can accept any type of value and safely returns the same type as the one provided.

## Generics With Arrays

Generics are very useful when working with arrays. Instead of creating separate array types repeatedly, we can create a single reusable generic type.

### Example

```ts
type GenericArray<T> = Array<T>;

const friends: GenericArray<string> = ["Alice", "Bob", "Charlie"];
const numbers: GenericArray<number> = [1, 2, 3, 4, 5];
const booleans: GenericArray<boolean> = [true, false, true];
```

## Generics With Interfaces

Generics also work with interfaces. This is helpful when some parts of an object may change depending on the situation.

### Example

```ts
interface Developer<T> {
  name: string;
  salary: number;
  smartwatch: T;
}

const poorDeveloper: Developer<{
  heartrate: string;
  stopwatch: boolean;
}> = {
  name: "Mahdi Al Hasan",
  salary: 15000,
  smartwatch: {
    heartrate: "200 bpm",
    stopwatch: false,
  },
};
```

Another example:

```ts
const richDeveloper: Developer<{
  heartrate: string;
  stopwatch: boolean;
  sleepTracker: boolean;
}> = {
  name: "Tanvir Hasan",
  salary: 50000,
  smartwatch: {
    heartrate: "200 bpm",
    stopwatch: true,
    sleepTracker: true,
  },
};
```

Both developers follow the same interface structure, but the `smartwatch` data can be different. This keeps the interface flexible and reusable while maintaining strict type safety.

## Generic Constraints

Constraints become very useful when working with object properties. In TypeScript, we can use `keyof` with generics to make sure that only valid object keys are allowed.

### Example

```ts
const getProperty = <T, K extends keyof T>(obj: T, key: K): T[K] => {
  return obj[key];
};

const user = {
  name: "Mahdi",
  age: 21,
};

console.log(getProperty(user, "name"));
console.log(getProperty(user, "age"));
```

In this example, `T` represents the object type, `K extends keyof T` means the key must exist inside the object, and `T[K]` returns the correct value type of that property. This makes the function both reusable and type-safe.

If someone tries to access a property that does not exist, TypeScript will immediately show an error:

```ts
getProperty(user, "email");
```

## Why Generics Are Important

Generics help developers:

- Write reusable code
- Reduce duplication
- Maintain strict typing
- Improve readability
- Prevent type-related bugs

Without generics, developers would need to create separate functions or interfaces for every data type, which would make the code repetitive and harder to maintain.

## Conclusion

Generics are one of the most important features of TypeScript because they make code reusable without losing type safety. They allow developers to create functions, interfaces, and classes that can work with different types of data while still keeping strict typing.

With features like constraints, TypeScript can understand what a generic type should look like and help catch mistakes before the code reaches production. This makes applications cleaner, safer, and easier to maintain as projects grow larger.
