## 検索系

### キーワードからパッケージを検索する

```bash
yum search keyword
```

### ファイルの名前からパッケージを検索する

```bash
yum provides */stropts.h
apt-file search stropts.h
```

### ファイルがどのパッケージに含まれるのかを検索する

```bash
rpm -qf /usr/bin/php
```

## 更新系

### インストール済のすべてのパッケージを表示する

```bash
yum list installed
```

### パッケージ名を指定して、パッケージ情報を表示する

```
yum info パッケージ名
```