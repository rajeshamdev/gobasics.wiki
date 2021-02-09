Welcome to the go wiki!

go mode init <modname> (ex: go mod init fast3)

GO111MODULE=on go get github.com/minio/minio

(if applicable) remove local go compiler in your module.

Look mc go.mod file in mc source source tree find the corresponsing minio (and madmin?) version.

Put that version in fast3 go.mod.

construct go mod vendor dir: go mod vendor

list modules and version info : go list -m all | grep minio
check pkg is installed: go list github.com/minio/minio/pkg/madmin/
cleanup build workspace: go clean --modcache
