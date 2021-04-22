Welcome to the go wiki!

# Populating vendor module

go mode init <modname> (ex: go mod init fast3)

GO111MODULE=on go get github.com/minio/minio

(if applicable) remove local go compiler in your module.

Look mc go.mod file in mc source source tree find the corresponsing minio (and madmin?) version.

Put that version in fast3 go.mod.

construct go mod vendor dir: go mod vendor

list modules and version info : go list -m all | grep minio
check pkg is installed: go list github.com/minio/minio/pkg/madmin/
cleanup build workspace: go clean --modcache


# CA for minio azure gateway

Run `openssl` from a terminal.

`OpenSSL> s_client -showcerts -connect <azureStorageSccount>.blob.core.windows.net:443`

CONNECTED(00000003)

depth=2 C = IE, O = Baltimore, OU = CyberTrust, CN = Baltimore CyberTrust Root

verify return:1

depth=1 C = US, O = Microsoft Corporation, CN = Microsoft RSA TLS CA 02

verify return:1

depth=0 CN = *.blob.core.windows.net

verify return:1

Certificate chain

 0 s:/CN=*.blob.core.windows.net

   i:/C=US/O=Microsoft Corporation/CN=Microsoft RSA TLS CA 02




copy and paste this cert into minio certs/CAs/public.crt file.



# CRDB backup and restore

**dump schema and tables**: `cockroach dump <dbname> --insecure --user=<dbuser> > backupdb.sql`

**restore**: create db if dropped- `CREATE DATABASE <dbname>;`. Grant perms to user - `GRANT ALL ON DATABASE <dbname> TO <dbuser>; show grants on database <dbname>;`. `cockroach sql --insecure --database=<dbname> --user=<dbuser> < backupdb.sql`
