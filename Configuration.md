`gitbatch` can be optionaly pre-configured via a configuration file. The config file is located in:

- ~/.config/gitbatch   # for linux
- ~/Library/Application Support/gitbatch   #for darwin(macos)
- %APPDATA\gitbatch   # for windows

`config.yml` is the name of the config file and it is in YAML format. The file *currently* can hold two types of configuration argument. These are
```
mode: <mode> # can be fetch, pull, merge
paths: # give absolute path(s) as below and avoid using '~' or environment variables
- </path/to/your/directory1>
- </path/to/your/directory2>
...
```
Here is the screencast of config
[![asciicast](https://asciinema.org/a/Ln0SHtkOPgxJAoqCn6ADG0U2W.svg)](https://asciinema.org/a/Ln0SHtkOPgxJAoqCn6ADG0U2W)
p.s. if you want to ignore config, start `gitbatch` with `-i` flag
