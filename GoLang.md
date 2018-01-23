## Basics

### Code Loading
**Workspaces**
Most Go programmers keep all of their Go code in the same root directory. It will have a `bin` `pkg` and `src` directory that has executables, packages, and source code for their go projects.

To compile code, `go build` - this won't produce an output file but it'll compile.
To produce output, you'll want `go install`

### Debugging
How do I setup a break point?
How do I setup an interactive console?

### Running
```
go run *.go
```

What happens if I have subdirectories? Isn't there a cleaner way to run the entire package?
How to setup a procfile?


### Dependency Management
How do I install dependencies?

### Testing
[Testing](https://golang.org/pkg/testing/)

### Private Interface
Capitalization of Functions, Types, etc, will mean that it will be exported (public). Lowercase will mean private interface