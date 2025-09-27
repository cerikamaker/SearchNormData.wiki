## Target

The target to use OOP is to organize code and as well to write reusable code.
For this reason a pattern should be defined, that is going to be used through the whole project.

## Pattern Overview

To reuse code it makes sense to generate compositions by using structs.
That means we define a base struct and all other structs are containing this one an are adding only additional fields.
It seams, that for reusing code this is a good way.
But if we wan to use theses structs inside a collection, we can not, because we defined different types.
In a collection we can use only one type.
The solution could be to use Enums where we handle all the struct that are related to each other.
Now it is possible to use that Enum inside a collection where all structs are available.

> ToDo:
> - Thinking about which methods make sense to be used inside the enum and which on inside the struct.
> - Use of traits as use case for these enums as well as for the structs

