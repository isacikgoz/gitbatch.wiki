## Binary Distribution
Download the latest binary from [Release Page](https://github.com/isacikgoz/gitbatch/releases) then; decompress the file and copy the executable somewhere in your `$PATH`

## Installing

### macOS (darwin)
```bash
curl -OL https://github.com/isacikgoz/gitbatch/releases/download/v0.4.1/gitbatch_0.4.1_darwin_amd64.tar.gz  
tar -xzf gitbatch_0.4.1_darwin_amd64.tar.gz  
```

### Linux
```bash
curl -OL https://github.com/isacikgoz/gitbatch/releases/download/v0.4.1/gitbatch_0.4.1_linux_amd64.tar.gz
tar xzf gitbatch_0.4.1_linux_amd64.tar.gz
```

### After that please put executable to your `PATH` like:
```bash
sudo mv gitbatch /usr/local/bin
```

## Source Build
Source build requires golang compiler and minimum golang 1.10 is recommended.
- If you don't have golang installed refer to [golang.org](https://golang.org/dl/).
- You should have $GOPATH env variable set and your $PATH should include $GOPATH/bin to run app from anywhere.

To install run the following command;
```bash
go get -u github.com/isacikgoz/gitbatch
```

p.s. I prefer using gopath like this in my zshrc or bashrc;
```bash
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```