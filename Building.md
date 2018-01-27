We'll go through how to set up Lime for development here. If you have trouble, try the [[Troubleshooting]] page, or one of the platform specific instruction sets below.

### Supplemental Platform Specific Instructions

The instructions here should be complete (if missing some platform specific details), and are periodically updated by the maintainers. Specific instructions exist for certain platforms, but they are frequently out of date, so use with caution.

- [Arch Linux](https://github.com/limetext/lime/wiki/Building-on-Arch-Linux)
- [CentOs 7](https://github.com/limetext/lime/wiki/Building-on-CentOS-7)
- [Debian (Stretch)](https://github.com/limetext/lime/wiki/Building-on-Debian-Stretch)
- [Fedora 21](https://github.com/limetext/lime/wiki/Building-on-Fedora-21)
- [macOS](https://github.com/limetext/lime/wiki/Building-on-macOS)
- [Nix](https://github.com/limetext/lime/wiki/Building-on-Nix)
- [Raspberry Pi 2](https://github.com/limetext/lime/wiki/Building-on-Raspberry-Pi-2)
- [Ubuntu 14.04](https://github.com/limetext/lime/wiki/Building-on-Ubuntu-14.04)
- [Ubuntu 16.04](https://github.com/limetext/lime/wiki/Building-on-Ubuntu-16.04)
- [Vagrant](https://github.com/limetext/lime/wiki/Building-on-Vagrant)
- [Windows](https://github.com/limetext/lime/wiki/Building-on-Windows)

### Dependencies

You will need the following installed before you start:

- Git
- Go 1.5
- Python 3.5
- Oniguruma

You should also make yourself familiar with [writing code in Go](http://golang.org/doc/code.html).

We also use [Glide](https://glide.sh/) to pin Go dependencies, but it can be considered optional (and these instructions won't use it).

## Backend

The [backend](https://github.com/limetext/backend) is the core of Lime Text. All frontends rely on it.

```
go get -v -u github.com/limetext/backend/...
```

---
Note: I also had to do this: 
```
go get -v -u github.com/limetext/sublime
```

---

Now make sure it installed correctly by running the tests.
```
cd ${GOPATH:-~/go}/src/github.com/limetext/backend
make test
```

## Frontends

Limetext has a
[QML](https://github.com/limetext/lime-qml),
an [HTML](https://github.com/limetext/lime-html) and a
[termbox](https://github.com/limetext/lime-termbox) frontend.
The main focus is on the [QML](https://github.com/limetext/lime-qml) frontend.

### QML

The QML frontend requires Qt5 with the development files.

```
go get github.com/limetext/lime-qml/main/...
```

If building `qml-go` fails with `fatal error: QtCore/private/qglobal_p.h: No such file or directory` see [qml-go#6](https://github.com/limetext/qml-go/issues/6).

```
cd $GOPATH/src/github.com/limetext/lime-qml
git submodule update --init --recursive
```

To build and run:
```
cd $GOPATH/src/github.com/limetext/lime-qml/main
go build
./main
```

Quit with <kbd>Ctrl</kbd> + <kbd>Q</kbd>.

### Termbox

```
go get github.com/limetext/lime-termbox/main/...
cd $GOPATH/src/github.com/limetext/lime-termbox
git submodule update --init --recursive
```

To build and run:
```
cd $GOPATH/src/github.com/limetext/lime-termbox/main
go build
./main main.go
```

Quit with <kbd>Ctrl</kbd> + <kbd>Q</kbd>.

### HTML

```
go get github.com/limetext/lime-html/main/...
cd $GOPATH/src/github.com/limetext/lime-html
git submodule update --init --recursive
```

To build and run:
```
cd $GOPATH/src/github.com/limetext/lime-html/main
go build
./main
```

Open `localhost:8080` with your browser.