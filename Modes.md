Gitbatch is a modal application like vim so adding queue (marking repositories) depends on application mode. The queued repository will have a colored dot as same color with the mode color so that people can understand which repository will be fetch/merge/pull etc.
- **FETCH**: fetches the selected **remote** e.g. *Origin*, *Upstream*, etc.
- **PULL**: fetches the selected **remote** and merges selected **remote branch** into **active branch** e.g. origin/master → master
- **MERGE**: merges the selected **remote branch** into **active branch** e.g. origin/master → master

Just like:
[![asciicast](https://asciinema.org/a/YP5ovxeF9EURCX2BI6QMj0cys.svg)](https://asciinema.org/a/YP5ovxeF9EURCX2BI6QMj0cys)