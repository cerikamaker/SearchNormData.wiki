#Introduction

Rust as a webassembly can be used as a view model for webpages.
There are two important tool for the realisation.

 - wasm-bindgen
 - web-sys

## wasm-bindgen

This is the central tool to connect Rust with JavaScript.
With it code can be make reachable from JavaScript to Rust and vice versa.

## web-sys

Web-sys is based on wasm-bindgen and provides the interface to the JavaScript DOM, window-system and so on.

# Concept

To combine web-assembly with a website we decided the following concept.
The View is provided by HTML/CSS and JavaScript web components.
The model and the view model are realized in Rust.
The difference to a typical MVVM-Patter here is, that the center is the viewmodel.
The viewmodel knows the model and the view as well.
The model and the view do not know each other and do not know the viewmodel as well.
