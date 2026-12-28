# Linking

When a C++ program has several source files, each can be compiled separately.
The **linker** combines the compiled files and needed libraries into an executable.

For example, `main.cpp` can call a function defined in `add.cpp`. The linker connects the call to the compiled definition.

![[Pasted image 20261226220601.png]]

## Compilation and linking

- **Compilation** translates each `.cpp` file into an object file, commonly `.o` on Linux.
- **Linking** resolves references between those object files and libraries.

```sh
g++ -c main.cpp -o main.o
g++ -c add.cpp -o add.o
g++ main.o add.o -o program
```

The last command links the object files into `program`.
You can also run `g++ main.cpp add.cpp -o program` to compile and link in one command.

## Link-time errors

A link-time error happens when the linker cannot combine compiled files into an executable.
For example, `main.cpp` may call a declared function whose definition was never linked.

```cpp
int add(int, int); // declaration
int main() { return add(2, 3); }
```

If no linked source file defines `add`, the linker may report an **undefined reference**.
Provide the matching definition and include its source file in the build.
Multiple non-inline definitions of the same function can also cause a **multiple definition** error.

## Common mistakes

- Including a function declaration in a header and forgetting to provide its definition.
- Compiling `main.cpp` alone when the function is defined in another `.cpp` file.
- Linking the same non-inline definition more than once.

## Related notes

- [[Multiple source files]] — shows how to build and link a function defined in another file.
- [[Build and run]] — explains the compilation and linking command.

