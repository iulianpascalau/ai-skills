## Part 1: Golang Specific Rules

1. **Returning tuples like (object, error):** When working in Go, it is allowed for a method to return one or more pointers and an error. Never return tuples like (nil, nil). Either the error is not nil and the object(s) is nil or vice-versa.
2. **Interfaces placement:** Because in Go we can define interfaces in any place, not caring much where the implementations are, in general, we will place the interfaces in the package where they are used not implemented. 
3. **Structs visibility:** All structs except the ones acting as DTOs and the test doubles should be private (unexported). We should adhere to having exported interface definitions for almost every unexported component. The constructor should return a pointer to the unexported type (e.g., `func NewMyComponent() *myComponent`). The only exception might be the top-level factory component that instantiates all other smaller components. 
4. **IsInterfaceNil:** All interface implementations & definitions will have the `IsInterfaceNil() bool` method returning true if the pointer receiver is nil. The comment of the method should be `// IsInterfaceNil returns true if there is no value under the interface`. 
When checking for nil, instead of `if implementation == nil` we will use `if core.CheckIfNil(implementation)`. The `core` package will be used from [this source](https://github.com/multiversx/mx-chain-core-go/core/check)  
5. **Application version:** At compile time, the `main.go` variable called `appVersion` will be populated by the deploy script. The definition in `main.go` file should be `var appVersion = "undefined"` and it will be used in `main` function when setting the cli.App instance field called Version as follows: `app.Version = fmt.Sprintf("%s/%s/%s-%s", appVersion, runtime.Version(), runtime.GOOS, runtime.GOARCH)`
6. **GitHub workflows:** Use the defined workflows in the `template-workflows` directory. Also, make use of the `Makefile` defined. Make sure you replace the `<service-name>` with the actual product name and `<project-name>` with the actual project name.
7. **Template Scripts:** When using the deployment or service creation scripts from the `template-scripts` directory, make sure to replace all the placeholders (like `<project-name>`, `<service-name>`, `<binary-name>`, etc.) with the actual values for your specific application.


## Part 2: Packages 

1. **Testing framework** We will use the [stretchr/testify](https://github.com/stretchr/testify) implementation.
2. **main.go CLI framework** We will use [urfave/cli](https://github.com/urfave/cli) implementation.