- [conditional build](https://golang.org/pkg/go/build/#hdr-Build_Constraints)
- [test] golang file with suffix `_test.go` is test file
- code security: `securego/gosec`
- `Directory and file names that begin with "." or "_" are ignored by the go tool, as are directories named "testdata".`
## Go package
- git tag `1.4.1` is not recognizable for `go mod`, use `v1.4.1` instead
- package path including internal: 只允许internal的父级目录及父级目录的子包导入，其它包无法导入。
- Do not delete version tags from your repo. If you find a bug or a security issue with a version, release a new version. If people depend on a version that you have deleted, their builds may fail. Similarly, once you release a version, do not change or overwrite it. 
    - See in [module mirror and checksum database](https://blog.golang.org/module-mirror-launch)
- The Go team is providing the following services run by Google
    - a module mirror for accelerating Go module downloads, an index for discovering new modules, and a global go.sum database for authenticating module content.
    - See in https://proxy.golang.org/
    - To disable the use of these servers or use different ones, see below
### Customize your go module provider server
- The environment variable `GOPROXY` controls which servers are used. The default value is: https://proxy.golang.org,direct
- The environment variables GOPRIVATE and GONOPROXY control which modules are fetched from proxies.
### Export independant subdirectory
- To tag a release version for a module within a subdirectory of a repository, add the subdirectory as a prefix of the tag, like `svc1/v0.1.0`.
### Not to export module used only in test code
Note that Go 1.17 adds support for [module graph pruning](https://go.dev/ref/mod#graph-pruning): if your module specifies go 1.17 or higher and a consumer of your module does not use your test dependency in their own module, they will not need to download the source code or go.mod file for that dependency. (And once https://golang.org/issue/44435 is implemented, when they run go mod download it will not download the irrelevant dependency either.)

### package version not found
Q: I committed a new change (or released a new version) to a repository, why isn't it showing up when I run go get -u or go list -m --versions?
> In order to improve our services' caching and serving latencies, new versions may not show up right away. If you want new code to be immediately available in the mirror, then first make sure there is a semantically versioned tag for this revision in the underlying source repository. Then explicitly request that version via go get module@version. The new version should be available within one minute. Note that if someone requested the version before the tag was pushed, it may take up to 30 minutes for the mirror's cache to expire and fresh data about the version to become available. 
- If the version is still not available after 30 minutes, please [file an issue](https://golang.org/issue/new?title=proxy.golang.org%3A+).
