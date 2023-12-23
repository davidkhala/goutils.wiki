# go module
formerly known as **vgo**
## Initialize
`go mod init`  

- creates a new `go.mod` file and automatically imports dependencies from Godeps.json, Gopkg.lock and etc.

**see '[go help modules](./vgo_man.md)'**

## Prune
`go mod tidy`
- It adds new module requirements for packages not provided by any known module
- It removes requirements on modules that don't provide any imported packages. 
- If a module provides packages that are only imported by projects that haven't migrated to modules yet, the module requirement will be marked with an // indirect comment.
It is always good practice to run go mod tidy before committing `go.mod` file to version control.

## Install vendor
`go mod vendor`

## source host
By default, the go command may download modules from https://proxy.golang.org.
It may authenticate modules using the checksum database at
https://sum.golang.org. Both services are operated by the Go team at Google.
The privacy policies for these services are available at
https://proxy.golang.org/privacy and https://sum.golang.org/privacy,
respectively.

The go command's download behavior may be configured using GOPROXY, GOSUMDB,
GOPRIVATE, and other environment variables. See 'go help environment'
and https://golang.org/ref/mod#private-module-privacy for more information.

## Publish
For version below v2(v0 and v1): https://go.dev/blog/publishing-go-modules
For version v2 and beyond: https://go.dev/blog/v2-go-modules
