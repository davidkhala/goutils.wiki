formerly known as **vgo**
# usage and cli man
## Initialize
`go mod init`  

- creates a new `go.mod` file and automatically imports dependencies from Godeps.json, Gopkg.lock and etc.

**see '[go help modules](./vgo_man.md)'**
## Update package
To update all 
```bash
go get -u
go mod tidy
```

## Prune
`go mod tidy`
- It adds new module requirements for packages not provided by any known module
- It removes requirements on modules that don't provide any imported packages. 
- If a module provides packages that are only imported by projects that haven't migrated to modules yet, the module requirement will be marked with an // indirect comment.
It is always good practice to run go mod tidy before committing `go.mod` file to version control.

## Install vendor
`go mod vendor`

# The design

## Pull: go command's download
3 services operated by the Go team at Google.
- By default, the go command may download modules from https://proxy.golang.org. a module mirror for accelerating Go module downloads, aka source code hosting service.
- It (the go command's download) may authenticate modules using the checksum database at
https://sum.golang.org, a global go.sum database for authenticating module content. 
- https://pkg.go.dev/ is an index for discovering new modules

### Customize your go module provider server
The go command's download behavior may be configured using GOPROXY, GOSUMDB,
GOPRIVATE, and other environment variables. See 'go help environment'
and https://golang.org/ref/mod#private-module-privacy for more information.

- The environment variable `GOPROXY` controls which servers are used. The default value is: https://proxy.golang.org,direct
- The environment variables GOPRIVATE and GONOPROXY control which modules are fetched from proxies.

## Publish
For version below v2(v0 and v1): https://go.dev/blog/publishing-go-modules

For version v2 and beyond: https://go.dev/blog/v2-go-modules
- git tag `1.4.1` is not recognizable for `go mod`, use `v1.4.1` instead
- Do not delete version tags from your repo. If you find a bug or a security issue with a version, release a new version. If people depend on a version that you have deleted, their builds may fail. Similarly, once you release a version, do not change or overwrite it. 
    - See in [module mirror and checksum database](https://blog.golang.org/module-mirror-launch)
- [import compatibility rule](https://research.swtch.com/vgo-import): If an old package and a new package have the same import path, the new package must be backwards compatible with the old package.

### Publish independant subdirectory
- To tag a release version for a module within a subdirectory of a repository, add the subdirectory as a prefix of the tag, like `svc1/v0.1.0`.
### Not to export module used only in test code
Note that Go 1.17 adds support for [module graph pruning](https://go.dev/ref/mod#graph-pruning): if your module specifies go 1.17 or higher and a consumer of your module does not use your test dependency in their own module, they will not need to download the source code or go.mod file for that dependency. (And once https://golang.org/issue/44435 is implemented, when they run go mod download it will not download the irrelevant dependency either.)

### Publish FAQ
Q: I committed a new change (or released a new version) to a repository, why isn't it showing up when I run go get -u or go list -m --versions?
> In order to improve our services' caching and serving latencies, new versions may not show up right away. If you want new code to be immediately available in the mirror, then first make sure there is a semantically versioned tag for this revision in the underlying source repository. Then explicitly request that version via go get module@version. The new version should be available within one minute. Note that if someone requested the version before the tag was pushed, it may take up to 30 minutes for the mirror's cache to expire and fresh data about the version to become available. 
- If the version is still not available after 30 minutes, please [file an issue](https://golang.org/issue/new?title=proxy.golang.org%3A+).



