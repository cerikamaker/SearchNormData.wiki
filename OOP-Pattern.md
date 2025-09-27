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

## The file

This chapter describes the pattern for a rust file that is representing an object.

```rust
/*
*** Enum-Definition ***
This area contains the enum holding all possible structs that are related.
The first one is the base and all the others are compositions that are holding the base as a field.
To hold it simple it should be avoided to make too many compositions if not necessary.
*/
pub enum Directive {
    Base(BaseDirective),
    MRL(directiveMRL),
}

/*
*** Structs Definition
In this area all structs without any implementations are defined.
The order of the structs is beginning with the base and ending with that struct that contains the others.
*/
pub struct BaseDirective{
    name: String,
    description: String,
}

pub struct DirectiveMRL{
    base: directive,
}

/*
*** Implementations
In this area the implementations are following.
This was decided, because in this way we can directly see the differences between the functions.
In the example below we can directly see how the constructor is using the base constructor.
*/
impl BaseDirective {
    pub fn new(name: String, desc: String) -> Self {
        Self { name, description: desc }
    }
}

impl DirectiveMRL {
    pub fn new(name: String, desc: String) -> Self {
        Self {
            base: BaseDirective::new(name, desc),
            // ggf. weitere Felder initialisieren
        }
    }
}
```