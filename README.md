Question:1
differences between interfaces and types in TypeScript:

1.  => interface is primarily used to define the structure of objects and classes.
    => type can define objects, primitives, unions, tuples, or any other type.

2.  => Interfaces can be extended using the extends keyword.
    => Type aliases can combine types using intersections (&).

3.  => Interfaces support declaration merging, allowing multiple declarations with the same name to combine.

=>Type aliases do not support merging; redeclaring a type with the same name causes an error.

4.

=> Interfaces cannot define union or tuple types directly.
=> Type aliases can define union types, tuple types, and primitives.

Question:2
use of the keyof keyword in TypeScript.
=> the keyof keyword is used to get a union type of all the keys of an object type.
=> use To restrict a value to only the property names of an object.
=> use To make functions or types type-safe when working with object keys.

interface Person {
name: string;
age: number;
city: string;
}

type PersonKeys = keyof Person;

let key: PersonKeys;

key = "name";
key = "age";

function getProperty(obj: Person, key: keyof Person) {
return obj[key];
}

const person: Person = { name: "Alice", age: 25, city: "Dhaka" };
console.log(getProperty(person, "city"));
