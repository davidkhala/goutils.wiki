- [conditional build](https://golang.org/pkg/go/build/#hdr-Build_Constraints)
- [test] golang file with suffix `_test.go` is test file
- code security: `securego/gosec`
- `Directory and file names that begin with "." or "_" are ignored by the go tool, as are directories named "testdata".`
- package path including internal: 只允许internal的父级目录及父级目录的子包导入，其它包无法导入。


