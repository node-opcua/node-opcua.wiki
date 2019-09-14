

# prerequisite

   * install termux application https://termux.com/ 
   * install a keyboard which provide access to special keys ( CTRL , Arrows etc)
       * [NextApp Keyboard](https://play.google.com/store/apps/details?id=nextapp.inputmethod.latin)
       * [Hacker's Keyboard](https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard&hl=fr)

# installing software 

   * launch Termux

```
$apt update
$apt upgrade
$apt install git openssl-tool nodejs
```



# install & running NodeOPCUA Commander

```
$npm install opcua-commander -g
$opcua-commander -e opc.tcp://opcua.demo-this.com:51210/UA/SampleServer
```


# install NodeOPCUA sample using npm
```
$npm install node-opcua-samples -g
$simple_server
```

# install NodeOPCUA from source
( not recommanded as it will take a long time)
```
$git clone https://github.com/node-opcua/node-opcua
$cd node-opcua
$npm install
$cd packages/node-opcua-samples
$node bin/simple_server

```