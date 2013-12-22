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
