## Library

A library should be created if there is a topic that can be used in different projects.
The library is also handling only one topic.
So it is possible to keep all projects modular.
In the best case a library is not depending on others.

<b style="color:red">Important:</b>
>
> To use the library a API must be provided.
> The name should always be api.rs

That means, that the integration of the library in to a project, must be realized by using the functions of the API.

```
sn_directives/
├── Cargo.toml
└── src/
    ├── traits/
    ├── lib.rs
    ├── directive.rs
    ├── api.rs
    └── more_module.rs
```

### lib.rs

Because we said, that a project should only be allowed to use the function from the api.rs only that one should be defined as public.

```rust
pub mod api;
mod directive;
```