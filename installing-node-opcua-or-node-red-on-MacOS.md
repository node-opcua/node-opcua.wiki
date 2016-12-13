MacOS comes with an old version of openssl (version 0.98) . Node-opcua requires the latest version to be installed. 

```
$ brew install openssl
ln -s /usr/local/Cellar/openssl/1.0.2j/bin/openssl /usr/local/bin/openssl
openssl version
```
make sure that /usr/local/bin is in your PATH environment variable and preceed /usr/bin in the order of appearance.


