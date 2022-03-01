# Style Guide

### Folder Names
`folder`
`example_folder_name`

## Code
### Double-quotes for strings and single-quotes for characters
We should use `"An example message."` instead of `'An example message.'`.
This ensures consistency with other languages such as C and C++.
Like-wise for characters use `'A'` instead of `"A"`.

### Prefer new-style functions and function parameters
It's recommended that we use the following function declaration
```
const example_function = () => {
    console.log("Hello, World!");
}
```
instead of the old-style
```
function example_function() {
    console.log("Hello, World!");
}
```
### Function Names
```
function example_function_name() {
     return "Hello, World!;
}
```

### Indentation
All indentation must be 4 spaces wide.

### Whitespaces
Always ensure whitespaces are consistent throughout the code. For example,
the code below is not acceptable.
```
const example_function=()=> {
    const a=10;
    const b =20;
}

```

On the other hand, this is the correct usage of whitespaces.
```
const example_function = ()=> {
    const a = 10;
    const b = 20;
}
```
