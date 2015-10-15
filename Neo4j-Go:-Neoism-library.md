If you want to run neo4j on localhost, download the community edition, extract it to a directory and run 

$ ./bin/neo4j console

It should tell you the URL to access the neo4j web frontend.

Set your gopath, it can be any directory that exists:

$ export GOPATH=$HOME/sdevs/gopath

This will set the gopath in the current terminal and any terminals opened in future. Currently open terminals will not be affected. To preserve the gopath variable between reboots, edit /etc/environment (as root - for example sudo gedit /etc/environment) and add the following line at the end (again, use your preferred directory)

GOPATH="/home/put-user-name-here/sdevs/gopath"

If you need to check what the gopath is, you can echo it:

$ echo $GOPATH

Install neoism: (it will install into the gopath)

$ go get github.com/jmcvetta/neoism

In your Go program, import it:

import "github.com/jmcvetta/neoism"

Save and then compile-and-run it with "go run":

$ go run testneo.go

If you imported it and didn't use it, it should give you an "import not used" error. This is fine - if it says "cannot find package" or similar, then there is a problem with the gopath/neoism installation.

I'll add a code example into the repo.