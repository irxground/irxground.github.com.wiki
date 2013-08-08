## Clients

- [msysgit](https://code.google.com/p/msysgit/)
- [SourceTree](http://www.sourcetreeapp.com/)

## push
```
[push]
    default = upstream
```
でカレントブランチのみpush

## pull
```
git pull --rebase
```
により、pullしたときにmergeされない。
```
[branch "master"]
    rebase = true
```
とすることでオプションをつけなくても自動的にrebaseされる

## log
```
git log --oneline
```
で一行表示

## clean
untracked なファイルを削除
```
git clean -fd
```
gitignoreされているファイルを削除
```
git clean -fX
```