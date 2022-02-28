- [conditional build](https://golang.org/pkg/go/build/#hdr-Build_Constraints)
- [test] golang file with suffix `_test.go` is test file
- code security: `securego/gosec`
- `Directory and file names that begin with "." or "_" are ignored by the go tool, as are directories named "testdata".`
## Go package
- git tag `1.4.1` is not recognizable for `go mod`, use `v1.4.1` instead

- Do not delete version tags from your repo. If you find a bug or a security issue with a version, release a new version. If people depend on a version that you have deleted, their builds may fail. Similarly, once you release a version, do not change or overwrite it. 
    - See in [module mirror and checksum database](https://blog.golang.org/module-mirror-launch)
- 
    - See in https://proxy.golang.org/

