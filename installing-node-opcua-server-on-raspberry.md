Installing a node-opcua server on a Raspberry PI is pretty straightforward:

- Assuming you are using raspbian:

- make sure to have nodejs and npm command installed
  
```
$ node --version
$ npm -version
```

**Note** verify that node version is greater than 5.0.0 ( old versions of node 4.x have issue with base64 buffer)
 
- if not, you can install the latest version

See [Here](https://nodejs.org/en/download/package-manager/) for up-to-date details on installing nodejs 
```
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

- make sure ```git``` is installed

```
$ git version
```
- if not : 
```
$ sudo apt-get install git
```

- install node-opcua from source
```
$ git clone https://github.com/node-opcua/node-opcua.git
$ cd node-opcua
$ npm install
```

- start the demo server
```
$  node bin\
/simple_server -p 1234 
```

tip: if you are using ssh to connect to your rapsberry, the server process will stop and terminate if the ssh session expired or get interupted. To prevent this, use [screen](https://www.raspberrypi.org/forums/viewtopic.php?t=8099&p=101209)

you can now access the server with your favorite OPCUA Client:

Why not try the [opcua-commander](https://github.com/node-opcua/opcua-commander) client btw to quickly browse the server address space ?
