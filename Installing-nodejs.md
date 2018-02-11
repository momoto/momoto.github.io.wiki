### Installing node.js

- http://nodejs.org/download/

```
# cd /usr/local/src
# wget http://nodejs.org/dist/v0.10.22/node-v0.10.22.tar.gz
# tar xfz node-v0.10.22.tar.gz && cd node-v0.10.22
# ./configure 
# make && make install
```

### Creating an application using express

```
$ sudo npm install -g express
$ express -t ejs {application_name}
$ cd {application_name}/
$ sudo npm install -g -d
```

### Deploying an application to Nodejitsu

```
$ sudo npm install -g jitsu
$ jitsu login
$ jitsu deploy
```