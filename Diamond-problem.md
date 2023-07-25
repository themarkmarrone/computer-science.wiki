# Diamond problem

The "diamond problem" is a term used to describe a specific issue that can arise in languages that support multiple inheritance, where a class inherits from two or more classes that have a common superclass. This situation creates ambiguity when resolving method calls and can lead to conflicts in the inheritance hierarchy.

Consider the following example to illustrate the diamond problem:
```
    A
   / \
  B   C
   \ /
    D
```