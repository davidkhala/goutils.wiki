- [conditional build](https://golang.org/pkg/go/build/#hdr-Build_Constraints)
- [test] golang file with suffix `_test.go` is test file
- code security: `securego/gosec`
- `Directory and file names that begin with "." or "_" are ignored by the go tool, as are directories named "testdata".`
## Go package
- git tag `1.4.1` is not recognizable for `go mod`, use `v1.4.1` instead

- Do not delete version tags from your repo. If you find a bug or a security issue with a version, release a new version. If people depend on a version that you have deleted, their builds may fail. Similarly, once you release a version, do not change or overwrite it. 
    - See in [module mirror and checksum database](https://blog.golang.org/module-mirror-launch)
- The Go team is providing the following services run by Google
    - a module mirror for accelerating Go module downloads, an index for discovering new modules, and a global go.sum database for authenticating module content.
    - See in https://proxy.golang.org/
    - To disable the use of these servers or use different ones, see below
### Customize your go module provider server
- The environment variable `GOPROXY` controls which servers are used. The default value is: https://proxy.golang.org,direct
- The environment variables GOPRIVATE and GONOPROXY control which modules are fetched from proxies.
