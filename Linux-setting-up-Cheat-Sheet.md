### 1. ユーザ追加

```shell-session
useradd -u 1000 smomot
passwd smomot
gpasswd -a smomot wheel
### またはvisudo
```

```shell-session
### 公開鍵の設置
$ cat .ssh/id_rsa.public > .ssh/authorized_keys
$ chmod 0600 .ssh/authorized_keys 

### 秘密鍵の設置
$ mkdir ~/.ssh
$ chmod 0700 ~/.ssh/
$ mv id_rsa ~/.ssh/
$ chmod 0600 ~/.ssh/id_rsa
$ ssh -T git@github.com -i ~/.ssh/id_rsa

### SSH
$ vi ~/.ssh/config 
$ chmod 0600 ~/.ssh/config
```

```text:~/.ssh/config
Host github.com
  HostName     github.com
  User         git
  IdentityFile ~/.ssh/id_rsa

Host bitbucket.org
  HostName     bitbucket.org
  User         git
  IdentityFile ~/.ssh/id_rsa
```

### SSHデーモンの設定

設定ファイル`sshd_config`を編集してデーモンを再起動する。さしあたり変更しておきたい行は次の三つ。

1. #PermitRootLogin yes **アンコメントして、yesをnoへ変更**
2. #PermitEmptyPasswords no **アンコメント**
3. PasswordAuthentication yes **yesをnoへ変更**

```shell-session
$ sudo vi /etc/ssh/sshd_config
$ sudo systemctl restart sshd
```

### Gitの設定

```shell-session
git config --global user.name "Seiji Momoto"
git config --global user.email seiji.momoto@gmail.com
git config --global core.editor emacs
git remote add github git@github.com:momoto/emacs.d.git
```