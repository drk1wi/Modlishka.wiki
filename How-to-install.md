# Installation

## Requirements

- Go 1.24 or later
- Git (for manual build)

## Option 1: Using go install (Recommended)

```bash
go install github.com/drk1wi/Modlishka@latest
```

The binary will be installed to `$GOPATH/bin` or `$HOME/go/bin`.

## Option 2: Manual Build

### 1. Fetch the source

```bash
git clone https://github.com/drk1wi/Modlishka.git
cd Modlishka
```

### 2. Compile

Default build:
```bash
make
```

Cross-compile for specific platforms:
```bash
make build_linux
make build_windows
make build_freebsd
```

### 3. Run the proxy

The compiled binary will be in the `dist` folder:

```bash
./dist/proxy -h
```

This displays all available command line options.
