## Binary Distribution
Download the latest binary from [Release Page](https://github.com/isacikgoz/gitbatch/releases) then; decompress the file and copy the executable somewhere in your `$PATH`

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

## Use
Run `gitbatch` from anywhere you want.