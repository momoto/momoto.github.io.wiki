- http://metasearch.sourceforge.jp/wiki/index.php?Chef
- http://shrkw.hatenablog.com/entry/configure_with_chef-solo_and_knife-solo

---

###### 1. Installing

**Using Ruby Gem**

```
gem install chef
gem install knife-solo
```

**Chef Client using rpm** (http://www.opscode.com/chef/install/)

```
rpm -ivh https://opscode-omnibus-packages.s3.amazonaws.com/el/6/x86_64/chef-11.8.0-1.el6.x86_64.rpm
```

**Chef Server using rpm**

```
rpm -ivh https://opscode-omnibus-packages.s3.amazonaws.com/el/6/x86_64/chef-server-11.0.8-1.el6.x86_64.rpm
sudo chef-server-ctl reconfigure
sudo chef-server-ctl test
```

###### 2. `knife configuring`

```
# ln -s /etc/chef-server/admin.pem ~/.chef/{user}.pem
```

###### 3. `knife solo init {repository_name}`

```
Creating kitchen...
Creating knife.rb in kitchen...
Creating cupboards...
```

