### サブモジュール

#### 追加

``` shell
git submodule add <repository> [<path>]
```

```
git rm --cached {サブモジュール名}
git config --file .gitmodules --remove-section submodule.{サブモジュール名}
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
