#### Mac OS X

```
$ brew install tomcat
$ catalina version
Using CATALINA_BASE:   /usr/local/Cellar/tomcat/7.0.47/libexec
Using CATALINA_HOME:   /usr/local/Cellar/tomcat/7.0.47/libexec
Using CATALINA_TMPDIR: /usr/local/Cellar/tomcat/7.0.47/libexec/temp
Using JRE_HOME:        /System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home
Using CLASSPATH:       /usr/local/Cellar/tomcat/7.0.47/libexec/bin/bootstrap.jar:/usr/local/Cellar/tomcat/7.0.47/libexec/bin/tomcat-juli.jar
Server version: Apache Tomcat/7.0.47
Server built:   Oct 18 2013 01:07:38
Server number:  7.0.47.0
OS Name:        Mac OS X
OS Version:     10.9.1
Architecture:   x86_64
JVM Version:    1.6.0_65-b14-462-11M4609
JVM Vendor:     Apple Inc.

$ export JAVA_HOME=/Library/Java/Home
```

#### CentOS 5.9

``` bash
# wget http://ftp.yz.yamagata-u.ac.jp/pub/network/apache/tomcat/tomcat-7/v7.0.47/bin/apache-tomcat-7.0.47.tar.gz
# tar xfz apache-tomcat-7.0.47.tar.gz
# mv apache-tomcat-7.0.47 /usr/local/
# cd /usr/local/apache-tomcat-7.0.47/
# useradd -s /sbin/nologin tomcat
# chown -R tomcat. .

$ export JAVA_HOME=/usr/java/default
```

#### Eclipse Plugin

- [Eclipse Web Tools Platform](http://www.eclipse.org/webtools/)
  - http://download.eclipse.org/webtools/repository/juno/
- [Sysdeo Ecplipse Tomcat Launcher Plugin](http://www.eclipsetotale.com/tomcatPlugin.html)


#### Tips: Accessing Tomcat via local loopback address (Mac OS X)

```
$ sudo ifconfig lo0 alias 127.0.0.3
$ echo "127.0.0.3 tomcat.localhost" | sudo tee -a /etc/hosts
$ sudo vi /private/etc/apache2/other/tomcat.conf

  <virtualhost tomcat.localhost>
    ServerName tomcat.localhost
    <Location />
      ProxyPass ajp://localhost:8009/
    </Location>
  </virtualhost>

$ sudo apachectl -k restart
```

```
$ vi ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist 
$ launchctl stop homebrew.mxcl.jenkins
$ launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist 
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist 
$ launchctl start homebrew.mxcl.jenkins
```
