The view is not part of this repository but there are a lot of common decisions, that it makes sense to define them here.

# Page structure
Because we are using webassemblies it is usefull to have single page applications.
That means there is only a index.html and a defined structure of html elements.
The elements where the view is realized are controlled by JavaScript including Rust interface.

If the space is not enough, a second window can be opened with ```window.open()``` or ```<dialog>```.

