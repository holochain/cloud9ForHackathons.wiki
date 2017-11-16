### Initial Installation
#### Install `go` as normal
  * download the go binaries from https://golang.org/dl/
    * to `~/workspace/context/reality/programming/golang`
    * follow the instructions to install go
      * into `~/workspace/go`
        * `cd ~/workspace/context/reality/programming/golang`
        * `mkdir ~/workspace/go`
        * `tar -C ~/workspace/go/ -xf go1.9.2.linux-amd64.tar.gz`
        * 
  * create a script `~/workspace/Scripts/installHolochain`
    * that will export ~/workspace/go/bin into $PATH
    * that will export relevant $GOPATH / $GOBIN into the environment
    * all users that clone this workspace will have to run this script
  * chose to use `~/workspace/go` as `$GOPATH` as it seems more "cloud9ish". Dont know yet
  * created a little test to check if the hello world example go program runs
    * in ~/workspace/cloud9tests/test.sh
    * should print "hello, wohrld!" or "go not installed correctly"

### Install Holochain
#### `go get github.com/metacurrency/holochain`
  * ran as normal, some error output, but doesnt seem to be important --- yet :)
#### `cd ~/workspace/go/src/github.com/metacurrency/holochain`
* `make`
  * runs with no errors
* `make test`
  * completed with no errors

### Holochain Maintenance
#### `go get -u -v github.com/metacurrency/holochain`
  * will update Holochain and dependencies
  * use the package name "all" to update all go packages
  * run `make && make test` again



