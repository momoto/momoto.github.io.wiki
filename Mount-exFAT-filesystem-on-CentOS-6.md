#### 1. RPM Fusionのリポジトリを有効化

```
$ sudo rpm -Uvh http://download1.rpmfusion.org/free/el/updates/6/i386/rpmfusion-free-release-6-1.noarch.rpm
```

#### 2. fuse-exfatとexfat-utilsをインストール

```
$ sudo yum install fuse-exfat exfat-utils
```

#### 3. コマンドを確認

```
$ which mount.exfat
/sbin/mount.exfat
```

- http://rpmfusion.org/
- http://code.google.com/p/exfat/