# 基本操作（リポジトリの取得・変更の適用）

## 基本操作

### ダウンロード

```shell-session
git pull origin master
```

### アップロード

1. ファイルの変更
    1. 変更の取り消し
    
    ```shell-session
    git checkout sample.txt
    ```

2. git add
    1. addの取り消し
    
    ```shell-session
    git reset HEAD sample.txt
    ```

2. git commit
3. git push

## 応用

### ブランチ

```shell-session
git branch
git branch <branchname>
git checkout <branchname> # -b をつけるとブランチの作成とチェックアウトを同時に行う
```

### マージ

```shell-session
git merge [-s <strategy>] <commit>
```

### サブモジュール

```shell-session
git submodule init
git submodule update
git submodule foreach git pull origin master
git submodule update --recursive
git pull --recurse-submodules
```

# 初期設定

## リモートリポジトリの追加・変更・削除

git remote -v

## ユーザー名やEmailアドレス等の設定と確認

オプション `--system` をつけるとシステム全体、 `--global` をつけるとログインユーザー単位で設定が有効になる。オプションをつけない場合は、そのGitディレクトリの中のみで有効になる。

```shell-session:ユーザー名とEmailアドレスを設定する
git config user.name "John Doe"
git config user.email johndoe@example.com
git config --list # 現在の設定を確認する
```


### サブモジュール

#### 追加

``` shell
git submodule add <repository> [<path>]
```

#### 削除

```
git rm --cached {サブモジュール名}
git config --file .gitmodules --remove-section submodule.{サブモジュール名}
```

#### サブモジュールを含めてクローン

```
git clone --recursive <repository>
```

#### マージ・ストラテジを選択して、他のブランチとマージする

```shell
git pull -s <stragety> [<repository> [<refspec> ...]]
```

- resolve
- recursive
- octopus
- ours
- subtree

#### まだコミットしていない変更を破棄して、作業ツリーを最後にコミットした状態に戻す

``` shell
git reset --hard HEAD
```

---

- [git(1) Manual Page](https://www.kernel.org/pub/software/scm/git/docs/)
- [Git入門](http://www8.atwiki.jp/git_jp/)
- [Git - SVN Crash Course(in Japanese)](http://www.tempus.org/n-miyo/git-course-trans-ja/svn.ja.html)
