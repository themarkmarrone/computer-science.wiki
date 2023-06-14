# V8 hidden classes

V8 employs an optimization technique called "hidden classes" to improve the performance of object property access in JavaScript.

**Hidden classes** are an internal representation of the shape and structure of JavaScript objects. When V8 encounters an object, it creates a hidden class to store information about the object's properties and their order. This allows V8 to optimize property access by directly accessing the memory location of the properties instead of performing expensive property lookups.
So, if you add the same properties in a different order - there will be different classes in a cache chain. This affects performance.

Here's how hidden classes work:

- ***Transitioning***: Initially, when an object is created, it doesn't have a hidden class associated with it. As properties are added or modified on the object, V8 dynamically creates and transitions to new hidden classes that reflect the updated property structure.

- ***Shape inference***: V8's hidden classes help infer the shape of objects and optimize property access based on the observed property patterns. Objects with similar property layouts can share the same hidden class, reducing memory usage and improving performance.

- ***Property access optimization***: Once an object's hidden class is determined, V8 can perform fast property accesses by directly accessing the property offsets in memory. This avoids costly property lookups and enables efficient property access in JavaScript code.

By using hidden classes, V8 optimizes the execution of JavaScript code that heavily relies on object property access. It reduces the time spent on property lookup and enables faster execution of property-related operations.

## _Links_
- [How JavaScript works: inside the V8 engine + 5 tips on how to write optimized code](https://blog.sessionstack.com/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e)
- [Hidden classes](https://v8.dev/docs/hidden-classes)