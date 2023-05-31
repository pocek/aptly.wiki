# Notes
## Building with Go 1.19
### [stb-tester/aptly](https://github.com/stb-tester/aptly) @ lockfile
```sh
export GOPATH=$HOME/go
mkdir -p $GOPATH/src/github.com/aptly-dev/aptly
git clone -b lockfile https://github.com/stb-tester/aptly $GOPATH/src/github.com/aptly-dev/aptly
cd $GOPATH/src/github.com/aptly-dev/aptly
go mod init
go mod tidy
go mod vendor
make install
```

### This project
```sh
export GOPATH=$HOME/go
mkdir -p $GOPATH/src/github.com/aptly-dev/aptly
git clone https://github.com/pocek/aptly $GOPATH/src/github.com/aptly-dev/aptly
cd $GOPATH/src/github.com/aptly-dev/aptly
go mod vendor
make install
```