## 1. Fetch the source

You will first have to fetch the latest source code:

    $ go get -u github.com/drk1wi/Modlishka
    $ cd $GOPATH/src/github.com/drk1wi/Modlishka/


## 2. Compile

Run the following command:

    make

You can also compile for one of the predefined targets:

    make linux
    make windows
    make freebsd


## 2. Run the proxy

If everything was compiled properly. Then you should have a compiled Modlishka binary in the 'dist' folder. 
Execute the binary and review the different options that are available:

    ./dist/proxy -h



