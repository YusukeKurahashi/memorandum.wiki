[※詳しい・・・](http://qiita.com/ns777/items/b9d22a926ce82b3bceb3)

## branch管理系コマンド

### branch
- ブランチ作成
```
git branch <branch>
```

- ブランチ確認(ローカル)
```
git branch
```

- ブランチ確認（リモート）
```
git branch -a
```

### status
```
git status
```

### config（リモートの設定や各ブランチがどこを見ているか）
```
git config -e
```
> editモードだけど、一番見やすそう

### checkout
- ブランチ移動
```
git checkout <branch>
```
- ブランチ作成＋移動
```
git checkout -b <branch>
```
-　リモートから取得
```
git checkout -b <branch> <remote>/<branch>
```
> ブランチ確認（リモート）を実行してブランチ名は調べる

- ローカル変更取消
```
git checkout .
```

## 取得系コマンド

### fetch(リモートの変更の取得)
```
git fetch
```

### mergh
```
git mergh <branch>
```

### pull(リモートの変更の取得 ＋　マージ)
```
git pull
```

## 更新系コマンド

### add(全件)
```
git add -A
```

### add(ファイル単位)
```
git add <ファイル>
```

### commit(ローカルのpush単位作成)
```
git commit -m 'コメント'
```

### push(リモートへ更新)
```
git push
```
> git config -e で確認すること

### push(リモート指定して)
```
git push <remote> <branch>
```