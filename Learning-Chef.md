- http://metasearch.sourceforge.jp/wiki/index.php?Chef
- http://shrkw.hatenablog.com/entry/configure_with_chef-solo_and_knife-solo

---

##### 1. Installing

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

##### 2. Client Setup

```
(server) scp /etc/chef-server/admin.pem {CLIENT_USER}@{CLIENT_HOST}:~/.chef/
(client) knife configuring
(client) knife client list
chef-validator
chef-webui
```

##### 3. Workstation Setup

```
(server) knife client create {WORKSTATION_HOST} -a -e vi -f {WORKSTATION_HOST}.pem
(server) scp {WORKSTATION_HOST}.pem {WORKSTATION_USER}@{WORKSTATION_HOST}:~/tmp
(server) cat /etc/chef-server/chef-validator.pem | ssh -l {WORKSTATION_USER} {WORKSTATION_HOST} 'cat > ~/tmp/chef-validator.pem'
(workstation) $ sudo mkdir /etc/chef-workstation
(workstation) $ sudo mv ~/tmp/{WORKSTATION_HOST}.pem /etc/chef-workstation/
(workstation) $ sudo chown root:root /etc/chef-workstation/{WORKSTATION_HOST}.pem 
(workstation) $ sudo chmod 0400 /etc/chef-workstation/{WORKSTATION_HOST}.pem 
(workstation) $ sudo mv ~/tmp/chef-validator.pem /etc/chef-workstation/
(workstation) $ sudo chown root:root /etc/chef-workstation/chef-validator.pem 
(workstation) $ sudo chmod 0400 /etc/chef-workstation/chef-validator.pem 
(workstation) $ sudo knife configure
(workstation) $ sudo knife client list -c /etc/chef-workstation/knife.rb 
192.168.56.3
chef-validator
chef-webui
```

###### Creating Coookbooks

```
(workstation) git clone https://github.com/opscode-cookbooks/yum.git
(workstation) cd yum/
(workstation) knife cookbook site vendor yum -o .
(workstation) knife cookbook upload yum -o .
(workstation) knife cookbook list
(workstation)   yum   2.4.2
```

###### Creating Role

```
(workstation) knife role create www -e vi

  "run_list": [
    "recipe[yum]"
  ],

(workstation) knife role show www
chef_type:           role
default_attributes:
description:         
env_run_lists:
json_class:          Chef::Role
name:                www
override_attributes:
run_list:            recipe[yum]
```

###### Creating a node

```
knife node create {NODE_NAME} -e vi
knife node run_list add {NODE_NAME} 'recipe[{RECIPE_NAME}]'
```

###### Bootstrapping

```
knife bootstrap {CLIENT_HOST} -x {USER_NAME} --sudo -N {NODE_NAME} -V
Bootstrapping Chef on {CLIENT_HOST}
{CLIENT_HOST} Starting Chef Client, version 11.8.0
{CLIENT_HOST} resolving cookbooks for run list: []
{CLIENT_HOST} Synchronizing Cookbooks:
{CLIENT_HOST} Compiling Cookbooks...
{CLIENT_HOST} WARN: Node test has an empty run list.
{CLIENT_HOST} Converging 0 resources
{CLIENT_HOST} Chef Client finished, 0 resources updated
```

##### `knife solo init {repository_name}`

```
Creating kitchen...
Creating knife.rb in kitchen...
Creating cupboards...
```

