Building EstiConsole requires [Go](https://golang.org/).
<br>
<br>
**Required software**
* Go v1.9+
* Git
<br>

## Instructions
Open a terminal on your machine.
<br>
Clone the project into a directory.
```bash
$ https://github.com/EstiNet/EstiConsole.git
$ cd EstiConsole
```
Obtain the dependencies by running these commands:
~~~~bash
go get github.com/c9s/goprocinfo/linux
go get google.golang.org/grpc
go get github.com/jroimartin/gocui
go get github.com/nu7hatch/gouuid
go get github.com/howeyc/gopass
~~~~
To build specifically for your platform, run these commands:
```bash
$ ./buildServer.sh
$ ./buildCli.sh
```
The first command builds the server binary and places it in the project's main directory. The second command builds the client binary and places it in the same place as the server.
<br>
<br>
To build for all platforms, run this command:
```bash
$ ./buildEverything.sh .
```
This will place binaries for all platforms in the ./bin folder.
