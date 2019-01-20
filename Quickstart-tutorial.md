This is an introduction step by step tutorial on how to set up Modlishka for local testing.

### 1. Fetch the tool

```console
$ go get -u github.com/drk1wi/Modlishka
$ cd $GOPATH/src/github.com/drk1wi/Modlishka/
```
### 2. Configure the 'autocert' plugin 

```console
$ openssl genrsa -out MyRootCA.key 2048`
$ openssl req -x509 -new -nodes -key MyRootCA.key -sha256 -days 1024 -out MyRootCA.pem
```

Edit the 'plugin/autocert.go' [file](https://github.com/drk1wi/Modlishka/blob/master/plugin/autocert.go):

* Replace the [**const CA_CERT**](https://github.com/drk1wi/Modlishka/blob/16796c9548eeebb7f27ec6153595b919c54854dd/plugin/autocert.go#L33) variable with the content of the **MyRootCA.pem** file (copy and paste).

* Replace the [**const CA_CERT_KEY_**](https://github.com/drk1wi/Modlishka/blob/16796c9548eeebb7f27ec6153595b919c54854dd/plugin/autocert.go#L34) variable with the content of the **MyRootCA.key** file (copy and paste).

Install and set the right trust level for the 'MyRootCA' (MyRootCA.pem file) CA in your browsers certificate store:

* [Firefox](https://wiki.mozilla.org/CA/AddRootToFirefox)
* [Chrome](https://support.google.com/chrome/a/answer/6342302?hl=en)

#### 3. Compile and launch "Modlishka" using one of the example config files
    
```console
$ make
$ sudo ./dist/proxy  -config templates/google.com_gsuite.json
```
#### 3. Test the webpage through your browser
Open your browser and paste in the following URL: [https://loopback.modlishka.io](https://loopback.modlishka.io)