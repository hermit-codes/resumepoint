# Lesson 01 — First Go Program

## Overview

| Property            | Details                                                    |
| ------------------- | ---------------------------------------------------------- |
| Project             | ResumePoint                                                |
| Language            | Go                                                         |
| Development version | Go 1.27.4                                                  |
| GitHub issue        | #1 — Initialize Go development environment and application |
| Date                | December 8, 2026                                           |
| Status              | Completed                                                  |

## Learning Objectives

- Understand the basic structure of a Go program.
- Understand packages and imports.
- Understand the purpose of the main function.
- Display text in the terminal.
- Understand compilation and execution.
- Use Go's built-in formatting and static analysis tools.
- Understand basic Go module configuration.

## 1. Our First Go Program

File: `main.go`

```go
package main

import "fmt"

func main() {
	fmt.Println("Welcome to ResumePoint!")
}
```

Output:

```text
Welcome to ResumePoint!
```

This is the initial foundation of ResumePoint.

## 2. Packages

Every Go source file belongs to a package.

A package groups related Go source files and functionality together.

```go
package main
```

The `main` package is special because it identifies a package intended to produce an executable application.

A package named `main` must contain a main function to be built as an ordinary executable program.

Other packages can provide reusable functionality.

## 3. Imports and the Standard Library

```go
import "fmt"
```

The `import` keyword makes another package available to our source file.

Go includes a standard library containing packages for common programming tasks.

Examples include:

| Package       | Purpose                               |
| ------------- | ------------------------------------- |
| fmt           | Formatting and displaying information |
| os            | Operating system functionality        |
| time          | Dates, timestamps and durations       |
| strings       | String manipulation                   |
| encoding/json | JSON encoding and decoding            |

We currently only use `fmt`.

Standard-library packages do not need to be downloaded separately.

## 4. Functions

Functions are named blocks of code that perform specific tasks.

```go
func main() {
	fmt.Println("Welcome to ResumePoint!")
}
```

The function declaration contains several components.

| Component                  | Meaning                            |
| -------------------------- | ---------------------------------- |
| func                       | Keyword used to declare a function |
| main                       | Function name                      |
| ()                         | Parameter list                     |
| Opening and closing braces | Function body                      |

Our main function does not accept parameters or declare a return value.

The main function is the entry point of our application.

Go executes package initialization before calling main.

## 5. Printing Information

```go
fmt.Println("Welcome to ResumePoint!")
```

`Println` is a function provided by the fmt package.

It displays information and adds a newline afterward.

The expression contains:

- `fmt`: The imported package.
- `.`: The selector used to access the function.
- `Println`: The function name.
- `"Welcome to ResumePoint!"`: A string argument.

A string represents textual information.

Go string literals can be enclosed in double quotation marks.

## 6. Case Sensitivity

Go is case-sensitive.

The following identifiers are different:

```go
Println
println
PRINTLN
```

An identifier beginning with an uppercase letter can be exported from a package when it meets Go's export rules.

The uppercase P in `fmt.Println` allows the function to be accessed from another package.

## 7. Code Blocks and Indentation

Go uses curly braces to define function bodies and other code blocks.

```go
func main() {
	fmt.Println("Hello")
}
```

Unlike Python, indentation does not determine the boundaries of a code block.

Go conventionally uses tabs for indentation.

The standard Go formatter automatically applies formatting conventions.

## 8. Go Modules

A module is a collection of Go packages that are versioned and managed together.

We initialized our module using:

```bash
go mod init github.com/hermit-codes/resumepoint
```

This created the `go.mod` file.

```text
module github.com/hermit-codes/resumepoint

go 1.27.4
```

The module declaration defines the identity of the module.

The Go version declaration specifies the minimum required Go version.

External dependencies will also be recorded in this file when we introduce them.

ResumePoint currently has no external dependencies.

## 9. Compilation and Execution

Go is a compiled programming language.

The Go toolchain translates our source code into executable machine code.

### Running the Application

```bash
go run .
```

This compiles and immediately executes the package in the current directory.

### Building the Application

```bash
go build -o /tmp/resumepoint .
```

This creates an executable at the specified location.

We can execute it directly:

```bash
/tmp/resumepoint
```

### Comparison

| Command            | Purpose                                |
| ------------------ | -------------------------------------- |
| go run .           | Compile and immediately execute        |
| go build .         | Compile an executable                  |
| go build -o PATH . | Compile to a specified output location |

Our initial application can execute on a compatible Linux system without the Go compiler being installed.

Future graphical applications may require additional system libraries.

## 10. Formatting and Static Analysis

Go includes built-in development tools.

### Formatting

```bash
go fmt ./...
```

Formats Go source files using standard Go formatting conventions.

### Static Analysis

```bash
go vet ./...
```

Analyzes source code for certain suspicious patterns and programming mistakes.

Static analysis does not guarantee that an application is free of bugs.

The `./...` package pattern includes packages in the current directory and its subdirectories.

## 11. Development Tools

| Tool   | Responsibility                                            |
| ------ | --------------------------------------------------------- |
| go     | Compilation, execution, dependency management and testing |
| gofmt  | Standard source code formatting                           |
| gopls  | Language server, completion and editor diagnostics        |
| dlv    | Go application debugging                                  |
| go vet | Static analysis                                           |

These tools support development but are not application dependencies.

## 12. Comparison with Familiar Languages

| Concept               | Go            | Python                   | JavaScript         |
| --------------------- | ------------- | ------------------------ | ------------------ |
| Function declaration  | func          | def                      | function           |
| Terminal output       | fmt.Println() | print()                  | console.log()      |
| Code blocks           | Curly braces  | Indentation              | Curly braces       |
| Typical execution     | Compiled      | Interpreted via bytecode | JavaScript runtime |
| Project configuration | go.mod        | pyproject.toml           | package.json       |
| Source file extension | .go           | .py                      | .js                |

## 13. Verification

- [x] Initialized the Go module.
- [x] Created main.go.
- [x] Executed the application.
- [x] Formatted the source code.
- [x] Ran static analysis.
- [x] Compiled the application.
- [x] Executed the compiled binary.
- [x] Created a Conventional Commit.
- [x] Created a GitHub pull request.

## 14. Key Takeaways

- Go programs are organized into packages.
- Executable applications use the main package and main function.
- Imports provide access to functionality from other packages.
- Functions perform specific tasks.
- Strings represent textual information.
- Go is case-sensitive.
- Go uses braces to define code blocks.
- Go source code is compiled before execution.
- Go includes tools for formatting, building and analyzing applications.
- Go modules manage project identity and dependencies.

## 15. References

- [Go Documentation](https://go.dev/doc/)
- [Go Language Specification](https://go.dev/ref/spec)
- [Go Standard Library](https://pkg.go.dev/std)
- [fmt Package](https://pkg.go.dev/fmt)
- [Go Modules Reference](https://go.dev/ref/mod)
- [Go Command Documentation](https://pkg.go.dev/cmd/go)

## Next Lesson

Lesson 02 — Variables and Data Types

We will begin storing information about a project using variables, strings, integers, booleans and Go's short variable declaration syntax.
